# パターンA（単一ストリーム継続）採用時の課題解消分析

このドキュメントは、`../approval-continuation-plan.md` の「パターンA：同一ストリームを開けっぱなしにして承認後に続ける」設計を採用した場合、`ARCHITECTURE_ANALYSIS_HITL_MISMATCH.md` で挙げた課題がどのように解消されるかを、現行コード構成に紐づけて整理したものです。

以下引用
```md
**パターンA：同一ストリームを “開けっぱなし” にして承認後に続ける（単一ストリーム継続）**

**やりたいこと**
`approval-requested` を送ったあと、HTTP ストリームを閉じずに待機し、承認が来たら同じストリームで `tool_result` → 文章生成 → `done`。

**メリット**

* UI 的に “同一のアシスタント発話の途中で承認→続行” が自然
* tool 結果も同じ発話コンテキストで描画されやすい

**デメリット**

* サーバが「長時間接続」を維持する必要（プロキシ/サーバレス制限、タイムアウト、水平スケール時の待機状態共有などが難しい）
* SSE なら keep-alive を工夫できるが、NDJSON だと未知 chunk を送れないので keep-alive が難しい（TanStack 側が解釈不能な行はエラーになり得る） ([TanStack][1])

**実装要点**

* `approval-requested` を送ったあと **レスポンスを close しない**
* 承認は別エンドポイント（例：`POST /approve`）で受け、同一プロセス内の `asyncio.Event` 等で待機解除
* 承認後に pydantic-ai を “続き” 実行し、`tool_result` chunk を送る
* 最後に `done` を送ってストリームを閉じる
```

## 0. 比較表（現行: 二相継続 / パターンA: 単一ストリーム継続）

| 項目 | 現行（二相継続） | パターンA（単一ストリーム） | 課題への影響 |
|---|---|---|---|
| ストリーム構成 | `approval-requested` 後にストリーム終了 → 別ストリームで再開 | `approval-requested` 後も同一ストリームで継続 | 状態機械の不整合が解消される |
| TanStack 状態機械との整合 | 低い（`done` が tool-call 完了トリガ） | 高い（同一ストリーム内で遷移完結） | `normalizeToolCallParts` 不要化へ |
| `normalizeToolCallParts` | 必須 | 原則不要 | UI 側の補正コストが消える |
| `continuationRef` / `getContinuationState` | 必須 | 不要 | 継続状態の命令的管理が消える |
| `message_history` 再構築 | 継続リクエスト毎に注入・順序補正が必要 | 単一リクエスト内で完結 | `_adapter.py` の複雑性を削減可能 |
| ID の暗黙統一 (`approval.id = toolCallId`) | 必須 | 依然必要 | ID 契約の明文化は依然重要 |
| インフラ要件 | 短命ストリームで運用容易 | 長時間接続を維持 | 新たな運用リスクが増える |
| 再接続戦略 | 2回目ストリームの設計で吸収 | 接続断時の復旧設計が必要 | 別途リカバリ設計が必要 |
| 水平スケール | 容易（リクエスト分離） | 難（待機状態の共有が必要） | 実装・運用負荷が増える |

## 1. 前提と目的

- 前提: `approval-requested` 後に **ストリームを閉じず**、承認が届き次第 **同じ SSE ストリームで** `tool_result` → `content` → `done` を送る。
- 目的: TanStack AI の状態機械と pydantic-ai Deferred Tools のギャップによって発生していたワークアラウンドを、単一ストリーム継続によって解消できるかを評価する。

## 2. パターンAのフロー（単一ストリーム）

1. `tool_call` / `approval-requested` を送信
2. ストリームは閉じず待機
3. 承認は別経路でサーバへ送信（例: `POST /approve`）
4. サーバ側で承認を受理し、**同じストリーム**で `tool_result` → `content` → `done` を送信

ポイントは **「`approval-requested` で `done` を送らない」**ことです。TanStack 側は「単一ストリーム内での状態遷移」を前提としているため、状態機械との整合性が高くなります。

## 3. 既存課題がどう解消されるか

### 3.1 TanStack AI 状態機械との不整合

- 現状課題: `approval-requested` の後にストリームが終わるため、`StreamProcessor` が tool-call を `input-complete` で確定し、`tool_result` が別ストリームで届く。
- パターンAでは:
  - `tool_call` → `approval-requested` → `tool_result` が **同一ストリーム内**で発生
  - TanStack の状態機械が意図どおり遷移する
  - `done` は最後に一度だけ送られる

結果として、**ストリーム境界による状態のねじれが消える**ため、フロント側の補正が不要になる。

### 3.2 `normalizeToolCallParts` の解消

- 現状: `frontend/src/features/chat/hooks/useChatSession.ts` の `normalizeToolCallParts` が
  - `approval` 情報の再付与
  - `tool_result` 受信後の `output` 補完
  を行っている。
- パターンAでは:
  - TanStack が正しく `tool-call` の状態を更新できる
  - `approval` / `output` の補正が不要

=> `normalizeToolCallParts` の削減または最小化が可能。

### 3.3 二相継続による状態二重管理の解消

- 現状: `continuationRef` で `approvals` / `toolResults` を別管理し、
  `chatConnection.ts` が継続リクエストを組み立てている。
- パターンAでは:
  - 承認後に **新しいストリームを開始しない**ため、`continuationRef` 自体が不要
  - `createChatConnection` の継続 payload が不要

=> **単一の `useChat` ストリームに集約できる**。

### 3.4 `message_history` 再構築ロジックの縮小

- 現状: `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_adapter.py`
  の `message_history` で、pending tool-call の注入や順序補正が必要。
- パターンAでは:
  - 継続リクエストが消えるため、**store からの再構築が最小化**
  - 1ストリーム内で順序が保証される

=> `_normalize_tool_return_order` や注入処理は大幅に簡素化できる。

## 4. 複雑化しているコード箇所の改善効果

| 現状の複雑化ポイント | パターンAでの効果 |
|---|---|
| `useChatSession.ts` の `normalizeToolCallParts` | TanStack 状態機械が正常遷移するため不要化 |
| `continuationRef` / `getContinuationState` | 継続リクエスト自体が不要で削減可能 |
| `messageRunIdMap` | 単一ストリームで完結するため不要化 |
| `_adapter.py` の pending tool-call 注入 | 再構築不要、サーバ内で連続実行できる |

## 5. 設計見直しによる改善案（パターンA前提）

### 5.1 フロントエンド

- `useChatSession` から継続送信ロジックを削除
- `approvalRequests` のみを UI 用に保持（tool_result は同一ストリームで更新されるため）
- `normalizeToolCallParts` を廃止し、TanStack の標準状態遷移に委ねる

### 5.2 バックエンド

- `DeferredToolRequests` を受けたら **即 return せず**待機
- 承認受理後に **同じストリームで** `DeferredToolResults` を適用して再実行
- `RunStorePort` を「履歴の永続化用途」に限定し、継続用途から切り離す

## 6. パターンAで新たに生じる課題（副作用）

パターンAは状態機械不整合を解決する一方で、別の運用課題が発生します。

- **長時間接続維持**: `approval-requested` 後に SSE を開けっぱなしにする必要がある
- **待機状態の共有**: 水平スケール環境では、承認通知を正しいプロセスへルーティングする仕組みが必要
- **タイムアウト対応**: プロキシ / サーバレス環境では idle で接続が切られる可能性がある
- **再接続戦略**: 接続が切れた場合、どの地点から復旧するかを別途設計する必要がある

## 7. まとめ

パターンAを採用すると、**TanStack AI の状態機械と二相継続の不整合**はほぼ解消され、
現在ワークアラウンドとして存在している以下の要素が不要・簡素化されます。

- `normalizeToolCallParts` による UI 状態補正
- `continuationRef` を中心とした継続状態管理
- `message_history` 再構築に伴う注入・順序補正

一方で、**長時間接続の維持と承認通知のルーティング**という運用上の課題が新たに発生します。

結論として、パターンAは **「状態機械の整合性」重視**には有効ですが、
**「運用安定性（短命接続の前提）」とはトレードオフ**になるため、
採用判断はインフラ特性と運用制約を踏まえて行うべきです。

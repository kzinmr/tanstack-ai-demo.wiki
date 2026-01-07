# TanStack AI 状態機械と二相継続パターンの不整合分析（コードベース連動）

このドキュメントは `ARCHITECTURE_ANALYSIS.md` の内容を踏まえ、実コードの挙動と突き合わせて「TanStack AI の状態機械」と「pydantic-ai Deferred Tools の二相継続」の不整合を整理したものです。設計上の問題、複雑化しているコード箇所、設計見直しによる改善案をまとめます。

## 1. 現行の二相継続フロー（コード対応）

### 1.1 フロー概要

- 1st Stream: ユーザー入力 → `approval-requested` / `tool-input-available` → `done`
- 2nd Stream: 承認/クライアントツール結果を渡して再開 → `tool_result` → `content` → `done`

### 1.2 実装ポイント

- `run_id` の注入と維持
  - `backend/src/backend/main.py` で `run_id` を付与し、SSE チャンクの `id` にも同じ値を使う。
- 承認・クライアントツールの通知
  - `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_event_stream.py` の `handle_run_result` が `DeferredToolRequests` を検知し、`approval-requested` / `tool-input-available` を発行。
- 継続リクエストの構築
  - `frontend/src/features/chat/chatConnection.ts` で `getContinuationState()` から `run_id`・`approvals`・`tool_results` を送信。
- 継続実行の受け取り
  - `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_adapter.py` で `DeferredToolResults` を構築し、継続実行。

## 2. TanStack AI 状態機械との不整合

### 2.1 想定される状態遷移（TanStack AI）

- 同一ストリーム内で完結することが前提。
- 典型的な遷移:
  - `tool_call` → `approval-requested` → `tool_result` → `done`

### 2.2 実際の遷移（本プロジェクト）

- ストリームが `approval-requested` で終了し、**別ストリーム**で `tool_result` が来る。
- 遷移例:
  - Stream 1: `tool_call` → `approval-requested` → `done`
  - Stream 2: `tool_result` → `content` → `done`

### 2.3 不整合の結果として発生している症状

- `useChat` の `StreamProcessor` が **ストリーム終了を tool-call の完了トリガーとして扱う**ため、
  - `tool-call` の `state` が `input-complete` で固定される
  - `approval` / `output` 情報が `tool-call` に反映されない
- この症状を補正するために、フロント側で状態を再注入する処理が必要になる。

## 3. コード上のワークアラウンド（不整合を吸収している箇所）

### 3.1 フロントエンド

- `frontend/src/features/chat/hooks/useChatSession.ts`
  - `normalizeToolCallParts` で `approval` と `output` を補完し、UI 表示と自動継続に必要な状態を再付与。
  - `collectPendingApprovals` が **messages と approvalRequests を二重に走査**して pending を再計算。
  - `continuationRef` による命令的な継続状態管理（`useRef` で最新状態を確保）。
  - `messageRunIdMap` による run_id の紐付け（`useChat` が run_id を message と紐付けてくれないため）。

### 3.2 バックエンド

- `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_adapter.py`
  - `message_history` で pending tool-call を **後挿入**し、
    `DeferredToolResults` が tool_call_id を解決できるように補正。
  - `_normalize_tool_return_order` / `_find_unprocessed_tool_calls` で履歴を再整列。
- `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_event_stream.py`
  - `approval.id = toolCallId` で ID を強制的に統一（TanStack 側仕様変更に脆弱）。

## 4. 設計上の問題（根本原因）

1. **状態遷移モデルの非互換**
   - TanStack AI は単一ストリームでの完結を想定。
   - pydantic-ai は `DeferredToolRequests` による二相継続を前提。

2. **状態の二重管理**
   - `messages` と `approvalRequests` を別管理して統合する構造が必要。

3. **ID 体系の暗黙統一**
   - `approval.id = toolCallId` という前提が明文化されておらず、
     将来の TanStack 変更に弱い。

4. **継続状態が命令的に管理される**
   - `useRef` による「消費型ステート」は React の宣言的フローと衝突し、
     追跡性が低い。

5. **履歴再構築の複雑化**
   - `message_history` に注入・再整列ロジックが必要となり、
     pydantic-ai の内部仕様変更に弱い。

## 5. 複雑化しているコード箇所（設計起因）

| 箇所 | 理由 | 現在の役割 | 設計見直しでの改善余地 |
|---|---|---|---|
| `frontend/src/features/chat/hooks/useChatSession.ts` | 二相継続により `StreamProcessor` 状態が壊れる | 状態補正・approval 管理・run_id 管理を全部吸収 | 状態機械を独自化すれば `normalizeToolCallParts` 等を削減可能 |
| `frontend/src/features/chat/chatConnection.ts` | 継続 payload の手動構築 | approvals/tool_results の送信 | サーバー側で継続要求を抽象化すれば簡素化可能 |
| `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_adapter.py` | 履歴の再構築と正規化が必要 | pending tool-call 注入・順序修正 | RunState を正規化して保存すれば注入不要にできる |
| `backend/packages/tanstack-pydantic-ai/src/tanstack_pydantic_ai/adapter/_event_stream.py` | ID を強制的に統一 | approval.id と toolCallId の一致 | ID スキーマを明示すれば変換が単純化 |

## 6. 改善案

### 6.1 短期（低コスト）

- **ID 契約の明文化**
  - `approval.id = toolCallId` の前提を `RequestData`/Docs に明示。
- **状態補正のガード強化**
  - `normalizeToolCallParts` に「どの chunk から導出した補正か」をログ化し、
    TanStack 更新時の影響を検知しやすくする。

### 6.2 中期（中コスト）

- **フロントの状態管理分割**
  - `useChatSession` を `useApprovalState` / `useContinuationState` / `useClientToolState` に分割。
- **RunState 正規化の前倒し**
  - `store.set_messages` 時点で pending tool-call を履歴に埋め込み、
    `message_history` の注入ロジックを簡素化。

### 6.3 長期（構造改善）

- **独自 StreamProcessor / HITL 状態機械の実装**
  - ストリームの分割を前提に、`awaiting-approval` / `awaiting-tool-input` を明示的に持つ。
  - `normalizeToolCallParts` を不要化し、messages と approvals を一元管理。
- **プロトコル拡張の検討**
  - `tool_call_update` のような中間 chunk で `tool-call` の state を更新し、
    TanStack の標準状態機械に依存しない方法を採る。

## 7. 設計見直しによる改善効果（期待される削減ポイント）

- `normalizeToolCallParts` / `collectPendingApprovals` の不要化
- `message_history` での tool-call 注入処理の縮小
- `continuationRef` の命令的管理から、宣言的な reducer への移行
- `run_id` と message の紐付けを明示化することで `messageRunIdMap` を削減

---

この不整合は「単一ストリーム前提の状態機械」と「二相継続を前提にした Deferred Tools」のギャップから生じています。現行設計は実用上動作していますが、状態補正のためのワークアラウンドが複数箇所に散在しているため、将来の変更コストが増大します。

設計を見直すなら「ストリーム分割を前提にした状態機械」を導入し、
**状態補正ではなく状態遷移そのものを制御する**方向が最も効果的です。

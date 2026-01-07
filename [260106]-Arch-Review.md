
# TanStack AI Demo アーキテクチャ分析レポート

## 目次

1. [概要と目的](#概要と目的)
2. [システムアーキテクチャ概観](#システムアーキテクチャ概観)
3. [コア設計の評価](#コア設計の評価)
4. [tanstack-pydantic-ai アダプター分析](#tanstack-pydantic-ai-アダプター分析)
5. [フロントエンド実装の分析](#フロントエンド実装の分析)
6. [プロトコル適合性の評価](#プロトコル適合性の評価)
7. [意図と実装のギャップ](#意図と実装のギャップ)
8. [構造的複雑性とリスク](#構造的複雑性とリスク)
9. [本質的なものと偶発的なもの](#本質的なものと偶発的なもの)
10. [拡張性と将来の発展](#拡張性と将来の発展)
11. [改善提案](#改善提案)
12. [結論](#結論)

---

## 概要と目的

### プロジェクトの意図

tanstack-ai-demo は、**TanStack AI** と **pydantic-ai** を組み合わせた Human-in-the-Loop (HITL) チャットデモである。主要な目的は以下の通り：

1. **TanStack AI 標準への準拠**: フロントエンドの AI ストリーミング機能を標準的な TanStack AI プロトコルで実装
2. **pydantic-ai の Deferred Tools 活用**: バックエンドで pydantic-ai の承認フローを利用した安全なツール実行
3. **HITL Agent 基盤の構築**: SQL 実行や CSV エクスポートといった危険な操作に人間の承認を要求する基盤

### 設計目標

- TanStack AI の機能をなるべく標準に準拠し、必要最小限の機能で実装
- HITL AI Agent の基盤として幅広いユースケースへ拡張可能な設計

### 現状の評価サマリー

本プロジェクトは、TanStack AI と pydantic-ai という2つの異なるエコシステムを橋渡しするという**野心的な目標**を概ね達成している。しかし、プロトコルの微妙な差異を吸収するための「グルーコード」が複雑化しており、これが保守性と拡張性の課題となっている。

---

## システムアーキテクチャ概観

### レイヤー構成

```
┌─────────────────────────────────────────────────────────────────┐
│                    Frontend (React + Vite)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  ChatPage    │  │ useChatSession│  │ tanstackCompat      │  │
│  │  Components  │  │ (useChat wrap)│  │ (StreamProcessor    │  │
│  │              │  │              │  │  monkey-patch)       │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                           ↓                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              chatConnection (SSE adapter)                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │ SSE Stream
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Backend (FastAPI)                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   main.py    │  │   agent.py   │  │     tools/           │  │
│  │   /api/chat  │  │   Agent def  │  │ execute_sql          │  │
│  │   /api/data  │  │              │  │ export_csv           │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                           ↓                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           tanstack-pydantic-ai (adapter library)          │  │
│  │  ┌────────────────┐  ┌────────────────────────────────┐  │  │
│  │  │TanStackAIAdapter│  │TanStackEventStream             │  │  │
│  │  │(request parse,  │  │(pydantic-ai events → StreamChunk)│ │  │
│  │  │ continuation)   │  │                                │  │  │
│  │  └────────────────┘  └────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Storage Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  RunStore    │  │ ArtifactStore│  │     PostgreSQL       │  │
│  │(memory/pg)   │  │(memory/S3)   │  │   (log records)      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### データフローの特徴

1. **二相継続（Two-Phase Continuation）パターン**: 承認要求でストリームを終了し、承認後に新しいストリームを開始
2. **Artifact による結果分離**: SQL 実行結果をメインストリームとは別の `artifact_id` 参照で管理
3. **クライアントツール実行**: CSV エクスポートはサーバーではなくブラウザで実行

---

## コア設計の評価

### 優れた設計判断

#### 1. プロトコル変換の明確な分離

`tanstack-pydantic-ai` パッケージは、pydantic-ai のネイティブイベントを TanStack AI の StreamChunk に変換する責務を明確に分離している。

```python
# _event_stream.py:377-456
async def transform_stream(
    self,
    native_events: AsyncIterator[Any],
    *,
    model_name: str = "unknown",
    usage_provider: Callable[[], UsageObj | None] | None = None,
) -> AsyncIterator[StreamChunk]:
```

この分離により：
- ビジネスロジック（ツール実装）がプロトコル詳細から独立
- テスタビリティの向上
- 将来的な他フレームワーク対応の基盤

#### 2. Port パターンによるストレージ抽象化

```python
# ports/artifact_store.py:53-64
class ArtifactStorePort(Protocol):
    def store_table(self, run_id: str, df: pd.DataFrame) -> ArtifactRef: ...
    def get_metadata(self, run_id: str, artifact_id: str) -> ArtifactRef | None: ...
    def get_preview(self, run_id: str, artifact_id: str) -> ArtifactPreview | None: ...
    def get_download(self, run_id: str, artifact_id: str) -> ArtifactDownload | None: ...
```

Protocol ベースの Port 定義により、InMemory と S3/PostgreSQL の実装を容易に切り替え可能。

#### 3. Tool Result Envelope の標準化

```python
# tools/_common.py:5-22
TOOL_RESULT_ENVELOPE_VERSION = 1

def _tool_result(
    message: str,
    artifacts: list[dict[str, object]] | None = None,
    data: dict[str, object] | None = None,
) -> str:
```

バージョン付きのエンベロープ形式により、フロントエンドでの結果解析が統一的に行える。

### 設計上の懸念点

#### 1. StreamProcessor のモンキーパッチ

```typescript
// tanstackCompat.ts:18-48
const originalCompleteToolCall = prototype.completeToolCall;
if (typeof originalCompleteToolCall === "function") {
  prototype.completeToolCall = function (
    this: StreamProcessor,
    index: number,
    toolCall: InternalToolCallState
  ): void {
    // ... custom logic
  };
}
```

TanStack AI の内部 API (`StreamProcessor.prototype`) を直接パッチしている。これは：
- **脆弱性**: TanStack AI のマイナーアップデートで動作しなくなる可能性
- **暗黙的依存**: 内部実装の詳細に依存しており、ドキュメント化されていない振る舞いに頼っている
- **デバッグ困難**: 問題発生時の原因特定が困難

#### 2. メッセージ正規化の複雑性

```typescript
// useChatSession.ts:62-117
function normalizeToolCallParts(
  messages: UIMessage[],
  approvalRequests: Record<string, ApprovalInfo>
): { messages: UIMessage[]; changed: boolean }
```

この関数は以下の問題を吸収している：
- TanStack AI が `approval-requested` 後に tool-call の状態を適切に更新しない
- `tool_result` を受信しても `output` フィールドが設定されない

これは**症状への対処**であり、根本原因は TanStack AI の状態機械と二相継続パターンの不整合にある。

---

## tanstack-pydantic-ai アダプター分析

### 設計の強み

#### 型安全性の確保

```python
# adapter/_adapter.py:199
@dataclass
class TanStackAIAdapter[AgentDepsT, OutputDataT]:
```

ジェネリクスを活用し、依存オブジェクトと出力型の型安全性を保証。

#### 継続状態の管理

```python
# shared/store.py:14-19
@dataclass
class RunState:
    messages: list[ModelMessage] = field(default_factory=list)
    pending: DeferredToolRequests | None = None
    model: str | None = None
```

`RunState` により、セッション間でメッセージ履歴と保留中のツール要求を保持。

### 実装上の課題

#### 1. メッセージ履歴の再構築ロジック

```python
# adapter/_adapter.py:530-627
@property
def message_history(self) -> list[ModelMessage]:
```

このプロパティは 97 行に及ぶ複雑なロジックを含み、以下を処理：
- ストアからの履歴読み込み
- 保留中のツールコールの注入
- ツールリターンの順序正規化
- 未処理ツールコールの警告

この複雑性は、pydantic-ai の `DeferredToolResults` が期待するメッセージ形式と、実際に保存される形式のギャップを吸収するために必要となっている。

#### 2. 承認形式の変換

```python
# adapter/_adapter.py:54-76
def _convert_approvals(
    approvals: dict[str, bool | dict[str, Any]],
) -> dict[str, bool | ToolApproved | ToolDenied]:
```

TanStack AI の承認形式（boolean または構造化オブジェクト）を pydantic-ai の `ToolApproved`/`ToolDenied` に変換。この変換レイヤーは必要だが、型情報が失われやすい箇所でもある。

---

## フロントエンド実装の分析

### useChatSession フックの責務

```typescript
// hooks/useChatSession.ts
export function useChatSession() {
  // State: 8個の useState
  // Refs: 1個の useRef (continuationRef)
  // Memos: 3個の useMemo
  // Callbacks: 9個の useCallback
  // Effects: 3個の useEffect
}
```

このフックは以下の責務を担っている：
1. TanStack AI の `useChat` ラッパー
2. 承認リクエストの状態管理
3. クライアントツールの状態管理
4. 継続リクエストの組み立て
5. メッセージと runId のマッピング
6. メッセージ正規化

**Single Responsibility Principle の観点**から、この責務の集中は懸念事項。

### 状態同期の複雑性

```typescript
// 継続状態の管理
const continuationRef = useRef<ContinuationState>({
  pending: false,
  runId: null,
  approvals: {},
  toolResults: {},
});
```

`useRef` を使用している理由：
- `useChat` のコールバック内から最新の状態にアクセス
- レンダリングサイクル外での状態更新

しかし、これにより：
- React の宣言的パラダイムから逸脱
- 状態の流れが追いにくい
- 競合状態のリスク

---

## プロトコル適合性の評価

### TanStack AI StreamChunk 対応状況

| Chunk Type | 実装状況 | 備考 |
|------------|----------|------|
| `content` | ✅ 完全対応 | テキストストリーミング |
| `tool_call` | ✅ 完全対応 | 関数呼び出し |
| `tool_result` | ✅ 完全対応 | 結果返却 |
| `approval-requested` | ✅ 完全対応 | 承認要求 |
| `tool-input-available` | ✅ 完全対応 | クライアントツール |
| `thinking` | ✅ 実装済み | 推論トークン |
| `done` | ✅ 完全対応 | ストリーム終了 |
| `error` | ✅ 完全対応 | エラー通知 |

### pydantic-ai Deferred Tools 対応状況

| 機能 | 実装状況 | 備考 |
|------|----------|------|
| `requires_approval=True` | ✅ 対応 | サーバーツール |
| `CallDeferred` 例外 | ✅ 対応 | クライアントツール |
| `DeferredToolRequests` | ✅ 対応 | 保留ツール要求 |
| `DeferredToolResults` | ✅ 対応 | 継続実行 |
| `ToolApproved` | ✅ 対応 | 承認（引数上書き含む） |
| `ToolDenied` | ✅ 対応 | 拒否（メッセージ含む） |

### プロトコルギャップ

#### 1. ID 体系の差異

TanStack AI と pydantic-ai で異なる ID 概念：

- **TanStack AI**: `approval.id` と `toolCallId` が別概念として扱われる可能性
- **pydantic-ai**: `tool_call_id` が一意識別子

現在の実装では `approval.id = toolCallId` として統一しているが、これは TanStack AI 側の仕様変更に対して脆弱。

```python
# _event_stream.py:318-326
yield ApprovalRequestedStreamChunk(
    id=self.message_id,
    model=self._model_name,
    timestamp=now_ms(),
    toolCallId=tool_call_id,
    toolName=tool_name,
    input=args,
    approval=ApprovalObj(id=tool_call_id),  # 統一
)
```

#### 2. 状態遷移モデルの不一致

TanStack AI の `StreamProcessor` は、ストリーム終了時に全ツールコールを `input-complete` 状態に遷移させようとする。これは承認待ちのツールコールにとって望ましくない。

```typescript
// tanstackCompat.ts:40-44
if (part?.approval?.needsApproval && part.approval.approved === undefined) {
  return;  // 状態遷移をスキップ
}
```

---

## 意図と実装のギャップ

### 設計意図 1: 標準準拠

**意図**: TanStack AI の機能をなるべく標準に準拠する

**現実**:
- `tanstackCompat.ts` でのモンキーパッチが必要
- `normalizeToolCallParts` での状態修正が必要
- これらは TanStack AI の承認フローが「単一ストリーム内での承認→実行」を想定しているのに対し、本実装が「二相継続」パターンを採用していることに起因

**ギャップの原因**:
TanStack AI の承認フローは、以下を想定している：
1. 承認要求が来る
2. ユーザーが承認/拒否
3. **同じストリーム内で**ツールが実行される

しかし、pydantic-ai の Deferred Tools は：
1. 承認が必要なツールで `DeferredToolRequests` を返して終了
2. 新しいリクエストで `DeferredToolResults` を渡して継続

この根本的なモデルの違いが、多くのワークアラウンドの原因となっている。

### 設計意図 2: 必要最小限の機能

**意図**: 必要最小限の機能で実装

**現実**:
- アダプターレイヤーが複雑化している
- `message_history` プロパティだけで 100 行近いコード
- フロントエンドの状態管理も複雑

**原因分析**:
「プロトコル変換」という本質的に複雑なタスクを担っているため、ある程度の複雑性は避けられない。しかし、以下は偶発的複雑性：
- メッセージ順序の正規化（`_normalize_tool_return_order`）
- 未処理ツールコールの検出（`_find_unprocessed_tool_calls`）
- 保留中ツールコールの注入ロジック

### 設計意図 3: 拡張可能な基盤

**意図**: HITL AI Agent の基盤として幅広いユースケースへ拡張可能

**現実**:
- Port パターンによるストレージ抽象化は良好
- しかし、ツール追加時の考慮事項が多い：
  - 承認が必要か？
  - クライアント実行か？
  - Artifact を生成するか？

**拡張時の課題**:
新しいツールタイプ（例：ファイルアップロード、外部 API 呼び出し）を追加する際、現在のフレームワークがどこまで対応できるか不明確。

---

## 構造的複雑性とリスク

### 複雑性のホットスポット

#### 1. `message_history` プロパティ（_adapter.py:522-627）

**複雑性スコア**: 高
- 6つの条件分岐
- 3つのヘルパー関数呼び出し
- 2つのログ出力パス

**リスク**:
- pydantic-ai のメッセージ形式変更に弱い
- エッジケースでの予期しない動作

#### 2. `normalizeToolCallParts` 関数（useChatSession.ts:62-117）

**複雑性スコア**: 中〜高
- 3重のネストループ
- 複数の状態条件チェック

**リスク**:
- TanStack AI の内部状態変更に依存
- パフォーマンス懸念（全メッセージをスキャン）

#### 3. 継続状態の管理（useChatSession.ts:125-156）

**複雑性スコア**: 中
- `useRef` による命令的状態管理
- 消費型の状態取得（`getContinuationState`）

**リスク**:
- 競合状態
- デバッグ困難

### 暗黙的な依存関係

```
┌─────────────────────┐
│ approvalRequests    │───────┐
└─────────────────────┘       │
                              ▼
┌─────────────────────┐   ┌─────────────────────┐
│ messages (useChat)  │◀──│ normalizeToolCallParts│
└─────────────────────┘   └─────────────────────┘
         │                        ▲
         ▼                        │
┌─────────────────────┐   ┌─────────────────────┐
│ pendingApprovals    │───│ collectPendingApprovals│
└─────────────────────┘   └─────────────────────┘
         │
         ▼
┌─────────────────────┐
│ approve/deny        │
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│ continuationRef     │
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│ getContinuationState│
└─────────────────────┘
```

この依存グラフは循環はないが、状態の伝播が複雑。

---

## 本質的なものと偶発的なもの

### 本質的複雑性（避けられない）

1. **プロトコル変換**: pydantic-ai イベント → TanStack AI StreamChunk
2. **状態管理**: 承認待ち、クライアントツール待ちの状態追跡
3. **継続処理**: 二相継続パターンの実装
4. **Artifact 管理**: 結果データの分離と参照

### 偶発的複雑性（改善可能）

1. **モンキーパッチ**: TanStack AI の公式 API で解決できる可能性
2. **メッセージ正規化**: 状態管理を再設計することで簡素化可能
3. **ID マッピング**: 一貫した ID 体系の設計で解消可能
4. **責務の集中**: useChatSession の分割で改善可能

### 技術的負債の評価

| 項目 | 深刻度 | 対処コスト | 影響範囲 |
|------|--------|------------|----------|
| StreamProcessor モンキーパッチ | 高 | 中 | 全承認フロー |
| message_history 複雑性 | 中 | 高 | 全継続処理 |
| useChatSession 責務集中 | 中 | 中 | フロントエンド全体 |
| ID 体系の不統一 | 低 | 低 | 承認処理 |

---

## 拡張性と将来の発展

### 現在の拡張性評価

#### 新規ツールの追加

**容易**: 承認不要のサーバーツール
```python
@agent.tool
async def new_safe_tool(ctx: RunContext[Deps]) -> str:
    return "result"
```

**中程度**: 承認必須のサーバーツール
```python
@agent.tool(requires_approval=True)
async def new_dangerous_tool(ctx: RunContext[Deps], param: str) -> str:
    # Artifact 生成が必要な場合は追加コード
    return _tool_result("message", artifacts=[...])
```

**困難**: 新しいクライアントツール
- フロントエンドに新しい UI コンポーネントが必要
- `ToolInputPanel` の拡張または新規作成

#### ストレージバックエンドの追加

**容易**: Protocol に準拠するだけ
```python
class RedisRunStore(RunStorePort):
    def get(self, run_id: str) -> RunState | None: ...
    # ...
```

### マルチエージェント対応の課題

現在の設計は単一エージェントを前提としている。マルチエージェント（複数のエージェントが協調動作）への拡張には以下の課題がある：

1. **エージェント識別**: 現在は単一の `Agent` インスタンスのみ
2. **コンテキスト共有**: エージェント間でのメッセージ履歴共有機構がない
3. **承認フローの複雑化**: どのエージェントのツール呼び出しに対する承認か？

### TanStack AI の進化への追従

TanStack AI はまだアルファ段階であり、API の変更が予想される。追従のためのリスク：

1. **StreamProcessor 内部 API**: 現在依存している内部 API が変更される可能性
2. **承認フロー API**: `addToolApprovalResponse` の振る舞い変更
3. **Chunk 型定義**: 新しい Chunk タイプの追加

---

## 改善提案

### 短期的改善（低コスト・高効果）

#### 1. モンキーパッチの隔離と監視

```typescript
// tanstackCompat.ts
const TANSTACK_AI_EXPECTED_VERSION = "0.x.x";

export function applyTanstackCompat(): void {
  const actualVersion = getTanstackAIVersion();
  if (actualVersion !== TANSTACK_AI_EXPECTED_VERSION) {
    console.warn(`TanStack AI version mismatch: expected ${TANSTACK_AI_EXPECTED_VERSION}, got ${actualVersion}`);
  }
  // ... existing patch logic
}
```

バージョン不一致時の警告を追加し、問題の早期発見を促進。

#### 2. エラーハンドリングの強化

現在、いくつかの箇所でエラーが静かに無視されている：

```python
# 改善例
try:
    self._usage = usage_provider()
except Exception as e:
    logger.warning("Failed to get usage", error=str(e))
    self._usage = None
```

### 中期的改善（中コスト・高効果）

#### 1. 状態管理の再設計

`useChatSession` を複数のカスタムフックに分割：

```typescript
// 提案: フックの分離
function useApprovalState(messages: UIMessage[]) { ... }
function useClientToolState() { ... }
function useContinuationState() { ... }

function useChatSession() {
  const { messages, sendMessage, ... } = useChat({ ... });
  const approvalState = useApprovalState(messages);
  const clientToolState = useClientToolState();
  const continuationState = useContinuationState();
  // 統合ロジック
}
```

#### 2. メッセージ正規化の上流移動

`normalizeToolCallParts` のロジックを `TanStackEventStream` 側に移動し、Chunk 生成時に適切な状態を付与：

```python
# 提案: 状態を Chunk に含める
class ApprovalRequestedStreamChunk(BaseStreamChunk):
    toolCallState: Literal["approval-requested"] = "approval-requested"  # 明示的な状態
```

### 長期的改善（高コスト・構造的改善）

#### 1. 独自 StreamProcessor の実装

TanStack AI の `StreamProcessor` に依存せず、独自の状態機械を実装：

```typescript
class HITLStreamProcessor {
  private state: 'idle' | 'streaming' | 'awaiting-approval' | 'awaiting-tool-input';
  private pendingApprovals: Map<string, ApprovalRequest>;
  private pendingClientTools: Map<string, ClientToolRequest>;

  processChunk(chunk: StreamChunk): ProcessResult { ... }
}
```

これにより：
- TanStack AI の内部 API への依存を排除
- HITL 特有の状態遷移を明示的に制御
- テスタビリティの向上

#### 2. プロトコル抽象化レイヤーの導入

将来的に TanStack AI 以外のフロントエンドフレームワーク（Vercel AI SDK など）にも対応するため：

```python
class UIProtocol(Protocol):
    def encode_content(self, text: str) -> bytes: ...
    def encode_tool_call(self, call: ToolCall) -> bytes: ...
    def encode_approval_request(self, request: ApprovalRequest) -> bytes: ...

class TanStackProtocol(UIProtocol): ...
class VercelAIProtocol(UIProtocol): ...
```

---

## 結論

### 総合評価

tanstack-ai-demo は、TanStack AI と pydantic-ai という2つの新しい（そして急速に進化する）エコシステムを統合する**先駆的な試み**である。主要な設計目標は概ね達成されているが、プロトコル間のギャップを吸収するための複雑性が蓄積している。

### 強み

1. **プロトコル変換の分離**: `tanstack-pydantic-ai` パッケージとして独立
2. **ストレージ抽象化**: Port パターンによる柔軟性
3. **Tool Result Envelope**: バージョン付き構造化形式
4. **テストカバレッジ**: 主要フローのテストが存在

### 課題

1. **内部 API 依存**: TanStack AI の更新に脆弱
2. **状態管理の複雑性**: フロントエンドの状態フローが追いにくい
3. **偶発的複雑性**: メッセージ正規化等の workaround
4. **ドキュメンテーション**: 設計判断の背景が不十分

### 推奨アクション

| 優先度 | アクション | 期待効果 |
|--------|------------|----------|
| 高 | バージョンチェックの追加 | 互換性問題の早期発見 |
| 高 | エラーハンドリング強化 | デバッグ効率向上 |
| 中 | フックの分割 | 保守性向上 |
| 中 | TanStack AI の公式 API 調査 | モンキーパッチ削減 |
| 低 | 独自 StreamProcessor | 長期的安定性 |

### 最終的な見解

本プロジェクトは「HITL AI Agent の基盤」としての可能性を持っている。現在の実装は動作しており、主要なユースケース（SQL 実行承認、CSV エクスポート）をカバーしている。

しかし、**持続可能な基盤**とするためには、偶発的複雑性の削減と、外部依存（特に TanStack AI の内部 API）へのリスク軽減が必要である。短期的にはモンキーパッチの監視強化、中期的には状態管理の再設計、長期的には独自の状態機械実装を検討すべきである。

TanStack AI と pydantic-ai の両方がまだ発展途上であることを考慮すると、**現時点での過度な最適化は避け、変更に対応しやすい構造を維持する**ことが重要である。

---

## 参考文献

- [TanStack AI Documentation](https://tanstack.com/ai/latest/docs)
- [TanStack AI Tool Approval Flow](https://tanstack.com/ai/latest/docs/guides/tool-approval)
- [Pydantic AI Deferred Tools](https://ai.pydantic.dev/deferred-tools/)
- [Pydantic AI Agents](https://ai.pydantic.dev/agents/)
- [AG-UI Protocol](https://www.copilotkit.ai/blog/the-best-ai-agent-resources-you-should-know)
- [A2A Protocol Architecture](https://arxiv.org/html/2505.02279v1)

---

*本レポートは 2026-01-06 時点のコードベースに基づいて作成されました。*

# CEO Agent MVP 最小工程骨架

## contracts / registry / run_events / SSE

> 版本：v0.1-draft  
> 日期：2026-12-04  
> 定位：Sidecar 编排服务的地基代码，不包含真实 SQL、LLM 编排和审批服务实现。

---

## 0. 这份骨架解决什么问题

这套骨架只做四件事，但这四件事如果起步不做，后面基本都要重构：

1. **工具可治理**：每个工具都有 `ToolSpec`，MCP 注册、OpenAI schema、权限、数据范围、超时、版本只维护一份。
2. **结果可消费**：工具统一返回 `ToolResult`，LLM 先看摘要，明细按需展开；每个结论都能追到 `evidence` 和 `as_of`。
3. **运行可追溯**：每次请求是一个 `run`，所有意图、计划、工具调用、审批、回答、成本都写入 `run_events`。
4. **前端可流式**：SSE 只是 `run_events` 的投影，断线可回放，审计仍以事件表为准。

一句话：**先定契约，再写工具；先留痕，再谈智能。**

### 这份骨架不包含

- 真实 MySQL 查询与只读视图（下一步）；
- LLM 意图识别、任务拆解、子 Agent 推理（在契约之上实现）；
- 审批服务、Java 回调、幂等执行（`ActionProposal` 只定契约）；
- 多实例事件总线（当前是进程内 `RunEventBus`，可替换为 Redis Pub/Sub）；
- 权限管理系统（只定义 `UserContext` / `DataScope` / `FieldPolicy` 的形状）。

### 建议阅读顺序

1. `contracts/tool.py`：工具长什么样，为什么返回 `ToolResult`。
2. `contracts/task.py`：主 Agent 和子 Agent 怎么交接。
3. `registry/tools.py`：工具怎么注册、裁剪、调用、超时、上报事件。
4. `runs/emitter.py` + `api/sse.py`：运行怎么留痕、前端怎么流式消费。
5. `examples/pilot_pmt_tool.py`：跑一遍，看到实际输出。

---

## 1. 分层与数据流

```mermaid
flowchart LR
  U[用户 / 前端] --> O[CEOOrchestrator]
  O -->|visible tools| R[ToolRegistry]
  R --> S[ToolSpec]
  S --> H[Domain Tool Handler]
  H --> DB[(HR / PMT / CRM / FS<br/>只读视图)]
  H --> TR[ToolResult]
  TR --> O
  O --> E[RunEventEmitter]
  E --> ST[(RunStore)]
  E --> B[RunEventBus]
  B --> SSE[SSE Projection]
  SSE --> U
```

写操作单独走一条链，LLM 永远不直接调用业务写接口：

```mermaid
flowchart LR
  O[CEOOrchestrator] --> AP[ActionProposal]
  AP --> AR[ApprovalRequest]
  AR --> HU[人工确认]
  HU --> AX[ActionExecution]
  AX --> J[Java 业务接口]
```

---

## 2. 目录结构

```text
ceo-agent-platform/
├── contracts/
│   ├── common.py          # 基础类型：Money / Evidence / Citation / 枚举
│   ├── context.py         # UserContext / DataScope / FieldPolicy
│   ├── tool.py            # ToolSpec / ToolResult / ToolInvocation
│   ├── task.py            # SubTask / DomainResult
│   ├── action.py          # ActionProposal / ApprovalRequest
│   ├── run.py             # RunContext / RunEvent / RunRecord
│   ├── events.py          # SSE 事件与 payload
│   └── __init__.py
├── registry/
│   ├── tools.py           # 唯一工具注册表 + 统一调用入口
│   └── __init__.py
├── runs/
│   ├── store.py           # RunStore：InMemory / SQLite
│   ├── bus.py             # RunEventBus：进程内广播
│   ├── emitter.py         # RunEventEmitter：seq + 落库 + 广播
│   └── __init__.py
├── api/
│   └── sse.py             # /chat/stream/{run_id} SSE 端点
├── mcp_server/
│   └── adapter.py         # MCP 调用 -> registry.invoke
└── examples/
    └── pilot_pmt_tool.py  # 可运行的 PMT 工具样板
```

---

## 3. 关键设计决策

| 决策 | 为什么 | 代价 |
|---|---|---|
| 工具返回 `ToolResult`，不返回裸 rows | 防止上下文爆炸、模型读错列、结论无法溯源 | 每个工具要多写 summary / evidence |
| `ToolSpec` 单一注册表 | MCP、OpenAI、权限、超时、版本只维护一份 | 初期多一点样板代码 |
| `run_events` 是事实来源，SSE 只是投影 | 审计、回放、评测、断线续传都需要 | 需要认真设计事件类型 |
| 权限在 registry + tool 双层执行 | 只裁剪 schema 不等于数据安全 | 每个 SQL 都要带 data_scope 过滤 |
| 写操作只走 `ActionProposal` | 不让 LLM 直接碰业务写接口 | 前端多一步确认 |
| 超时只保证编排层不等待 | Python 线程无法强杀 | 底层 SQL 必须 statement timeout 兜底 |
| 先 InMemory/SQLite，后换存储 | MVP 简单，接口不变 | 多实例前要替换 |

---

## 4. contracts：跨层语言

`contracts/` 是主 Agent、子 Agent、工具层、API 层共同依赖的类型。原则是：

- 上游只依赖契约，不依赖具体工具实现；
- 契约字段一旦对外，就按版本演进，不静默改语义；
- 敏感信息在契约层就用 `Sensitivity` / `FieldPolicy` 标出来。

### 4.1 `contracts/common.py`

基础类型：风险等级、敏感级别、目的、金额、时间范围、证据、引用。

```python
"""跨层共享的基础类型。

设计原则：
- 所有契约使用 Pydantic v2，既能在 Python 内做类型校验，也能直接生成 JSON Schema。
- 金额用 Decimal，序列化为字符串，避免浮点误差。
- 时间统一使用带时区的 UTC；展示层再转 Asia/Shanghai。
"""

from __future__ import annotations

from datetime import datetime, timezone
from decimal import Decimal
from enum import Enum
from typing import Any

from pydantic import BaseModel, ConfigDict, Field, field_serializer


def utcnow() -> datetime:
    return datetime.now(timezone.utc)


class StrictModel(BaseModel):
    """默认禁止未知字段，避免上下游字段漂移被静默忽略。"""

    model_config = ConfigDict(extra="forbid")


class RiskLevel(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"


class Severity(str, Enum):
    INFO = "info"
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"


class Sensitivity(str, Enum):
    PUBLIC = "public"
    INTERNAL = "internal"
    CONFIDENTIAL = "confidential"
    RESTRICTED = "restricted"


class Purpose(str, Enum):
    """数据使用目的。权限判定不只看角色，还要看目的。"""

    ANALYSIS = "analysis"
    APPROVAL = "approval"
    EXPORT = "export"
    DEBUG = "debug"


class Money(StrictModel):
    amount: Decimal
    currency: str = "CNY"
    tax_included: bool | None = None

    @field_serializer("amount")
    def _serialize_amount(self, value: Decimal) -> str:
        return f"{value:.2f}"

    def __str__(self) -> str:
        return f"{self.amount:,.2f} {self.currency}"


class TimeRange(StrictModel):
    start: datetime | None = None
    end: datetime | None = None
    grain: str | None = Field(default=None, description="day/week/month/quarter/year")

    def validate_order(self) -> None:
        if self.start and self.end and self.start > self.end:
            raise ValueError("start must be <= end")


class Evidence(StrictModel):
    """一条可追溯的证据：哪个系统、哪类对象、哪次查询、什么时间。"""

    evidence_id: str
    source_system: str
    object_type: str
    object_ids: list[str] = Field(default_factory=list)
    query_id: str | None = None
    filters: dict[str, Any] = Field(default_factory=dict)
    sql_hash: str | None = None
    as_of: datetime = Field(default_factory=utcnow)
    note: str | None = None


class Citation(StrictModel):
    """最终答案里的引用，指向具体 tool_call 和 evidence。"""

    citation_id: str
    tool_call_id: str
    evidence_id: str
    label: str
```


### 4.2 `contracts/context.py`

`UserContext` 必须由服务端根据登录态构造。`DataScope` 是能力级声明，真正的行级过滤仍要由每个工具在 SQL 层完成；`FieldPolicy` 负责字段脱敏和聚合阈值。

```python
"""用户上下文、数据范围与字段策略。

注意：
- `UserContext` 必须由服务端根据登录态构造，不能直接信任前端传入的 role_code / allowed_tools。
- `DataScope` 是能力级声明；真正的行级过滤仍要由每个 tool 在 SQL 层执行。
- `FieldPolicy` 是字段级策略；tool 返回前必须完成脱敏/聚合，不能把原始敏感字段交给 LLM。
"""

from __future__ import annotations

from pydantic import Field

from contracts.common import Purpose, StrictModel


class DataScope(StrictModel):
    """调用者当前可见的数据范围。空集合表示没有该维度权限。"""

    allow_all: bool = False
    org_codes: set[str] = Field(default_factory=set)
    project_codes: set[str] = Field(default_factory=set)
    job_numbers: set[str] = Field(default_factory=set)
    customer_ids: set[str] = Field(default_factory=set)

    def requires_filter(self) -> bool:
        return not self.allow_all

    def covers(self, other: "DataScope") -> bool:
        if self.allow_all:
            return True
        if other.allow_all:
            return False
        return (
            other.org_codes <= self.org_codes
            and other.project_codes <= self.project_codes
            and other.job_numbers <= self.job_numbers
            and other.customer_ids <= self.customer_ids
        )


class FieldPolicy(StrictModel):
    """字段级策略：脱敏、仅聚合、最小分组。"""

    masked_fields: set[str] = Field(default_factory=set)
    aggregate_only_fields: set[str] = Field(default_factory=set)
    min_group_size: int = 5


class UserContext(StrictModel):
    """一次请求的可信用户上下文。"""

    user_id: str
    job_number: str
    role_code: str
    org_code: str | None = None
    permissions: set[str] = Field(default_factory=set)
    allowed_tools: set[str] = Field(default_factory=set)
    data_scope: DataScope = Field(default_factory=DataScope)
    field_policy: FieldPolicy = Field(default_factory=FieldPolicy)
    purpose: Purpose = Purpose.ANALYSIS
    session_id: str | None = None

    def is_tool_allowed(self, tool_name: str) -> bool:
        return "*" in self.allowed_tools or tool_name in self.allowed_tools

    def has_permissions(self, required: set[str] | frozenset[str]) -> bool:
        return set(required).issubset(self.permissions)
```


### 4.3 `contracts/tool.py`

工具的能力描述与统一返回信封。`summary` 给 LLM，`data` 给需要明细的场景，`metrics` 是口径化后的指标，`evidence` / `as_of` / `source` 用于引用和溯源。

```python
"""Tool 的能力描述、调用输入与统一返回信封。

核心约定：
1. 工具永远返回 `ToolResult`，不把裸 `list[dict]` 交给编排层。
2. `summary` 给 LLM 先看，`data` 是明细，`metrics` 是口径化后的指标。
3. `evidence` / `as_of` / `source` 让最终答案可追溯。
4. `ToolSpec` 是 MCP 注册和 OpenAI tool schema 的唯一来源。
"""

from __future__ import annotations

from datetime import datetime
from enum import Enum
from typing import Any, Callable

from pydantic import BaseModel, ConfigDict, Field

from contracts.common import Evidence, Sensitivity, StrictModel, utcnow


class ToolStatus(str, Enum):
    OK = "ok"
    PARTIAL = "partial"
    ERROR = "error"
    DENIED = "denied"
    TIMEOUT = "timeout"


class ToolError(StrictModel):
    code: str
    message: str
    retryable: bool = False
    details: dict[str, Any] = Field(default_factory=dict)


class MetricValue(StrictModel):
    """一个口径化指标。metric_id 对应 config/metrics.yaml。"""

    metric_id: str
    value: float | int | str | None
    unit: str
    currency: str | None = None
    period: str | None = None
    definition_version: str = "v1"
    as_of: datetime = Field(default_factory=utcnow)


class ToolInvocation(StrictModel):
    """一次工具调用请求。call_id 用于事件流与最终引用。"""

    call_id: str
    run_id: str
    tool_name: str
    arguments: dict[str, Any] = Field(default_factory=dict)
    requested_by: str
    deadline_at: datetime | None = None


class ToolResult(StrictModel):
    tool: str
    status: ToolStatus
    summary: str
    data: list[dict[str, Any]] = Field(default_factory=list)
    metrics: list[MetricValue] = Field(default_factory=list)
    row_count: int = 0
    truncated: bool = False
    as_of: datetime | None = None
    source: str | None = None
    unit: dict[str, str] = Field(default_factory=dict)
    evidence: list[Evidence] = Field(default_factory=list)
    permissions_applied: list[str] = Field(default_factory=list)
    warnings: list[str] = Field(default_factory=list)
    error: ToolError | None = None
    latency_ms: int | None = None
    tool_version: str = "1.0.0"

    # ------------------------------------------------------------------
    # 构造辅助
    # ------------------------------------------------------------------
    @classmethod
    def ok(
        cls,
        *,
        tool: str,
        summary: str,
        data: list[dict[str, Any]] | None = None,
        metrics: list[MetricValue] | None = None,
        row_count: int | None = None,
        truncated: bool = False,
        as_of: datetime | None = None,
        source: str | None = None,
        unit: dict[str, str] | None = None,
        evidence: list[Evidence] | None = None,
        permissions_applied: list[str] | None = None,
        warnings: list[str] | None = None,
        tool_version: str = "1.0.0",
    ) -> "ToolResult":
        data = data or []
        return cls(
            tool=tool,
            status=ToolStatus.OK,
            summary=summary,
            data=data,
            metrics=metrics or [],
            row_count=row_count if row_count is not None else len(data),
            truncated=truncated,
            as_of=as_of or utcnow(),
            source=source,
            unit=unit or {},
            evidence=evidence or [],
            permissions_applied=permissions_applied or [],
            warnings=warnings or [],
            tool_version=tool_version,
        )

    @classmethod
    def fail(
        cls,
        *,
        tool: str,
        code: str,
        message: str,
        retryable: bool = False,
        status: ToolStatus = ToolStatus.ERROR,
        latency_ms: int | None = None,
    ) -> "ToolResult":
        return cls(
            tool=tool,
            status=status,
            summary=f"{tool} 调用失败：{message}",
            error=ToolError(code=code, message=message, retryable=retryable),
            latency_ms=latency_ms,
        )

    @classmethod
    def denied(cls, *, tool: str, message: str) -> "ToolResult":
        return cls.fail(
            tool=tool,
            code="permission_denied",
            message=message,
            retryable=False,
            status=ToolStatus.DENIED,
        )

    @classmethod
    def timeout(cls, *, tool: str, timeout_ms: int) -> "ToolResult":
        return cls.fail(
            tool=tool,
            code="timeout",
            message=f"超过 {timeout_ms}ms 未返回",
            retryable=True,
            status=ToolStatus.TIMEOUT,
        )


class ToolSpec(BaseModel):
    """一个工具的全部元数据，注册一次，多处消费。"""

    model_config = ConfigDict(
        arbitrary_types_allowed=True,
        extra="forbid",
        frozen=True,
    )

    name: str = Field(description="全局唯一工具名，建议 domain__action，例如 pmt__get_project_overview")
    domain: str
    description: str
    input_model: type[BaseModel]
    handler: Callable[..., ToolResult]
    required_permissions: frozenset[str] = frozenset()
    required_scope: frozenset[str] = frozenset()  # org/project/employee/customer
    read_only: bool = True
    sensitivity: Sensitivity = Sensitivity.INTERNAL
    parallel_safe: bool = True
    timeout_ms: int = 10_000
    max_rows: int = 200
    version: str = "1.0.0"
    tags: frozenset[str] = frozenset()

    def openai_schema(self) -> dict[str, Any]:
        """生成 OpenAI function calling 的 tool schema。"""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": self.input_model.model_json_schema(),
            },
        }

    def mcp_schema(self) -> dict[str, Any]:
        """生成 MCP tool 描述。FastMCP 可直接消费。"""
        return {
            "name": self.name,
            "description": self.description,
            "inputSchema": self.input_model.model_json_schema(),
        }
```


### 4.4 `contracts/task.py`

`SubTask` 是编排层交给子 Agent 的最小任务单，不是用户原始问题。`DomainResult` 是子 Agent 返回给编排层的唯一出口，编排层不读域内原始表。

```python
"""主 Agent 与子 Agent 之间的任务契约。

`SubTask` 是编排层交给子 Agent 的最小任务单，不是用户原始问题。
`DomainResult` 是子 Agent 返回给编排层的唯一出口，编排层不再读域内原始表。
"""

from __future__ import annotations

from datetime import datetime
from enum import Enum
from typing import Any

from pydantic import Field

from contracts.action import ActionProposal
from contracts.common import Evidence, Severity, StrictModel, TimeRange, utcnow
from contracts.context import DataScope
from contracts.tool import MetricValue, ToolError


class TaskStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    OK = "ok"
    PARTIAL = "partial"
    FAILED = "failed"
    DENIED = "denied"
    SKIPPED = "skipped"


class TaskBudget(StrictModel):
    max_tool_calls: int = 8
    max_tokens: int = 20_000
    deadline_at: datetime | None = None


class SubTask(StrictModel):
    task_id: str
    run_id: str
    domain: str
    objective: str
    entities: dict[str, Any] = Field(default_factory=dict)
    time_range: TimeRange | None = None
    data_scope: DataScope | None = None
    expected_output: str = ""
    tool_hints: list[str] = Field(default_factory=list)
    depends_on: list[str] = Field(default_factory=list)
    budget: TaskBudget = Field(default_factory=TaskBudget)
    priority: int = 50


class Fact(StrictModel):
    fact_id: str
    statement: str
    metric_id: str | None = None
    value: float | int | str | None = None
    unit: str | None = None
    period: str | None = None
    evidence_ids: list[str] = Field(default_factory=list)
    confidence: float = 1.0


class Finding(StrictModel):
    finding_id: str
    statement: str
    severity: Severity = Severity.INFO
    evidence_ids: list[str] = Field(default_factory=list)


class DomainResult(StrictModel):
    task_id: str
    domain: str
    status: TaskStatus
    summary: str
    facts: list[Fact] = Field(default_factory=list)
    findings: list[Finding] = Field(default_factory=list)
    metrics: list[MetricValue] = Field(default_factory=list)
    actions: list[ActionProposal] = Field(default_factory=list)
    evidence: list[Evidence] = Field(default_factory=list)
    confidence: float = 0.0
    errors: list[ToolError] = Field(default_factory=list)
    started_at: datetime | None = None
    finished_at: datetime | None = None
```


### 4.5 `contracts/action.py`

写操作提案与审批契约。LLM 只能生成 `ActionProposal`；前端只回传 `proposal_id` / `request_id`；所有写操作必须带幂等键。

```python
"""写操作提案与人工审批契约。

原则：
- LLM 只能生成 `ActionProposal`，不能直接调用业务写接口。
- 前端只回传 `proposal_id` / `request_id`，不能回传原始参数。
- 所有写操作必须带幂等键，审批必须精确到 request_id，审批后不重放已执行节点。
"""

from __future__ import annotations

from datetime import datetime
from enum import Enum
from typing import Any, Literal

from pydantic import Field

from contracts.common import Money, RiskLevel, StrictModel, utcnow


class ActionType(str, Enum):
    APPROVE = "approve"
    REJECT = "reject"
    URGE = "urge"
    UPDATE_BUDGET = "update_budget"
    CREATE_TASK = "create_task"
    SEND_NOTIFICATION = "send_notification"
    EXPORT = "export"
    OTHER = "other"


class ActionStatus(str, Enum):
    DRAFT = "draft"
    PENDING_APPROVAL = "pending_approval"
    APPROVED = "approved"
    REJECTED = "rejected"
    EXECUTING = "executing"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    EXPIRED = "expired"
    CANCELLED = "cancelled"


class ApprovalStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    EXPIRED = "expired"


class ActionProposal(StrictModel):
    proposal_id: str
    run_id: str
    task_id: str | None = None
    action_type: ActionType
    title: str
    target: dict[str, Any] = Field(default_factory=dict)
    params: dict[str, Any] = Field(default_factory=dict)
    risk_level: RiskLevel = RiskLevel.MEDIUM
    irreversible: bool = False
    external_side_effect: bool = False
    estimated_cost: Money | None = None
    rationale: str
    evidence_ids: list[str] = Field(default_factory=list)
    idempotency_key: str
    expires_at: datetime | None = None
    status: ActionStatus = ActionStatus.DRAFT
    created_by: str
    created_at: datetime = Field(default_factory=utcnow)
    approval_request_id: str | None = None


class ApprovalRequest(StrictModel):
    request_id: str
    proposal_id: str
    run_id: str
    risk_level: RiskLevel
    summary: str
    consequences_if_declined: str
    requested_by: str
    requested_at: datetime = Field(default_factory=utcnow)
    expires_at: datetime | None = None
    status: ApprovalStatus = ApprovalStatus.PENDING


class ApprovalDecision(StrictModel):
    request_id: str
    decision: Literal["approved", "rejected"]
    decided_by: str
    notes: str = ""
    decided_at: datetime = Field(default_factory=utcnow)


class ActionExecution(StrictModel):
    execution_id: str
    proposal_id: str
    status: ActionStatus
    result: dict[str, Any] = Field(default_factory=dict)
    error: str | None = None
    started_at: datetime = Field(default_factory=utcnow)
    finished_at: datetime | None = None
    idempotency_key: str
```


### 4.6 `contracts/run.py`

运行上下文与 `run_events` 契约。一次用户请求 = 一个 run；`run_events` 是追加式审计日志，SSE 只是它的投影。

```python
"""运行上下文与 run_events 契约。

一次用户请求 = 一个 run。
run_events 是追加式审计日志：意图、计划、工具调用、工具结果、审批、回答、成本、错误。
SSE 只是 run_events 的一个投影，不是第二份事实来源。
"""

from __future__ import annotations

from datetime import datetime
from enum import Enum
from typing import Any

from pydantic import Field

from contracts.common import Citation, Purpose, StrictModel, utcnow
from contracts.context import UserContext
from contracts.tool import ToolError


class RunStatus(str, Enum):
    QUEUED = "queued"
    RUNNING = "running"
    AWAITING_APPROVAL = "awaiting_approval"
    SUCCEEDED = "succeeded"
    PARTIAL = "partial"
    FAILED = "failed"
    CANCELLED = "cancelled"


class RunEventType(str, Enum):
    RUN_STARTED = "run_started"
    INTENT_PARSED = "intent_parsed"
    PLAN_CREATED = "plan_created"
    TOOL_CALLED = "tool_called"
    TOOL_COMPLETED = "tool_completed"
    TOOL_FAILED = "tool_failed"
    APPROVAL_REQUIRED = "approval_required"
    APPROVAL_DECIDED = "approval_decided"
    ANSWER_DELTA = "answer_delta"
    ANSWER_COMPLETED = "answer_completed"
    USAGE_RECORDED = "usage_recorded"
    RUN_FINISHED = "run_finished"
    RUN_FAILED = "run_failed"


class TokenUsage(StrictModel):
    model: str
    prompt_tokens: int = 0
    completion_tokens: int = 0
    total_tokens: int = 0
    cost_usd: float = 0.0
    recorded_at: datetime = Field(default_factory=utcnow)


class RunContext(StrictModel):
    run_id: str
    trace_id: str
    user_ctx: UserContext
    purpose: Purpose
    model: str
    prompt_version: str
    started_at: datetime = Field(default_factory=utcnow)
    deadline_at: datetime | None = None
    status: RunStatus = RunStatus.RUNNING


class RunEvent(StrictModel):
    event_id: str
    run_id: str
    seq: int
    type: RunEventType
    at: datetime = Field(default_factory=utcnow)
    trace_id: str | None = None
    schema_version: str = "1"
    payload: dict[str, Any] = Field(default_factory=dict)


class RunRecord(StrictModel):
    run_id: str
    trace_id: str
    user_id: str
    purpose: Purpose
    status: RunStatus = RunStatus.RUNNING
    input: str
    final_answer: str | None = None
    citations: list[Citation] = Field(default_factory=list)
    usage: list[TokenUsage] = Field(default_factory=list)
    error: ToolError | None = None
    started_at: datetime = Field(default_factory=utcnow)
    finished_at: datetime | None = None
```


### 4.7 `contracts/events.py`

SSE 事件契约。事件按 `seq` 单调递增；断线重连时用 `after_seq` 从 store 回放。

```python
"""SSE 事件契约（run_events 的前端投影）。

前端只消费这些事件；审计、回放、评测读的是 run_events。
事件按 `seq` 单调递增，断线重连时用 Last-Event-ID / seq 续传。
"""

from __future__ import annotations

import uuid
from datetime import datetime
from enum import Enum
from typing import Any

from pydantic import BaseModel, Field

from contracts.common import Citation, RiskLevel, StrictModel, utcnow
from contracts.run import TokenUsage


class SSEEventType(str, Enum):
    INTENT = "intent"
    PLAN = "plan"
    TOOL_CALL = "tool_call"
    TOOL_RESULT = "tool_result"
    APPROVAL_REQUIRED = "approval_required"
    APPROVAL_DECIDED = "approval_decided"
    TOKEN = "token"
    FINAL = "final"
    ERROR = "error"
    DONE = "done"
    HEARTBEAT = "heartbeat"


class IntentPayload(StrictModel):
    intent: str
    domains: list[str] = Field(default_factory=list)
    confidence: float = 0.0
    ambiguities: list[str] = Field(default_factory=list)


class PlanTaskPayload(StrictModel):
    task_id: str
    domain: str
    objective: str
    depends_on: list[str] = Field(default_factory=list)


class PlanPayload(StrictModel):
    plan_id: str
    tasks: list[PlanTaskPayload] = Field(default_factory=list)
    rationale: str = ""


class ToolCallPayload(StrictModel):
    call_id: str
    tool: str
    domain: str
    arguments_preview: dict[str, Any] = Field(default_factory=dict)


class ToolResultPayload(StrictModel):
    call_id: str
    tool: str
    status: str
    summary: str
    row_count: int = 0
    truncated: bool = False
    as_of: datetime | None = None
    error: str | None = None


class ApprovalPayload(StrictModel):
    request_id: str
    proposal_id: str
    risk_level: RiskLevel
    summary: str
    consequences_if_declined: str


class ApprovalDecidedPayload(StrictModel):
    request_id: str
    decision: str
    decided_by: str
    notes: str = ""


class TokenPayload(StrictModel):
    delta: str


class FinalPayload(StrictModel):
    answer: str
    citations: list[Citation] = Field(default_factory=list)
    as_of: datetime | None = None
    confidence: float = 0.0
    limitations: list[str] = Field(default_factory=list)
    usage: list[TokenUsage] = Field(default_factory=list)


class ErrorPayload(StrictModel):
    code: str
    message: str
    retryable: bool = False


class DonePayload(StrictModel):
    status: str


class ChatEvent(StrictModel):
    event_id: str = Field(default_factory=lambda: f"evt_{uuid.uuid4().hex[:12]}")
    run_id: str
    seq: int
    type: SSEEventType
    at: datetime = Field(default_factory=utcnow)
    schema_version: str = "1"
    payload: dict[str, Any] = Field(default_factory=dict)

    @classmethod
    def of(
        cls,
        *,
        run_id: str,
        seq: int,
        event_type: SSEEventType,
        payload: BaseModel | dict[str, Any] | None = None,
    ) -> "ChatEvent":
        if isinstance(payload, BaseModel):
            payload = payload.model_dump(mode="json")
        return cls(run_id=run_id, seq=seq, type=event_type, payload=payload or {})

    @classmethod
    def heartbeat(cls, *, run_id: str, seq: int) -> "ChatEvent":
        return cls.of(run_id=run_id, seq=seq, event_type=SSEEventType.HEARTBEAT)


def to_sse(event: ChatEvent) -> str:
    """序列化为 SSE 帧。event 字段供前端 addEventListener 使用。"""
    return (
        f"id: {event.event_id}\n"
        f"event: {event.type.value}\n"
        f"data: {event.model_dump_json()}\n\n"
    )
```


### 4.8 `contracts/__init__.py`

统一出口，业务代码从 `contracts` 导入，避免深层路径散落。

```python
"""对外契约的统一出口。业务代码从 contracts 导入，避免深层路径散落。"""

from contracts.action import (
    ActionExecution,
    ActionProposal,
    ActionStatus,
    ActionType,
    ApprovalDecision,
    ApprovalRequest,
    ApprovalStatus,
)
from contracts.common import (
    Citation,
    Evidence,
    Money,
    Purpose,
    RiskLevel,
    Sensitivity,
    Severity,
    StrictModel,
    TimeRange,
    utcnow,
)
from contracts.context import DataScope, FieldPolicy, UserContext
from contracts.events import (
    ApprovalDecidedPayload,
    ApprovalPayload,
    ChatEvent,
    DonePayload,
    ErrorPayload,
    FinalPayload,
    IntentPayload,
    PlanPayload,
    PlanTaskPayload,
    SSEEventType,
    TokenPayload,
    ToolCallPayload,
    ToolResultPayload,
    to_sse,
)
from contracts.run import RunContext, RunEvent, RunEventType, RunRecord, RunStatus, TokenUsage
from contracts.task import DomainResult, Fact, Finding, SubTask, TaskBudget, TaskStatus
from contracts.tool import (
    MetricValue,
    ToolError,
    ToolInvocation,
    ToolResult,
    ToolSpec,
    ToolStatus,
)

__all__ = [
    "ActionExecution",
    "ActionProposal",
    "ActionStatus",
    "ActionType",
    "ApprovalDecision",
    "ApprovalDecidedPayload",
    "ApprovalPayload",
    "ApprovalRequest",
    "ApprovalStatus",
    "ChatEvent",
    "Citation",
    "DataScope",
    "DomainResult",
    "DonePayload",
    "ErrorPayload",
    "Evidence",
    "Fact",
    "FieldPolicy",
    "FinalPayload",
    "Finding",
    "IntentPayload",
    "MetricValue",
    "Money",
    "PlanPayload",
    "PlanTaskPayload",
    "Purpose",
    "RiskLevel",
    "RunContext",
    "RunEvent",
    "RunEventType",
    "RunRecord",
    "RunStatus",
    "SSEEventType",
    "Sensitivity",
    "Severity",
    "StrictModel",
    "SubTask",
    "TaskBudget",
    "TaskStatus",
    "TimeRange",
    "TokenPayload",
    "TokenUsage",
    "ToolCallPayload",
    "ToolError",
    "ToolInvocation",
    "ToolResult",
    "ToolResultPayload",
    "ToolSpec",
    "ToolStatus",
    "UserContext",
    "to_sse",
    "utcnow",
]
```


---

## 5. registry：工具的唯一入口

`registry/tools.py` 是整个骨架的核心。它做四件事：

1. **注册**：`ToolSpec` 只注册一次，MCP 和 OpenAI schema 都从它生成。
2. **发现**：按用户权限、数据范围裁剪 `visible_tools` / `openai_tools` / `mcp_tools`。
3. **调用**：权限检查 → 参数校验 → `TOOL_CALLED` 事件 → handler → 截断 → `TOOL_COMPLETED` / `TOOL_FAILED` 事件。
4. **并行**：`invoke_parallel` 逐调用隔离错误和超时，一个工具失败不会拖垮整次回答。

### 调用顺序

```text
invoke()
  → get(ToolSpec)
  → _check_access(role, permissions, data_scope)
  → input_model.model_validate(arguments)
  → emit(TOOL_CALLED)
  → handler(args, user_ctx, run_ctx)
  → _postprocess(截断 / as_of / tool_version)
  → _finish(延迟 / TOOL_COMPLETED 或 TOOL_FAILED)
```

### 两个边界

- **注册表的 scope 检查是能力级**：`required_scope={"project"}` 只保证用户至少有一个 project scope；具体能看哪些项目，仍要由工具把 `ctx.data_scope.project_codes` 写进 SQL。
- **超时只保证编排层不再等待**：Python 线程无法强杀，底层 SQL 必须设置 statement timeout；否则超时后查询可能仍在数据库里跑。

```python
"""工具注册表：唯一事实来源 + 统一调用入口。

它解决四件事：
1. MCP 注册、OpenAI tool schema、权限元数据只维护一份。
2. 每次调用统一做权限、参数校验、超时、截断、事件上报。
3. 工具永远返回 ToolResult，编排层不接触裸数据/裸异常。
4. 并行调用时逐调用隔离错误，一个工具失败不会拖垮整次回答。

注意：
- 注册表的权限检查是“能力级”；行级/字段级过滤必须由每个 tool 在 SQL 层执行。
- 超时只保证编排层不再等待；底层 SQL 仍需 statement timeout 兜底。
"""

from __future__ import annotations

import logging
import threading
import time
import uuid
from concurrent.futures import ThreadPoolExecutor
from concurrent.futures import TimeoutError as FutureTimeout
from typing import Any, Callable, Protocol

from pydantic import BaseModel, ValidationError

from contracts.common import utcnow
from contracts.context import DataScope, UserContext
from contracts.run import RunContext, RunEvent, RunEventType
from contracts.tool import ToolInvocation, ToolResult, ToolSpec, ToolStatus

logger = logging.getLogger(__name__)

SENSITIVE_KEYWORDS = ("password", "secret", "token", "authorization", "salary", "id_card", "phone")


class EventEmitter(Protocol):
    def emit(
        self,
        run_ctx: RunContext,
        event_type: RunEventType,
        payload: dict[str, Any] | None = None,
    ) -> RunEvent: ...


class RegistryError(Exception):
    """注册表使用错误（重复注册、命名不合法等）。"""


class ToolNotFound(RegistryError):
    pass


class ToolDenied(RegistryError):
    pass


class ToolInputInvalid(RegistryError):
    pass


class ToolRegistry:
    def __init__(
        self,
        event_emitter: EventEmitter | None = None,
        max_workers: int = 8,
    ) -> None:
        self._tools: dict[str, ToolSpec] = {}
        self._lock = threading.RLock()
        self._event_emitter = event_emitter
        self._executor = ThreadPoolExecutor(max_workers=max_workers, thread_name_prefix="tool")

    # ------------------------------------------------------------------
    # 注册与发现
    # ------------------------------------------------------------------
    def register(self, spec: ToolSpec) -> ToolSpec:
        if "__" not in spec.name:
            raise RegistryError(
                f"tool name must be '<domain>__<action>', got: {spec.name}"
            )
        with self._lock:
            if spec.name in self._tools:
                raise RegistryError(f"duplicate tool: {spec.name}")
            self._tools[spec.name] = spec
        return spec

    def tool(self, **spec_kwargs: Any) -> Callable[[Callable[..., ToolResult]], ToolSpec]:
        """装饰器：@registry.tool(name=..., domain=..., input_model=..., ...)"""

        def decorator(fn: Callable[..., ToolResult]) -> ToolSpec:
            spec = ToolSpec(handler=fn, **spec_kwargs)
            self.register(spec)
            return spec

        return decorator

    def get(self, name: str) -> ToolSpec:
        with self._lock:
            spec = self._tools.get(name)
        if spec is None:
            raise ToolNotFound(f"unknown tool: {name}")
        return spec

    def list(self) -> list[ToolSpec]:
        with self._lock:
            return list(self._tools.values())

    def names(self) -> list[str]:
        return sorted(spec.name for spec in self.list())

    def visible_tools(self, user_ctx: UserContext) -> list[ToolSpec]:
        return [
            spec
            for spec in self.list()
            if user_ctx.is_tool_allowed(spec.name)
            and user_ctx.has_permissions(spec.required_permissions)
            and self._scope_ok(spec.required_scope, user_ctx.data_scope)
        ]

    def openai_tools(self, user_ctx: UserContext) -> list[dict[str, Any]]:
        return [spec.openai_schema() for spec in self.visible_tools(user_ctx)]

    def mcp_tools(self, user_ctx: UserContext | None = None) -> list[dict[str, Any]]:
        specs = self.visible_tools(user_ctx) if user_ctx else self.list()
        return [spec.mcp_schema() for spec in specs]

    # ------------------------------------------------------------------
    # 调用
    # ------------------------------------------------------------------
    def invoke(
        self,
        name: str,
        arguments: dict[str, Any],
        user_ctx: UserContext,
        run_ctx: RunContext,
        call_id: str | None = None,
    ) -> ToolResult:
        spec = self.get(name)
        call_id = call_id or f"tc_{uuid.uuid4().hex[:12]}"
        started = time.perf_counter()
        future = self._executor.submit(
            self._invoke_inner, spec, arguments, user_ctx, run_ctx, call_id
        )
        try:
            result = future.result(timeout=spec.timeout_ms / 1000)
        except FutureTimeout:
            result = ToolResult.timeout(tool=spec.name, timeout_ms=spec.timeout_ms)
        except Exception as exc:  # 防御性兜底，正常情况下 _invoke_inner 不抛
            logger.exception("unexpected tool invocation error: %s", spec.name)
            result = ToolResult.fail(
                tool=spec.name, code="invocation_error", message=str(exc)
            )
        return self._finish(spec, run_ctx, call_id, result, started)

    def invoke_parallel(
        self,
        invocations: list[ToolInvocation],
        user_ctx: UserContext,
        run_ctx: RunContext,
    ) -> list[ToolResult]:
        """按输入顺序返回结果；每个调用独立超时、独立失败。"""
        futures: list[tuple[ToolInvocation, ToolSpec | None, Any, float]] = []
        for invocation in invocations:
            started = time.perf_counter()
            try:
                spec = self.get(invocation.tool_name)
            except ToolNotFound as exc:
                futures.append((invocation, None, exc, started))
                continue
            future = self._executor.submit(
                self._invoke_inner,
                spec,
                invocation.arguments,
                user_ctx,
                run_ctx,
                invocation.call_id,
            )
            futures.append((invocation, spec, future, started))

        results: list[ToolResult] = []
        for invocation, spec, future_or_error, started in futures:
            if spec is None:
                result = ToolResult.fail(
                    tool=invocation.tool_name,
                    code="tool_not_found",
                    message=str(future_or_error),
                )
                results.append(result)
                continue
            try:
                result = future_or_error.result(timeout=spec.timeout_ms / 1000)
            except FutureTimeout:
                result = ToolResult.timeout(tool=spec.name, timeout_ms=spec.timeout_ms)
            except Exception as exc:
                result = ToolResult.fail(
                    tool=spec.name, code="invocation_error", message=str(exc)
                )
            results.append(self._finish(spec, run_ctx, invocation.call_id, result, started))
        return results

    def close(self) -> None:
        self._executor.shutdown(wait=False, cancel_futures=True)

    # ------------------------------------------------------------------
    # 内部
    # ------------------------------------------------------------------
    def _invoke_inner(
        self,
        spec: ToolSpec,
        arguments: dict[str, Any],
        user_ctx: UserContext,
        run_ctx: RunContext,
        call_id: str,
    ) -> ToolResult:
        try:
            self._check_access(spec, user_ctx)
        except ToolDenied as exc:
            return ToolResult.denied(tool=spec.name, message=str(exc))

        try:
            args = spec.input_model.model_validate(arguments)
        except ValidationError as exc:
            return ToolResult.fail(
                tool=spec.name,
                code="invalid_arguments",
                message=str(exc),
                retryable=False,
            )

        self._emit(
            run_ctx,
            RunEventType.TOOL_CALLED,
            {
                "call_id": call_id,
                "tool": spec.name,
                "domain": spec.domain,
                "arguments_preview": self._redact(arguments),
            },
        )

        try:
            raw = spec.handler(args, user_ctx, run_ctx)
            if not isinstance(raw, ToolResult):
                raise TypeError(
                    f"{spec.name} handler must return ToolResult, got {type(raw).__name__}"
                )
            return self._postprocess(spec, raw)
        except Exception as exc:
            logger.exception("tool %s failed", spec.name)
            return ToolResult.fail(
                tool=spec.name,
                code="tool_error",
                message=str(exc),
                retryable=False,
            )

    def _check_access(self, spec: ToolSpec, user_ctx: UserContext) -> None:
        if not user_ctx.is_tool_allowed(spec.name):
            raise ToolDenied(
                f"tool {spec.name} is not allowed for role {user_ctx.role_code}"
            )
        if not user_ctx.has_permissions(spec.required_permissions):
            missing = sorted(set(spec.required_permissions) - user_ctx.permissions)
            raise ToolDenied(f"missing permissions: {missing}")
        if not self._scope_ok(spec.required_scope, user_ctx.data_scope):
            raise ToolDenied(
                f"data scope does not satisfy {sorted(spec.required_scope)}"
            )

    @staticmethod
    def _scope_ok(required_scope: frozenset[str], scope: DataScope) -> bool:
        if not required_scope or scope.allow_all:
            return True
        available = {
            "org": bool(scope.org_codes),
            "project": bool(scope.project_codes),
            "employee": bool(scope.job_numbers),
            "customer": bool(scope.customer_ids),
        }
        return all(available.get(item, False) for item in required_scope)

    @staticmethod
    def _postprocess(spec: ToolSpec, result: ToolResult) -> ToolResult:
        rows = list(result.data)
        original_count = result.row_count or len(rows)
        truncated = result.truncated
        if len(rows) > spec.max_rows:
            rows = rows[: spec.max_rows]
            truncated = True
        return result.model_copy(
            update={
                "data": rows,
                "row_count": original_count,
                "truncated": truncated,
                "as_of": result.as_of or utcnow(),
                "tool_version": spec.version,
            }
        )

    def _finish(
        self,
        spec: ToolSpec,
        run_ctx: RunContext,
        call_id: str,
        result: ToolResult,
        started: float,
    ) -> ToolResult:
        latency_ms = int((time.perf_counter() - started) * 1000)
        result = result.model_copy(
            update={"latency_ms": latency_ms, "tool_version": spec.version}
        )
        if result.as_of is None:
            result = result.model_copy(update={"as_of": utcnow()})
        if result.row_count == 0 and result.data:
            result = result.model_copy(update={"row_count": len(result.data)})

        failed = result.status in {
            ToolStatus.ERROR,
            ToolStatus.DENIED,
            ToolStatus.TIMEOUT,
        }
        self._emit(
            run_ctx,
            RunEventType.TOOL_FAILED if failed else RunEventType.TOOL_COMPLETED,
            {
                "call_id": call_id,
                "tool": spec.name,
                "domain": spec.domain,
                "status": result.status.value,
                "summary": result.summary,
                "row_count": result.row_count,
                "truncated": result.truncated,
                "latency_ms": latency_ms,
                "as_of": result.as_of.isoformat() if result.as_of else None,
                "error": result.error.model_dump(mode="json") if result.error else None,
            },
        )
        return result

    def _emit(
        self,
        run_ctx: RunContext,
        event_type: RunEventType,
        payload: dict[str, Any],
    ) -> None:
        if self._event_emitter is None:
            return
        try:
            self._event_emitter.emit(run_ctx, event_type, payload)
        except Exception:
            logger.exception("failed to emit run event: %s", event_type)

    @classmethod
    def _redact(cls, value: Any) -> Any:
        if isinstance(value, dict):
            return {
                key: (
                    "***"
                    if any(word in key.lower() for word in SENSITIVE_KEYWORDS)
                    else cls._redact(item)
                )
                for key, item in value.items()
            }
        if isinstance(value, list):
            return [cls._redact(item) for item in value]
        return value
```


### `registry/__init__.py`

```python
from registry.tools import (
    EventEmitter,
    RegistryError,
    ToolDenied,
    ToolInputInvalid,
    ToolNotFound,
    ToolRegistry,
)

__all__ = [
    "EventEmitter",
    "RegistryError",
    "ToolDenied",
    "ToolInputInvalid",
    "ToolNotFound",
    "ToolRegistry",
]
```


### 5.1 MCP 适配层

MCP 是传输层，不是治理边界。不要直接把 `ToolSpec.handler` 挂到 MCP，因为 handler 需要 `UserContext` / `RunContext`，必须由适配层根据 MCP 会话构造。

推荐做法：

- MCP 只暴露包装函数；
- 包装函数把 kwargs 交给 `McpToolAdapter.call()`；
- 权限、超时、审计、截断仍然走 `ToolRegistry`；
- `list_tools` 按当前会话裁剪，避免 LLM 看到无权使用的工具。

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("lianyu-enterprise-readonly")
adapter = McpToolAdapter(registry, resolve_context)


@mcp.tool()
def pmt__get_project_overview(
    project_code: str | None = None,
    status: str | None = None,
):
    return adapter.call(
        "pmt__get_project_overview",
        {"project_code": project_code, "status": status},
        current_session(),
    )
```

`mcp_server/adapter.py`：

```python
"""MCP 适配层：MCP 只是传输，治理仍在 registry。

不要直接把 ToolSpec.handler 挂到 MCP：
handler 需要 UserContext / RunContext，必须由适配层根据 MCP 会话构造。
"""

from __future__ import annotations

from typing import Any, Protocol

from contracts.context import UserContext
from contracts.run import RunContext
from contracts.tool import ToolResult
from registry.tools import ToolRegistry


class ContextResolver(Protocol):
    def __call__(self, session: Any) -> tuple[UserContext, RunContext]: ...


class McpToolAdapter:
    def __init__(self, registry: ToolRegistry, resolve_context: ContextResolver) -> None:
        self._registry = registry
        self._resolve_context = resolve_context

    def call(
        self,
        tool_name: str,
        arguments: dict[str, Any],
        session: Any,
    ) -> dict[str, Any]:
        user_ctx, run_ctx = self._resolve_context(session)
        result: ToolResult = self._registry.invoke(
            tool_name, arguments, user_ctx, run_ctx
        )
        return result.model_dump(mode="json")

    def list_tools(self, session: Any) -> list[dict[str, Any]]:
        user_ctx, _ = self._resolve_context(session)
        return self._registry.mcp_tools(user_ctx)
```


---

## 6. run_events：可审计的运行轨迹

`run_events` 的设计目标是：**任何一次回答，都能回答“谁在什么时间、用什么权限、查了什么数据、为什么得出这个结论”。**

### 6.1 `runs/store.py`

`RunStore` 是接口，MVP 用 `InMemoryRunStore` 跑测试，本地/单机用 `SQLiteRunStore`。生产环境换成 MySQL/Postgres 实现，接口不变。

```python
"""run_events 持久化。

`RunStore` 是接口；MVP 可以先用 InMemory，本地/单机用 SQLite。
事件是追加式的，`seq` 由 RunEventEmitter 统一分配。
"""

from __future__ import annotations

import sqlite3
import threading
from pathlib import Path
from typing import Protocol

from contracts.common import Citation, utcnow
from contracts.run import RunEvent, RunRecord, RunStatus, TokenUsage
from contracts.tool import ToolError


class RunStore(Protocol):
    def create(self, record: RunRecord) -> None: ...

    def append(self, event: RunEvent) -> None: ...

    def get(self, run_id: str) -> RunRecord | None: ...

    def events(self, run_id: str, after_seq: int = 0) -> list[RunEvent]: ...

    def finish(
        self,
        run_id: str,
        *,
        status: RunStatus,
        final_answer: str | None = None,
        citations: list[Citation] | None = None,
        usage: list[TokenUsage] | None = None,
        error: ToolError | None = None,
    ) -> None: ...


class InMemoryRunStore:
    """测试与本地开发用。进程重启后丢失。"""

    def __init__(self) -> None:
        self._runs: dict[str, RunRecord] = {}
        self._events: dict[str, list[RunEvent]] = {}
        self._lock = threading.RLock()

    def create(self, record: RunRecord) -> None:
        with self._lock:
            if record.run_id in self._runs:
                raise ValueError(f"duplicate run_id: {record.run_id}")
            self._runs[record.run_id] = record
            self._events.setdefault(record.run_id, [])

    def append(self, event: RunEvent) -> None:
        with self._lock:
            items = self._events.setdefault(event.run_id, [])
            if any(item.event_id == event.event_id for item in items):
                raise ValueError(f"duplicate event_id: {event.event_id}")
            items.append(event)

    def get(self, run_id: str) -> RunRecord | None:
        with self._lock:
            return self._runs.get(run_id)

    def events(self, run_id: str, after_seq: int = 0) -> list[RunEvent]:
        with self._lock:
            return sorted(
                (item for item in self._events.get(run_id, []) if item.seq > after_seq),
                key=lambda item: item.seq,
            )

    def finish(
        self,
        run_id: str,
        *,
        status: RunStatus,
        final_answer: str | None = None,
        citations: list[Citation] | None = None,
        usage: list[TokenUsage] | None = None,
        error: ToolError | None = None,
    ) -> None:
        with self._lock:
            record = self._runs.get(run_id)
            if record is None:
                raise KeyError(f"unknown run_id: {run_id}")
            self._runs[run_id] = record.model_copy(
                update={
                    "status": status,
                    "final_answer": final_answer,
                    "citations": citations or record.citations,
                    "usage": usage or record.usage,
                    "error": error,
                    "finished_at": utcnow(),
                }
            )


class SQLiteRunStore:
    """单机持久化。生产环境可替换为 MySQL/Postgres 实现，接口不变。"""

    def __init__(self, path: str | Path = "./data/runs.sqlite3") -> None:
        self.path = Path(path)
        self.path.parent.mkdir(parents=True, exist_ok=True)
        self._init_schema()

    def _connect(self) -> sqlite3.Connection:
        conn = sqlite3.connect(self.path, timeout=30)
        conn.row_factory = sqlite3.Row
        return conn

    def _init_schema(self) -> None:
        with self._connect() as conn:
            conn.executescript(
                """
                CREATE TABLE IF NOT EXISTS runs (
                  run_id TEXT PRIMARY KEY,
                  status TEXT NOT NULL,
                  user_id TEXT NOT NULL,
                  started_at TEXT NOT NULL,
                  record_json TEXT NOT NULL
                );
                CREATE TABLE IF NOT EXISTS run_events (
                  event_id TEXT PRIMARY KEY,
                  run_id TEXT NOT NULL,
                  seq INTEGER NOT NULL,
                  type TEXT NOT NULL,
                  event_json TEXT NOT NULL,
                  UNIQUE(run_id, seq)
                );
                CREATE INDEX IF NOT EXISTS idx_run_events_run_seq
                  ON run_events(run_id, seq);
                """
            )

    def create(self, record: RunRecord) -> None:
        with self._connect() as conn:
            conn.execute(
                "INSERT INTO runs(run_id, status, user_id, started_at, record_json) "
                "VALUES (?, ?, ?, ?, ?)",
                (
                    record.run_id,
                    record.status.value,
                    record.user_id,
                    record.started_at.isoformat(),
                    record.model_dump_json(),
                ),
            )

    def append(self, event: RunEvent) -> None:
        with self._connect() as conn:
            conn.execute(
                "INSERT INTO run_events(event_id, run_id, seq, type, event_json) "
                "VALUES (?, ?, ?, ?, ?)",
                (
                    event.event_id,
                    event.run_id,
                    event.seq,
                    event.type.value,
                    event.model_dump_json(),
                ),
            )

    def get(self, run_id: str) -> RunRecord | None:
        with self._connect() as conn:
            row = conn.execute(
                "SELECT record_json FROM runs WHERE run_id = ?", (run_id,)
            ).fetchone()
        return RunRecord.model_validate_json(row["record_json"]) if row else None

    def events(self, run_id: str, after_seq: int = 0) -> list[RunEvent]:
        with self._connect() as conn:
            rows = conn.execute(
                "SELECT event_json FROM run_events WHERE run_id = ? AND seq > ? "
                "ORDER BY seq",
                (run_id, after_seq),
            ).fetchall()
        return [RunEvent.model_validate_json(row["event_json"]) for row in rows]

    def finish(
        self,
        run_id: str,
        *,
        status: RunStatus,
        final_answer: str | None = None,
        citations: list[Citation] | None = None,
        usage: list[TokenUsage] | None = None,
        error: ToolError | None = None,
    ) -> None:
        record = self.get(run_id)
        if record is None:
            raise KeyError(f"unknown run_id: {run_id}")

        updated = record.model_copy(
            update={
                "status": status,
                "final_answer": final_answer,
                "citations": citations or record.citations,
                "usage": usage or record.usage,
                "error": error,
                "finished_at": utcnow(),
            }
        )
        with self._connect() as conn:
            conn.execute(
                "UPDATE runs SET status = ?, record_json = ? WHERE run_id = ?",
                (status.value, updated.model_dump_json(), run_id),
            )
```


### 6.2 `runs/bus.py`

进程内广播，供 SSE 订阅。`publish` 可能从工具线程调用，所以用 `loop.call_soon_threadsafe`；队列满时丢弃事件，客户端重连后从 store 回放。

```python
"""进程内 run_event 广播，供 SSE 订阅。

生产环境如果多进程/多实例，把这里替换为 Redis Pub/Sub 或消息队列即可，
SSE 端和 ToolRegistry 的接口不变。
"""

from __future__ import annotations

import asyncio
import threading

from contracts.run import RunEvent


class RunEventBus:
    def __init__(self) -> None:
        self._subscribers: dict[str, set[asyncio.Queue[RunEvent]]] = {}
        self._lock = threading.Lock()
        self._loop: asyncio.AbstractEventLoop | None = None

    def bind_loop(self, loop: asyncio.AbstractEventLoop) -> None:
        """在 FastAPI startup 时绑定主事件循环，Tool 线程 publish 时才能线程安全。"""
        self._loop = loop

    def subscribe(self, run_id: str, maxsize: int = 1000) -> asyncio.Queue[RunEvent]:
        queue: asyncio.Queue[RunEvent] = asyncio.Queue(maxsize=maxsize)
        with self._lock:
            self._subscribers.setdefault(run_id, set()).add(queue)
        return queue

    def unsubscribe(self, run_id: str, queue: asyncio.Queue[RunEvent]) -> None:
        with self._lock:
            subscribers = self._subscribers.get(run_id)
            if not subscribers:
                return
            subscribers.discard(queue)
            if not subscribers:
                self._subscribers.pop(run_id, None)

    def publish(self, event: RunEvent) -> None:
        with self._lock:
            subscribers = list(self._subscribers.get(event.run_id, ()))
        for queue in subscribers:
            loop = self._loop
            if loop is not None and loop.is_running():
                loop.call_soon_threadsafe(self._safe_put, queue, event)
            else:
                self._safe_put(queue, event)

    @staticmethod
    def _safe_put(queue: asyncio.Queue[RunEvent], event: RunEvent) -> None:
        try:
            queue.put_nowait(event)
        except asyncio.QueueFull:
            # 慢消费者：丢弃事件但保留 seq，由客户端重连时从 store 补拉。
            pass
```


### 6.3 `runs/emitter.py`

统一分配 `seq`，先落库再广播。约束：同一进程内一个 run 只用一个 emitter；多实例部署时把 `seq` 换成数据库序列或 Redis INCR。

```python
"""run_event 写入器：统一分配 seq，然后落库并广播。

约束：
- 同一进程内一个 run 只用一个 emitter，保证 seq 单调递增。
- 多进程/多实例部署时，seq 应改为数据库序列或 Redis INCR，接口不变。
"""

from __future__ import annotations

import threading
import uuid
from datetime import date, datetime
from decimal import Decimal
from enum import Enum
from typing import Any

from pydantic import BaseModel

from contracts.run import RunContext, RunEvent, RunEventType
from runs.bus import RunEventBus
from runs.store import RunStore


def _jsonable(value: Any) -> Any:
    if isinstance(value, BaseModel):
        return value.model_dump(mode="json")
    if isinstance(value, Enum):
        return value.value
    if isinstance(value, dict):
        return {str(key): _jsonable(item) for key, item in value.items()}
    if isinstance(value, (list, tuple, set)):
        return [_jsonable(item) for item in value]
    if isinstance(value, Decimal):
        return f"{value:.2f}"
    if isinstance(value, (datetime, date)):
        return value.isoformat()
    return value


class RunEventEmitter:
    def __init__(self, store: RunStore, bus: RunEventBus | None = None) -> None:
        self._store = store
        self._bus = bus
        self._seq: dict[str, int] = {}
        self._lock = threading.Lock()

    def emit(
        self,
        run_ctx: RunContext,
        event_type: RunEventType,
        payload: dict[str, Any] | None = None,
    ) -> RunEvent:
        with self._lock:
            seq = self._seq.get(run_ctx.run_id, 0) + 1
            self._seq[run_ctx.run_id] = seq

        event = RunEvent(
            event_id=f"evt_{uuid.uuid4().hex[:12]}",
            run_id=run_ctx.run_id,
            seq=seq,
            type=event_type,
            trace_id=run_ctx.trace_id,
            payload=_jsonable(payload or {}),
        )
        self._store.append(event)
        if self._bus is not None:
            self._bus.publish(event)
        return event

    def reset(self, run_id: str) -> None:
        """仅测试使用；生产不要重置已持久化的 run。"""
        with self._lock:
            self._seq.pop(run_id, None)
```


### 6.4 事件生命周期

| run_event | 触发时机 | 关键 payload | 对应 SSE |
|---|---|---|---|
| `RUN_STARTED` | run 创建后 | `input` | 不推送 |
| `INTENT_PARSED` | 意图识别完成 | `intent` / `domains` / `confidence` / `ambiguities` | `intent` |
| `PLAN_CREATED` | 任务拆解完成 | `plan_id` / `tasks` / `rationale` | `plan` |
| `TOOL_CALLED` | 工具执行前 | `call_id` / `tool` / `arguments_preview` | `tool_call` |
| `TOOL_COMPLETED` | 工具成功/部分成功 | `call_id` / `summary` / `row_count` / `as_of` | `tool_result` |
| `TOOL_FAILED` | 工具失败/拒绝/超时 | `call_id` / `status` / `error` | `tool_result` |
| `APPROVAL_REQUIRED` | 高风险动作提案后 | `request_id` / `proposal_id` / `risk_level` | `approval_required` |
| `APPROVAL_DECIDED` | 人工审批后 | `request_id` / `decision` / `decided_by` | `approval_decided` |
| `ANSWER_DELTA` | 流式生成中 | `delta` | `token` |
| `ANSWER_COMPLETED` | 最终回答生成 | `answer` / `citations` / `usage` | `final` |
| `USAGE_RECORDED` | token/成本结算 | `prompt_tokens` / `completion_tokens` / `cost_usd` | 不推送（并入 final） |
| `RUN_FINISHED` | run 正常结束 | `status` | `done` |
| `RUN_FAILED` | run 异常结束 | `code` / `message` / `retryable` | `error` |

### `runs/__init__.py`

```python
from runs.bus import RunEventBus
from runs.emitter import RunEventEmitter
from runs.store import InMemoryRunStore, RunStore, SQLiteRunStore

__all__ = [
    "InMemoryRunStore",
    "RunEventBus",
    "RunEventEmitter",
    "RunStore",
    "SQLiteRunStore",
]
```


---

## 7. SSE：run_events 的投影

`api/sse.py` 做三件事：

1. 先回放 `store.events(run_id, after_seq)`，支持断线重连；
2. 再订阅 `RunEventBus`，实时推送；
3. 15 秒没有事件就发 `heartbeat`，避免代理超时；遇到 `RUN_FINISHED` / `RUN_FAILED` 终止。

### 7.1 `api/sse.py`

```python
"""SSE 端点：把 run_events 投影成前端事件流。

特点：
- 先回放 store 中 `seq > after_seq` 的历史事件，再接实时 bus，断线可续。
- 每 15 秒发 heartbeat，避免代理超时。
- 前端只读 SSE；审计/回放仍以 run_events 为准。
"""

from __future__ import annotations

import asyncio
from typing import AsyncIterator

from fastapi import APIRouter, Depends, Query, Request
from fastapi.responses import StreamingResponse

from contracts.events import ChatEvent, SSEEventType, to_sse
from contracts.run import RunEvent, RunEventType
from runs.bus import RunEventBus
from runs.store import RunStore

router = APIRouter()

_EVENT_MAP: dict[RunEventType, SSEEventType] = {
    RunEventType.INTENT_PARSED: SSEEventType.INTENT,
    RunEventType.PLAN_CREATED: SSEEventType.PLAN,
    RunEventType.TOOL_CALLED: SSEEventType.TOOL_CALL,
    RunEventType.TOOL_COMPLETED: SSEEventType.TOOL_RESULT,
    RunEventType.TOOL_FAILED: SSEEventType.TOOL_RESULT,
    RunEventType.APPROVAL_REQUIRED: SSEEventType.APPROVAL_REQUIRED,
    RunEventType.APPROVAL_DECIDED: SSEEventType.APPROVAL_DECIDED,
    RunEventType.ANSWER_DELTA: SSEEventType.TOKEN,
    RunEventType.ANSWER_COMPLETED: SSEEventType.FINAL,
    RunEventType.RUN_FAILED: SSEEventType.ERROR,
    RunEventType.RUN_FINISHED: SSEEventType.DONE,
}

_TERMINAL = {RunEventType.RUN_FINISHED, RunEventType.RUN_FAILED}


def project(event: RunEvent) -> ChatEvent | None:
    """run_event -> SSE event；不需要暴露给前端的内部事件返回 None。"""
    sse_type = _EVENT_MAP.get(event.type)
    if sse_type is None:
        return None
    return ChatEvent(
        event_id=event.event_id,
        run_id=event.run_id,
        seq=event.seq,
        type=sse_type,
        at=event.at,
        schema_version=event.schema_version,
        payload=event.payload,
    )


# 在 app 启动时用 app.dependency_overrides 注入真实实例。
def get_bus() -> RunEventBus:
    raise RuntimeError("RunEventBus is not wired")


def get_store() -> RunStore:
    raise RuntimeError("RunStore is not wired")


@router.get("/chat/stream/{run_id}")
async def stream_run(
    request: Request,
    run_id: str,
    after_seq: int = Query(default=0, ge=0, description="从该 seq 之后开始回放"),
    bus: RunEventBus = Depends(get_bus),
    store: RunStore = Depends(get_store),
) -> StreamingResponse:
    queue = bus.subscribe(run_id)

    async def generator() -> AsyncIterator[str]:
        last_seq = after_seq
        finished = False
        try:
            # 1) 回放历史，支持断线重连
            for event in store.events(run_id, after_seq=after_seq):
                last_seq = max(last_seq, event.seq)
                chat_event = project(event)
                if chat_event is not None:
                    yield to_sse(chat_event)
                if event.type in _TERMINAL:
                    finished = True
            if finished:
                return

            # 2) 实时消费
            while not await request.is_disconnected():
                try:
                    event = await asyncio.wait_for(queue.get(), timeout=15)
                except asyncio.TimeoutError:
                    yield to_sse(ChatEvent.heartbeat(run_id=run_id, seq=last_seq))
                    continue
                if event.seq <= last_seq:
                    continue
                last_seq = event.seq
                chat_event = project(event)
                if chat_event is not None:
                    yield to_sse(chat_event)
                if event.type in _TERMINAL:
                    break
        finally:
            bus.unsubscribe(run_id, queue)

    return StreamingResponse(
        generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",
        },
    )
```


### 7.2 SSE 帧示例

```text
id: evt_8f2c1a9b3d4e
event: tool_result
data: {"event_id":"evt_8f2c1a9b3d4e","run_id":"run_demo_001","seq":5,"type":"tool_result","at":"2026-12-04T11:42:18Z","schema_version":"1","payload":{"call_id":"tc_p001","tool":"pmt__get_project_overview","status":"ok","summary":"共 2 个在建项目，其中 P002 成本偏差率 21%，超过 15% 阈值。","row_count":2,"truncated":false,"as_of":"2026-12-04T11:42:18Z","error":null}}

id: evt_2b7d4c1e8a90
event: final
data: {"event_id":"evt_2b7d4c1e8a90","run_id":"run_demo_001","seq":11,"type":"final","at":"2026-12-04T11:42:19Z","schema_version":"1","payload":{"answer":"当前 2 个在建项目，P002 成本偏差率 21%，建议优先核查。","citations":[{"citation_id":"c1","tool_call_id":"tc_p001","evidence_id":"ev_pmt_001","label":"PMT 项目概况"}],"as_of":"2026-12-04T11:42:19Z","confidence":0.85,"limitations":["未关联 FS 现金流，结论仅基于 PMT 数据"],"usage":[]}}
```

### 7.3 前端消费方式

```javascript
const es = new EventSource(`/chat/stream/${runId}?after_seq=${lastSeq}`);

es.addEventListener("intent", (e) => renderIntent(JSON.parse(e.data).payload));
es.addEventListener("plan", (e) => renderPlan(JSON.parse(e.data).payload));
es.addEventListener("tool_call", (e) => renderToolCall(JSON.parse(e.data).payload));
es.addEventListener("tool_result", (e) => renderToolResult(JSON.parse(e.data).payload));
es.addEventListener("approval_required", (e) => showApproval(JSON.parse(e.data).payload));
es.addEventListener("token", (e) => appendToken(JSON.parse(e.data).payload.delta));
es.addEventListener("final", (e) => renderFinal(JSON.parse(e.data).payload));
es.addEventListener("done", () => es.close());
```

---

## 8. 可运行示例

`examples/pilot_pmt_tool.py` 用假数据演示完整链路，不连接数据库：

- 注册一个 `pmt__get_project_overview` 工具；
- 生成 OpenAI tool schema；
- 正常调用、并行调用、权限不足拒绝；
- 写入 `run_events` 并打印。

```python
"""可运行的契约/注册表演示（不连数据库）。

运行：
    PYTHONPATH=. python examples/pilot_pmt_tool.py
"""

from __future__ import annotations

import json

from pydantic import BaseModel, ConfigDict

from contracts import (
    DataScope,
    Evidence,
    IntentPayload,
    MetricValue,
    PlanPayload,
    PlanTaskPayload,
    Purpose,
    RunContext,
    RunEventType,
    RunRecord,
    RunStatus,
    ToolInvocation,
    ToolResult,
    UserContext,
    utcnow,
)
from contracts.events import FinalPayload
from registry import ToolRegistry
from runs import InMemoryRunStore, RunEventBus, RunEventEmitter


class ProjectOverviewInput(BaseModel):
    model_config = ConfigDict(extra="forbid")

    project_code: str | None = None
    status: str | None = None


store = InMemoryRunStore()
bus = RunEventBus()
emitter = RunEventEmitter(store, bus)
registry = ToolRegistry(event_emitter=emitter)


@registry.tool(
    name="pmt__get_project_overview",
    domain="PMT",
    description="查询 PMT 项目概况、进度、预算与实际成本偏差率",
    input_model=ProjectOverviewInput,
    required_permissions={"pmt.read"},
    required_scope={"project"},
    timeout_ms=3000,
    max_rows=100,
)
def get_project_overview(
    args: ProjectOverviewInput,
    ctx: UserContext,
    run: RunContext,
) -> ToolResult:
    # 真实实现：用 args 生成参数化 SQL，并把 ctx.data_scope 强制写进 WHERE。
    rows = [
        {
            "project_code": "P001",
            "project_name": "华东交付项目",
            "status": "IN_PROGRESS",
            "progress": 0.62,
            "budget_amount": 1_200_000.0,
            "actual_cost": 860_000.0,
            "cost_variance_rate": 0.08,
        },
        {
            "project_code": "P002",
            "project_name": "华南升级项目",
            "status": "IN_PROGRESS",
            "progress": 0.35,
            "budget_amount": 800_000.0,
            "actual_cost": 720_000.0,
            "cost_variance_rate": 0.21,
        },
    ]

    evidence = [
        Evidence(
            evidence_id="ev_pmt_001",
            source_system="enterprise_portal",
            object_type="pmt_project",
            object_ids=[row["project_code"] for row in rows],
            query_id="q_pilot_001",
            filters={"status": args.status, "deleted": 0},
            as_of=utcnow(),
        )
    ]
    metrics = [
        MetricValue(
            metric_id="project.cost_variance_rate",
            value=0.08,
            unit="ratio",
            period="2026-11",
            as_of=utcnow(),
        )
    ]
    return ToolResult.ok(
        tool="pmt__get_project_overview",
        summary="共 2 个在建项目，其中 P002 成本偏差率 21%，超过 15% 阈值。",
        data=rows,
        metrics=metrics,
        as_of=utcnow(),
        source="enterprise_portal.pmt_project",
        evidence=evidence,
        permissions_applied=[f"role:{ctx.role_code}", "scope:project"],
        warnings=["P002 成本偏差率超过阈值"],
    )


def main() -> None:
    user_ctx = UserContext(
        user_id="u_1001",
        job_number="E1001",
        role_code="CEO",
        org_code="ORG_01",
        permissions={"pmt.read", "hr.read"},
        allowed_tools={"*"},
        data_scope=DataScope(allow_all=True),
        purpose=Purpose.ANALYSIS,
    )
    run_ctx = RunContext(
        run_id="run_demo_001",
        trace_id="trace_demo_001",
        user_ctx=user_ctx,
        purpose=Purpose.ANALYSIS,
        model="deepseek-chat",
        prompt_version="pilot-v1",
    )
    store.create(
        RunRecord(
            run_id=run_ctx.run_id,
            trace_id=run_ctx.trace_id,
            user_id=user_ctx.user_id,
            purpose=user_ctx.purpose,
            input="看一下当前在建项目的成本和延期风险",
        )
    )

    emitter.emit(run_ctx, RunEventType.RUN_STARTED, {"input": "看一下当前在建项目的成本和延期风险"})
    emitter.emit(
        run_ctx,
        RunEventType.INTENT_PARSED,
        IntentPayload(
            intent="项目成本与延期风险分析",
            domains=["PMT", "FS"],
            confidence=0.88,
            ambiguities=["未指定项目范围，默认全部在建项目"],
        ),
    )
    emitter.emit(
        run_ctx,
        RunEventType.PLAN_CREATED,
        PlanPayload(
            plan_id="plan_demo_001",
            rationale="先查 PMT 项目概况，再按需关联 FS 成本与 HR 在岗状态",
            tasks=[
                PlanTaskPayload(
                    task_id="task_pmt_001",
                    domain="PMT",
                    objective="查询在建项目成本偏差与延期情况",
                )
            ],
        ),
    )

    # 1) 单次调用
    result = registry.invoke(
        "pmt__get_project_overview",
        {"status": "IN_PROGRESS"},
        user_ctx,
        run_ctx,
    )
    print("=== ToolResult ===")
    print(json.dumps(json.loads(result.model_dump_json()), ensure_ascii=False, indent=2))

    # 2) 并行调用（逐调用隔离）
    parallel = registry.invoke_parallel(
        [
            ToolInvocation(
                call_id="tc_p001",
                run_id=run_ctx.run_id,
                tool_name="pmt__get_project_overview",
                arguments={"project_code": "P001"},
                requested_by=user_ctx.user_id,
            ),
            ToolInvocation(
                call_id="tc_p002",
                run_id=run_ctx.run_id,
                tool_name="pmt__get_project_overview",
                arguments={"project_code": "P002"},
                requested_by=user_ctx.user_id,
            ),
        ],
        user_ctx,
        run_ctx,
    )
    print("\n=== Parallel statuses ===", [item.status.value for item in parallel])

    # 3) 权限不足：没有 project scope，工具应该在调用前被拒绝
    limited_ctx = user_ctx.model_copy(
        update={"data_scope": DataScope(org_codes={"ORG_01"})}
    )
    denied = registry.invoke(
        "pmt__get_project_overview",
        {"status": "IN_PROGRESS"},
        limited_ctx,
        run_ctx,
    )
    print("\n=== Denied status ===", denied.status.value, denied.error.code if denied.error else "")

    # 4) 最终回答与运行收尾
    answer = "当前 2 个在建项目，P002 成本偏差率 21%，建议优先核查；P001 暂在可控范围。"
    emitter.emit(
        run_ctx,
        RunEventType.ANSWER_COMPLETED,
        FinalPayload(
            answer=answer,
            citations=[
                {
                    "citation_id": "c1",
                    "tool_call_id": "tc_p001",
                    "evidence_id": "ev_pmt_001",
                    "label": "PMT 项目概况",
                }
            ],
            as_of=utcnow(),
            confidence=0.85,
            limitations=["未关联 FS 现金流，结论仅基于 PMT 数据"],
        ),
    )
    emitter.emit(run_ctx, RunEventType.RUN_FINISHED, {"status": "succeeded"})
    store.finish(
        run_ctx.run_id,
        status=RunStatus.SUCCEEDED,
        final_answer=answer,
    )

    print("\n=== OpenAI tool schema ===")
    schema = registry.openai_tools(user_ctx)[0]
    print(schema["function"]["name"])
    print(json.dumps(schema["function"]["parameters"], ensure_ascii=False, indent=2)[:600])

    print("\n=== run_events ===")
    for event in store.events(run_ctx.run_id):
        print(
            event.seq,
            event.type.value,
            event.payload.get("tool", ""),
            event.payload.get("status", ""),
        )


if __name__ == "__main__":
    main()
```


### 运行结果（节选）

```text
=== Parallel statuses === ['ok', 'ok']
=== Denied status === denied permission_denied

=== OpenAI tool schema ===
pmt__get_project_overview
{
  "additionalProperties": false,
  "properties": {
    "project_code": {"anyOf": [{"type": "string"}, {"type": "null"}], "default": null},
    "status": {"anyOf": [{"type": "string"}, {"type": "null"}], "default": null}
  },
  "title": "ProjectOverviewInput",
  "type": "object"
}

=== run_events ===
1 run_started
2 intent_parsed
3 plan_created
4 tool_called pmt__get_project_overview
5 tool_completed pmt__get_project_overview ok
6 tool_called pmt__get_project_overview
7 tool_called pmt__get_project_overview
8 tool_completed pmt__get_project_overview ok
9 tool_completed pmt__get_project_overview ok
10 tool_failed pmt__get_project_overview denied
11 answer_completed
12 run_finished succeeded
```

---

## 9. 与现有骨架的迁移映射

| 现有骨架 | 新骨架 | 迁移动作 |
|---|---|---|
| `TOOL_SCHEMAS` 手写列表 | `ToolSpec` 注册表 | 删除重复列表，从 `registry.openai_tools()` 生成 |
| `get_project_overview(**kwargs) -> list[dict]` | `handler(args, ctx, run) -> ToolResult` | 增加 `input_model`、`summary`、`evidence`、`as_of` |
| `BaseSubAgent.run(user_query, params, ctx)` | `run(task: SubTask, ctx) -> DomainResult` | 编排层传拆解后的任务单，不传原始问题 |
| `UserContext.allowed_tools` | 服务端构造 + `DataScope` / `FieldPolicy` | `auth_guard` 生成上下文，工具 SQL 带 scope 过滤 |
| `action_router` 接收原始参数 | `ActionProposal` + `proposal_id` | 前端只传 proposal_id，服务端校验幂等键 |
| `handle()` 返回字符串 | `RunEventEmitter` + `run_events` | 编排层发事件，SSE 只做投影 |
| `deleted = 0` 到处重复 | 只读视图 | 在 `mcp_server/db.py` 统一走视图；本骨架暂未包含 |
| `PMT__get_project_overview` | `pmt__get_project_overview` | 统一小写 domain 前缀，避免 OpenAI/MCP 命名不一致 |

### 最小迁移顺序

1. 先接 `contracts/` 和 `registry/`，把 PMT 一个工具改成 `ToolResult` 样板。
2. 再把 `RunContext` + `RunEventEmitter` 接进 `CeoOrchestrator.handle()`。
3. 再接 `api/sse.py`，让前端从事件流渲染。
4. 最后才改子 Agent 的 `run()` 签名和 `action_router`。

---

## 10. 还没做、下一步

- **只读数据库硬约束**：专用只读账号、只授视图、`SET SESSION TRANSACTION READ ONLY`、statement timeout、最大行数。
- **指标口径层**：`config/metrics.yaml`，定义 `actual_cost` / `回款` / `在岗` / `工时` 的唯一口径。
- **Intent + Plan**：把 `PromptExpertOutput` 的核心字段接进编排层：意图、域、实体、时间范围、置信度、歧义。
- **任务 DAG**：`SubTask.depends_on` 已预留，编排层需要支持跨域依赖和 join。
- **审批服务**：`ActionProposal` → `ApprovalRequest` → `ActionExecution`，带幂等键和精确 request_id 确认。
- **评测集**：20-30 条 golden questions，记录期望工具、期望数字、期望权限。
- **多实例事件总线**：把 `RunEventBus` 换成 Redis Pub/Sub 或消息队列。
- **答案校验**：检查最终答案里的数字是否都能在 ToolResult 中找到，避免模型编数。

---

## 11. 运行方式

只验证 contracts / registry / run_events：

```bash
python3 -m pip install "pydantic>=2.7,<3"
cd ceo-agent-platform
PYTHONPATH=. python examples/pilot_pmt_tool.py
```

如果要启动 SSE 端点，再安装 FastAPI：

```bash
python3 -m pip install "fastapi>=0.115" "uvicorn>=0.32"
```

在 `api/main.py` 中：

```python
from fastapi import FastAPI
from api.sse import router, get_bus, get_store
from runs import InMemoryRunStore, RunEventBus

app = FastAPI()
app.include_router(router)

store = InMemoryRunStore()
bus = RunEventBus()

@app.on_event("startup")
async def startup() -> None:
    import asyncio
    bus.bind_loop(asyncio.get_running_loop())

app.dependency_overrides[get_store] = lambda: store
app.dependency_overrides[get_bus] = lambda: bus
```

---

## 12. 设计检查清单

- [ ] 每个工具都有 `ToolSpec` 和 `input_model`，没有第二份 schema。
- [ ] 每个工具都返回 `ToolResult`，包含 `summary` / `as_of` / `evidence`。
- [ ] 每个 SQL 都带 `data_scope` 过滤，软删除走视图。
- [ ] 每次运行都有 `run_id` 和 `run_events`，能回放。
- [ ] SSE 能从 `after_seq` 续传，且有 heartbeat。
- [ ] 写操作只接受 `proposal_id`，带幂等键和审批状态。
- [ ] 没有任何原始行、原始异常直接进入 LLM 上下文。
- [ ] 最终答案的每个数字都能追到 `tool_call_id` + `evidence_id`。

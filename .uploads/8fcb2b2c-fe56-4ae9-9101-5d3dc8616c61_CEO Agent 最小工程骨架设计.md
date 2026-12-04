---
start: 2026-12-04
end: 2026-12-04
status: done
---
# 主 Agent + 空壳子 Agent + MCP 工具层

本文档适用于基于现有 **HR / PMT / CRM（`enterprise_portal`）** 与 **FS（`fs_budget`）** 四个系统底座，搭建独立 Python AI 编排服务（Sidecar 模式）的最小可运行骨架。

## 一、核心设计原则

1. **只读数据走确定性 MCP 工具**：严禁由大模型直接生成 SQL 查业务表；所有查询强制过滤 `deleted = 0`，跨系统人员统一以 `job_number`（工号）关联，金额统一换算口径。
2. **主 Agent + 预留子 Agent 架子**：`CEOOrchestrator` 统一做意图识别、权限裁剪与并发调度；4 个 `sub_agents` 初期仅作透传调用对应域 Tool 的空壳，后续某个业务域逻辑明确后直接在对应文件中扩展推理逻辑，无需改动主路由或 MCP 层。
3. **风险预警与 Agent 解耦**：由系统定时任务扫描规则并写入预警结果表，Agent 仅通过只读 Tool 按需读取并做归因解释。


### 备注：各模块职责与“空壳升级”机制

<!-- gridlock-cols: 21.9ch 12ch 36.2ch 35.5ch -->

|**目录/模块**|**对应架构层**|**最小实现策略（MVP 阶段）**|**后续平滑演进方式**|
|---|---|---|---|
|`mcp_server/tools/`|**Tool 与 MCP 层**|把前文设计的 8 个只读工具按域拆分落地，内部写死 `deleted = 0` 与单位换算|后续新增业务查询只需加函数并注册，**不改 Agent 逻辑**|
|`agents/auth_guard.py`|**权限判定**|解析前端传入的用户 Token，按 `permissions.yaml` 动态裁剪本次可见 Tool|逐步对接 `hr_role` / `pmt_project_manager` 动态权限表|
|`agents/orchestrator.py`|**CEO 主智能体**|负责意图识别与拆解；简单问数**直调 MCP Tool**，复杂域任务**路由给子 Agent**|随时调整路由阈值，支持多子 Agent 并行执行|
|`agents/sub_agents/`|**4 个子 Agent 架子**|统一实现 `run(task, user_ctx)` 接口；MVP 阶段仅做“透传调用对应域 MCP Tool”|某域逻辑变复杂后，直接在该文件内扩充多步推理或专属 Prompt|

---

## 二、最小工程目录结构

```text
ceo-agent-platform/
├── config/
│   ├── settings.py              # 双库只读连接、LLM 配置
│   ├── permissions.yaml         # 角色 -> 允许的 Tool 白名单 & 数据范围
│   └── rules/
│       └── risk_rules.yaml      # 风险预警阈值配置
│
├── mcp_server/                  # 【Tool 与 MCP 层】独立 MCP 服务，所有系统共用
│   ├── server.py                # MCP Server 入口，统一注册并暴露所有工具
│   ├── db.py                    # 双库只读连接池 + 统一序列化
│   └── tools/
│       ├── hr_tools.py          # HR 只读工具
│       ├── pmt_tools.py         # PMT 只读工具（含跨 HR 人员状态关联）
│       ├── crm_tools.py         # CRM 只读工具
│       ├── fs_tools.py          # FS 只读工具（直连 fs_budget）
│       └── alert_tools.py       # 风险预警结果读取工具
│
├── agents/                      # 【智能体编排层】主 Agent + 4 个空壳子 Agent
│   ├── auth_guard.py            # 权限判定（根据角色裁剪 Tool）
│   ├── orchestrator.py          # CEO 主智能体（意图识别、并发派发、整合结论）
│   └── sub_agents/              # 子 Agent 预留架子
│       ├── base.py              # BaseSubAgent 统一基类与 UserContext
│       ├── hr_agent.py          # HR 子 Agent
│       ├── fs_agent.py          # FS 子 Agent
│       ├── crm_agent.py         # CRM 子 Agent
│       └── pmt_agent.py         # PMT 子 Agent
│
├── jobs/                        # 【后台定时任务层】
│   └── risk_scanner.py          # 独立定时巡检脚本，结果落库
│
├── api/                         # 【用户层接口】供前端统一嵌入
│   ├── main.py                  # FastAPI 启动入口
│   ├── chat_router.py           # /chat 对话流式接口
│   └── action_router.py         # /action 确认后回调原 Java 接口执行审批/催办
│
└── pyproject.toml
```

---

## 三、核心骨架代码

### 1. `pyproject.toml`（依赖清单）

```toml
[project]
name = "ceo-agent-platform"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "mcp>=1.2.0",
    "openai>=1.50.0",
    "pymysql>=1.1.0",
    "fastapi>=0.115.0",
    "uvicorn>=0.32.0",
]
```

### 2. `mcp_server/db.py`（双库只读连接与安全序列化）

```python
import os
from contextlib import contextmanager
from decimal import Decimal
from datetime import date, datetime
import pymysql
from pymysql.cursors import DictCursor


def _json_safe(row: dict) -> dict:
    out = {}
    for k, v in row.items():
        if isinstance(v, Decimal):
            out[k] = float(v)
        elif isinstance(v, (date, datetime)):
            out[k] = v.isoformat()
        else:
            out[k] = v
    return out


@contextmanager
def get_conn(db_name: str = "enterprise_portal"):
    conn = pymysql.connect(
        host=os.getenv("DB_HOST", "172.16.0.116"),
        port=int(os.getenv("DB_PORT", "3306")),
        user=os.getenv("DB_USER", "enterprise_portal"),
        password=os.getenv("DB_PASSWORD", ""),
        database=db_name,
        charset="utf8mb4",
        cursorclass=DictCursor,
        autocommit=True,
    )
    try:
        yield conn
    finally:
        conn.close()


def query_all(
    sql: str,
    params: dict | None = None,
    db_name: str = "enterprise_portal",
) -> list[dict]:
    with get_conn(db_name) as conn:
        with conn.cursor() as cur:
            cur.execute(sql, params or {})
            return [_json_safe(r) for r in cur.fetchall()]
```

### 3. `mcp_server/tools/pmt_tools.py`（HR + PMT 跨表只读工具示例）

```python
from mcp_server.db import query_all


def get_project_overview(
    project_code: str | None = None,
    status: str | None = None,
) -> list[dict]:
    """查询 PMT 项目概况、成本偏差与延期状态。"""
    sql = """
    SELECT
      p.project_code, p.project_name, p.project_type, p.customer_name,
      p.pm_name, p.org_name, p.status, p.progress,
      p.planned_start_date, p.planned_end_date,
      p.contract_amount, p.budget_amount, p.actual_cost,
      p.cost_variance, p.cost_variance_rate,
      CASE WHEN p.status = 'IN_PROGRESS' AND p.planned_end_date < CURDATE() THEN 1 ELSE 0 END AS is_delayed,
      CASE WHEN p.cost_variance_rate > 0.15 THEN 1 ELSE 0 END AS is_cost_overrun
    FROM pmt_project p
    WHERE p.deleted = 0
      AND (%(project_code)s IS NULL OR p.project_code = %(project_code)s)
      AND (%(status)s IS NULL OR p.status = %(status)s)
    ORDER BY p.update_time DESC
    LIMIT 50
    """
    return query_all(sql, {"project_code": project_code, "status": status})


def get_project_staffing_and_timesheet(project_code: str) -> list[dict]:
    """跨 PMT 与 HR 查询项目成员在岗状态、工时投入与未消除冲突（按 job_number 对齐）。"""
    sql = """
    SELECT
      m.job_number, m.member_name, m.role_in_project, m.work_nature,
      COALESCE(e.work_status, 'UNSYNCED') AS hr_work_status,
      e.is_consultant, e.hourly_rate, m.estimated_work_days,
      COALESCE(SUM(CASE WHEN t.status IN ('APPROVED','LOCKED') THEN t.total_days ELSE 0 END), 0) AS approved_days,
      COALESCE(SUM(CASE WHEN t.status IN ('DRAFT','PENDING') THEN t.total_days ELSE 0 END), 0) AS pending_days,
      (SELECT COUNT(*) FROM pmt_timesheet_anomaly a
       WHERE a.deleted = 0 AND a.status = 'OPEN'
         AND a.project_id = m.project_id AND a.employee_id = m.employee_id) AS open_anomaly_count
    FROM pmt_project_member m
    LEFT JOIN hr_employee e
      ON e.job_number = m.job_number AND e.deleted = 0
    LEFT JOIN pmt_timesheet t
      ON t.project_id = m.project_id AND t.job_number = m.job_number AND t.deleted = 0
    WHERE m.deleted = 0 AND m.project_code = %(project_code)s
    GROUP BY m.id, m.job_number, m.member_name, m.role_in_project, m.work_nature,
             e.work_status, e.is_consultant, e.hourly_rate, m.estimated_work_days
    """
    return query_all(sql, {"project_code": project_code})
```

### 4. `mcp_server/server.py`（MCP Server 入口）

```python
from mcp.server.fastmcp import FastMCP
from mcp_server.tools.pmt_tools import (
    get_project_overview,
    get_project_staffing_and_timesheet,
)

mcp = FastMCP("lianyu-enterprise-readonly")

mcp.tool()(get_project_overview)
mcp.tool()(get_project_staffing_and_timesheet)

if __name__ == "__main__":
    # 本地调试可用 stdio；独立部署可改为 transport="streamable-http"
    mcp.run(transport="stdio")
```

### 5. `agents/sub_agents/base.py`（子 Agent 统一基类）

```python
from dataclasses import dataclass, field
from typing import Any, Callable


@dataclass
class UserContext:
    user_id: int
    job_number: str
    role_code: str          # 如: CEO / HR / PM / SALES / FINANCE
    org_code: str | None = None
    allowed_tools: set[str] = field(default_factory=set)


class BaseSubAgent:
    domain: str = "BASE"
    tools: dict[str, Callable[..., Any]] = {}

    def run(
        self,
        task: str,
        params: dict[str, Any],
        user_ctx: UserContext,
    ) -> dict[str, Any]:
        """
        统一子 Agent 入口：
        - 现阶段：做权限校验后直接透传调用域内确定性 Tool
        - 演进期：可在此方法内替换为多步 ReAct 循环或域专属 Prompt 推理
        """
        tool_name = params.get("tool_name")
        tool_args = params.get("tool_args", {})

        if tool_name not in self.tools:
            return {"domain": self.domain, "error": f"未知工具: {tool_name}"}
        if user_ctx.role_code != "CEO" and tool_name not in user_ctx.allowed_tools:
            return {"domain": self.domain, "error": f"无权限调用: {tool_name}"}

        data = self.tools[tool_name](**tool_args)
        return {"domain": self.domain, "tool": tool_name, "data": data}
```

### 6. `agents/sub_agents/pmt_agent.py`（PMT 子 Agent 空壳示例）

```python
from agents.sub_agents.base import BaseSubAgent
from mcp_server.tools.pmt_tools import (
    get_project_overview,
    get_project_staffing_and_timesheet,
)


class PmtSubAgent(BaseSubAgent):
    domain = "PMT"
    tools = {
        "get_project_overview": get_project_overview,
        "get_project_staffing_and_timesheet": get_project_staffing_and_timesheet,
    }
```

### 7. `agents/orchestrator.py`（CEO 主智能体路由与调度）

```python
import json
import os
from concurrent.futures import ThreadPoolExecutor
from openai import OpenAI
from agents.sub_agents.base import BaseSubAgent, UserContext
from agents.sub_agents.pmt_agent import PmtSubAgent

# 注册四个域的子 Agent（其余域同理继承 BaseSubAgent 挂接各自 tool）
SUB_AGENTS: dict[str, BaseSubAgent] = {
    "PMT": PmtSubAgent(),
    # "HR": HrSubAgent(),
    # "CRM": CrmSubAgent(),
    # "FS": FsSubAgent(),
}

TOOL_SCHEMAS = [
    {
        "type": "function",
        "function": {
            "name": "PMT__get_project_overview",
            "description": "查询PMT项目概况、进度、预算与实际成本偏差率",
            "parameters": {
                "type": "object",
                "properties": {
                    "project_code": {"type": "string", "description": "项目编码，可选"},
                    "status": {"type": "string", "description": "IN_PROGRESS/COMPLETED等，可选"},
                },
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "PMT__get_project_staffing_and_timesheet",
            "description": "查询指定项目的成员在岗状态(关联HR)、已批工时与工时冲突异常",
            "parameters": {
                "type": "object",
                "properties": {"project_code": {"type": "string"}},
                "required": ["project_code"],
            },
        },
    },
]


def _filter_tools(user_ctx: UserContext) -> list[dict]:
    if user_ctx.role_code == "CEO":
        return TOOL_SCHEMAS
    return [
        t for t in TOOL_SCHEMAS
        if t["function"]["name"].split("__", 1)[1] in user_ctx.allowed_tools
    ]


class CeoOrchestrator:
    def __init__(self):
        self.client = OpenAI(
            api_key=os.getenv("LLM_API_KEY"),
            base_url=os.getenv("LLM_BASE_URL", "https://api.deepseek.com/v1"),
        )
        self.model = os.getenv("LLM_MODEL", "deepseek-chat")

    def handle(self, user_query: str, user_ctx: UserContext) -> str:
        allowed_schemas = _filter_tools(user_ctx)
        messages = [
            {
                "role": "system",
                "content": (
                    f"你是企业经营智能助手。当前用户角色：{user_ctx.role_code}，工号：{user_ctx.job_number}。"
                    "严禁编造数字，所有经营数据必须来自工具返回结果；若无权限或无数据，请直接说明。"
                ),
            },
            {"role": "user", "content": user_query},
        ]

        # 1. 意图识别与任务拆解
        resp = self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            tools=allowed_schemas if allowed_schemas else None,
        )
        msg = resp.choices[0].message

        if not msg.tool_calls:
            return msg.content or ""

        # 2. 并发派发到对应域子 Agent
        messages.append(msg)

        def _exec_call(tc):
            domain, tool_name = tc.function.name.split("__", 1)
            args = json.loads(tc.function.arguments or "{}")
            agent = SUB_AGENTS.get(domain)
            if not agent:
                result = {"error": f"域 {domain} 尚未接入"}
            else:
                result = agent.run(user_query, {"tool_name": tool_name, "tool_args": args}, user_ctx)
            return tc.id, json.dumps(result, ensure_ascii=False)

        with ThreadPoolExecutor(max_workers=4) as pool:
            for tc_id, content in pool.map(_exec_call, msg.tool_calls):
                messages.append({"role": "tool", "tool_call_id": tc_id, "content": content})

        # 3. 整合多域结果输出结论
        final_resp = self.client.chat.completions.create(model=self.model, messages=messages)
        return final_resp.choices[0].message.content or ""
```

---

## 四、演进说明

- **新增业务工具**：在 `mcp_server/tools/` 下新增函数并注册到 `mcp_server/server.py`，同时补充 `TOOL_SCHEMAS` 即可。
- **升级空壳子 Agent**：当某一业务域需要多步分析（例如 HR 薪酬绩效归因）时，只需重写对应子类（如 `HrSubAgent.run`）的内部逻辑，`CeoOrchestrator` 路由协议保持不变。

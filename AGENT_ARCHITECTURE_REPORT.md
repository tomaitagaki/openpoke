# OpenPoke Agent Architecture Report

## Executive Summary

OpenPoke is a **dual-agent orchestration system** that uses a two-tier architecture to manage email automation and task execution. The system consists of an **Interaction Agent** (user-facing) and multiple **Execution Agents** (task-performing), coordinated through asynchronous batch processing.

**Key Technologies:**
- **LLM Routing:** OpenRouter (not MCP) with Claude Sonnet 4 as default model
- **Gmail Integration:** Composio API (not MCP)
- **Communication:** REST API with async fire-and-forget pattern
- **State Management:** XML-tagged conversation and execution logs

---

## 1. Initial Call: Model Routing & Response

### Entry Point

When a user sends a message, the request follows this path:

```
HTTP POST /api/chat/send
    ↓
server/routes/chat.py::chat_send()
    ↓
server/services/conversation/chat_handler.py::handle_chat_request()
    ↓
InteractionAgentRuntime.execute() [async task]
    ↓
Returns 202 Accepted immediately
```

**Location:** `server/routes/chat.py:11-13`

```python
@router.post("/send")
async def chat_send(payload: ChatRequest) -> JSONResponse:
    return await handle_chat_request(payload)
```

### Model Selection & Configuration

**Configuration File:** `server/config.py:11-36`

The system uses **OpenRouter** for LLM routing with model configuration in settings:

```python
class Settings(BaseModel):
    # All agents default to Claude Sonnet 4
    interaction_agent_model: str = "anthropic/claude-sonnet-4"
    execution_agent_model: str = "anthropic/claude-sonnet-4"
    execution_agent_search_model: str = "anthropic/claude-sonnet-4"
    summarizer_model: str = "anthropic/claude-sonnet-4"
    email_classifier_model: str = "anthropic/claude-sonnet-4"

    # API Keys
    openrouter_api_key: Optional[str]
    composio_api_key: Optional[str]
```

### OpenRouter Client

**Location:** `server/openrouter_client/client.py:18-82`

The client handles all LLM requests:

```python
async def request_chat_completion(
    *,
    model: str,  # e.g., "anthropic/claude-sonnet-4"
    messages: List[Dict[str, str]],
    system: Optional[str] = None,
    tools: Optional[List[Dict[str, Any]]] = None,
    base_url: str = "https://openrouter.ai/api/v1",
) -> Dict[str, Any]:
    """
    Makes async HTTP POST to OpenRouter's /chat/completions endpoint
    Returns OpenAI-compatible response with tool calls
    """
```

**Key Points:**
- **No MCP involved** - direct HTTP calls to OpenRouter API
- Uses OpenAI-compatible chat completions format
- Supports function calling via `tools` parameter
- All models are configurable via environment variables

---

## 2. Agent Architecture: Dual-Tier System

### Interaction Agent (User-Facing Layer)

**Purpose:** Handle user communication, orchestrate execution agents

**Location:** `server/agents/interaction_agent/`

**Key Files:**
- `runtime.py` - Agent execution loop and LLM orchestration
- `agent.py` - Conversation management and tool coordination
- `system_prompt.md` - Agent instructions and behavior
- `tools.py` - Available tools (send_message_to_agent, send_message_to_user, etc.)

**Initialization:** `server/agents/interaction_agent/runtime.py:26-32`

```python
def __init__(self) -> None:
    settings = get_settings()
    self.api_key = settings.openrouter_api_key
    self.model = settings.interaction_agent_model  # Claude Sonnet 4
    self.conversation_log = get_conversation_log()
    self.working_memory_log = get_working_memory_log()
    self.tool_schemas = get_tool_schemas()
```

**Available Tools:**

| Tool Name | Purpose | Status Communication |
|-----------|---------|---------------------|
| `send_message_to_agent` | Spawn/reuse execution agent | Returns "submitted" immediately |
| `send_message_to_user` | Direct user message | Logged as `<poke_reply>` |
| `send_draft` | Record email draft | Logged as `<poke_reply>` with draft |
| `wait` | Silent no-op | Logged as `<wait>` (hidden from user) |

### Execution Agent (Task Execution Layer)

**Purpose:** Perform Gmail operations, manage triggers, execute tasks

**Location:** `server/agents/execution_agent/`

**Key Files:**
- `runtime.py` - Agent execution loop with tool invocation
- `agent.py` - State management and history tracking
- `system_prompt.md` - Task-focused instructions
- `tools/gmail.py` - 9 Gmail operations via Composio
- `tools/triggers.py` - Scheduling and reminder management

**Initialization:** `server/agents/execution_agent/runtime.py:34-41`

```python
def __init__(self, agent_name: str):
    settings = get_settings()
    self.agent = ExecutionAgent(agent_name)  # Persistent state
    self.model = settings.execution_agent_model  # Claude Sonnet 4
    self.tool_registry = get_tool_registry(agent_name=agent_name)
    self.tool_schemas = get_tool_schemas()
```

**Available Tools (via Composio, not MCP):**

**Gmail Tools:**
- `gmail_fetch_emails` - Search and retrieve emails
- `gmail_send_email` - Send email directly
- `gmail_create_draft` - Create draft for review
- `gmail_send_draft` - Send existing draft
- `gmail_get_profile` - Get user email info
- `gmail_add_label` - Apply label to email
- `gmail_remove_label` - Remove label from email
- `gmail_create_label` - Create new label
- `gmail_get_email` - Fetch single email by ID

**Trigger Tools:**
- `createTrigger` - Schedule one-time or recurring task
- `updateTrigger` - Modify existing trigger
- `listTriggers` - Query scheduled triggers

**Task Tools:**
- `search_email` - Natural language email search

---

## 3. Core Execution Loop: Request Flow

### Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│ User sends message via HTTP POST                                │
└───────────────┬─────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Chat Handler (server/services/conversation/chat_handler.py)     │
│ - Extracts user message                                         │
│ - Creates async task for InteractionAgentRuntime.execute()     │
│ - Returns 202 Accepted immediately (fire-and-forget)           │
└───────────────┬─────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ InteractionAgentRuntime.execute()                               │
│ (server/agents/interaction_agent/runtime.py:67-135)            │
│                                                                  │
│ 1. Build system prompt with conversation history               │
│ 2. Create initial user message                                 │
│ 3. Enter _run_interaction_loop() [MAX 8 iterations]           │
└───────────────┬─────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Interaction Agent Loop (runtime.py:137-219)                     │
│                                                                  │
│ FOR iteration in range(MAX_TOOL_ITERATIONS=8):                 │
│                                                                  │
│   ┌─────────────────────────────────────────────┐              │
│   │ Step 1: Call OpenRouter LLM                 │              │
│   │ - Model: anthropic/claude-sonnet-4          │              │
│   │ - System prompt + conversation history      │              │
│   │ - Tools: send_message_to_agent, etc.       │              │
│   └─────────────────────────────────────────────┘              │
│                   │                                             │
│                   ▼                                             │
│   ┌─────────────────────────────────────────────┐              │
│   │ Step 2: Parse Response                      │              │
│   │ - Extract assistant message                 │              │
│   │ - Parse tool calls from XML tags            │              │
│   └─────────────────────────────────────────────┘              │
│                   │                                             │
│                   ▼                                             │
│   ┌─────────────────────────────────────────────┐              │
│   │ Step 3: Record Assistant Message            │              │
│   │ - Append to messages list                   │              │
│   │ - Log to conversation history               │              │
│   └─────────────────────────────────────────────┘              │
│                   │                                             │
│                   ▼                                             │
│   ┌─────────────────────────────────────────────┐              │
│   │ Step 4: Execute Tools                       │              │
│   │                                              │              │
│   │ For each tool call:                         │              │
│   │   • send_message_to_agent? → Spawn exec    │              │
│   │   • send_message_to_user? → Log reply      │              │
│   │   • send_draft? → Log draft                │              │
│   │   • wait? → Log wait (hidden)              │              │
│   │                                              │              │
│   │ Append tool results to messages             │              │
│   └─────────────────────────────────────────────┘              │
│                   │                                             │
│                   ▼                                             │
│   ┌─────────────────────────────────────────────┐              │
│   │ No more tool calls? → DONE                  │              │
│   └─────────────────────────────────────────────┘              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Execution Agent Spawning

When Interaction Agent calls `send_message_to_agent`:

**Location:** `server/agents/interaction_agent/tools.py:70-133`

```python
def send_message_to_agent(agent_name: str, instructions: str) -> ToolResult:
    # 1. Register agent in roster
    roster = get_agent_roster()
    if agent_name not in roster.list_agent_names():
        roster.add_agent(agent_name)

    # 2. Record request in execution logs
    logs = get_execution_agent_logs()
    logs.record_request(agent_name, instructions)

    # 3. Execute async via batch manager
    async def _execute_async():
        batch_manager = ExecutionBatchManager()
        result = await batch_manager.execute_agent(agent_name, instructions)

    loop = asyncio.get_event_loop()
    loop.create_task(_execute_async())

    return ToolResult(
        success=True,
        payload={"status": "submitted", "agent_name": agent_name}
    )
```

**Key Point:** Returns immediately with "submitted" status - execution happens in background

---

## 4. Execution Agent Loop: Gmail & Tool Execution

### Execution Flow

**Location:** `server/agents/execution_agent/runtime.py:52-158`

```python
async def execute(self, instructions: str) -> ExecutionResult:
    # Build system prompt with agent's execution history
    system_prompt = self.agent.build_system_prompt_with_history()

    messages = [{"role": "user", "content": instructions}]

    for iteration in range(MAX_TOOL_ITERATIONS=8):
        # 1. Call LLM with Gmail/Trigger tools
        response = await request_chat_completion(
            model=self.model,
            system=system_prompt,
            messages=messages,
            tools=self.tool_schemas  # Gmail, Trigger, Task tools
        )

        # 2. Parse tool calls
        parsed_tool_calls = self._extract_tool_calls(response)

        if not parsed_tool_calls:
            # Final response - no more tools needed
            final_response = assistant_entry["content"]
            break

        # 3. Execute tools
        for tool_call in parsed_tool_calls:
            success, result = await self._execute_tool(
                tool_call.name,
                tool_call.arguments
            )

            # Record in persistent agent logs
            self.agent.record_tool_execution(
                tool_call.name,
                tool_call.arguments,
                result
            )

            messages.append(tool_message)

    # Record final response in agent memory
    self.agent.record_response(final_response)

    return ExecutionResult(
        success=True,
        response=final_response,
        agent_name=self.agent.name,
        tool_calls_made=tool_count
    )
```

### Gmail Tool Execution (Composio Integration)

**Location:** `server/services/gmail/client.py:19-56`

```python
def execute_gmail_tool(
    action: str,  # e.g., "GMAIL_CREATE_DRAFT"
    composio_user_id: str,
    arguments: Dict[str, Any]
) -> Dict[str, Any]:
    """
    Executes Gmail operations via Composio API (NOT MCP)

    Flow:
    1. Build Composio API request
    2. POST to Composio endpoint with credentials
    3. Composio handles Gmail OAuth and API calls
    4. Return structured result
    """
    composio = ComposioToolSet(api_key=settings.composio_api_key)

    result = composio.execute_action(
        action=action,
        params=arguments,
        entity_id=composio_user_id
    )

    return result
```

**Important:** This is **NOT MCP** - it's direct API integration with Composio's Gmail service.

---

## 5. Status Communication: "Fetching Emails" and Other Updates

### Batch Manager Coordination

**Location:** `server/agents/execution_agent/batch_manager.py`

The Batch Manager coordinates multiple execution agents and combines their results:

```python
class ExecutionBatchManager:
    async def execute_agent(self, agent_name: str, instructions: str):
        # 1. Register in batch
        batch_id = self._register_pending_execution(
            agent_name,
            instructions,
            request_id
        )

        # 2. Execute with timeout
        runtime = ExecutionAgentRuntime(agent_name)
        result = await asyncio.wait_for(
            runtime.execute(instructions),
            timeout=90.0  # 90 second timeout
        )

        # 3. Complete and check if batch is done
        await self._complete_execution(batch_id, result, agent_name)

        return result

    async def _complete_execution(self, batch_id, result, agent_name):
        """When all agents complete, send combined results"""
        state = self._batches[batch_id]
        state.results.append(result)
        state.pending -= 1

        if state.pending == 0:
            # All agents done - format and dispatch
            payload = self._format_batch_payload(state.results)
            await self._dispatch_to_interaction_agent(payload)

    def _format_batch_payload(self, results: List[ExecutionResult]) -> str:
        """
        Format example:

        [SUCCESS] email-agent: Created draft for quarterly report
        [SUCCESS] search-agent: Found 12 emails matching criteria
        [FAILED] reminder-agent: Invalid date format
        """
        entries = []
        for result in results:
            status = "SUCCESS" if result.success else "FAILED"
            entries.append(f"[{status}] {result.agent_name}: {result.response}")

        return "\n".join(entries)
```

### Status Text Flow

**How "fetching emails" status appears:**

1. **Interaction Agent** calls `send_message_to_agent` with instructions
2. **Tool Result** returns immediately: `{"status": "submitted"}`
3. **Execution Agent** runs in background (may take 30-90 seconds)
4. **During execution:**
   - Agent's internal reasoning may include "Fetching emails..."
   - Tool calls to `gmail_fetch_emails` are recorded in execution logs
   - **No real-time status updates to user** - async execution
5. **After completion:**
   - Batch Manager formats result: `[SUCCESS] email-agent: Found 5 important emails`
   - Result sent to Interaction Agent via `handle_agent_message()`
   - Interaction Agent processes result and responds to user

### Conversation Logging

**Location:** `server/services/conversation/log.py:48-106`

All interactions are logged in XML format:

```python
def record_user_message(self, content: str) -> None:
    """<user_message timestamp="...">content</user_message>"""

def record_reply(self, content: str) -> None:
    """<poke_reply timestamp="...">content</poke_reply>"""

def record_agent_message(self, content: str) -> None:
    """<agent_message timestamp="...">content</agent_message>"""

def record_wait(self, reason: str) -> None:
    """<wait timestamp="...">reason</wait>"""  # Hidden from user
```

**Example Conversation Log:**

```xml
<user_message timestamp="2025-11-18 10:30:00">
Check my important emails from yesterday
</user_message>

<poke_reply timestamp="2025-11-18 10:30:02">
I'll search your emails from yesterday for important messages.
</poke_reply>

<agent_message timestamp="2025-11-18 10:30:45">
[SUCCESS] email-agent: Found 3 important emails from yesterday:
1. Project deadline update from Sarah
2. Budget approval needed from Finance
3. Meeting reschedule request from client
</agent_message>

<poke_reply timestamp="2025-11-18 10:30:47">
I found 3 important emails from yesterday. Would you like me to summarize them or help you respond?
</poke_reply>
```

### Execution Agent Logs

**Location:** `server/services/execution/log_store.py:45-108`

Per-agent logs stored at `/server/data/execution_agents/{agent-slug}.log`:

```python
def record_request(self, agent_name: str, instructions: str) -> None:
    """<request timestamp="...">instructions</request>"""

def record_action(self, agent_name: str, description: str) -> None:
    """<action timestamp="...">description</action>"""

def record_tool_response(self, agent_name: str, tool_name: str, response: str) -> None:
    """<tool_response tool="{tool_name}" timestamp="...">response</tool_response>"""

def record_agent_response(self, agent_name: str, response: str) -> None:
    """<agent_response timestamp="...">response</agent_response>"""
```

**Example Execution Log:**

```xml
<request timestamp="2025-11-18 10:30:02">
Search emails from yesterday for important messages
</request>

<action timestamp="2025-11-18 10:30:05">
Using gmail_fetch_emails to search inbox
</action>

<tool_response tool="gmail_fetch_emails" timestamp="2025-11-18 10:30:40">
Found 15 emails from yesterday, analyzing for importance...
</tool_response>

<agent_response timestamp="2025-11-18 10:30:45">
Found 3 important emails from yesterday:
1. Project deadline update from Sarah
2. Budget approval needed from Finance
3. Meeting reschedule request from client
</agent_response>
```

---

## 6. Background Services: Email Watching & Trigger Scheduling

### Important Email Watcher

**Location:** `server/services/gmail/importance_watcher.py:63-221`

Polls Gmail every 60 seconds for important emails:

```python
class ImportantEmailWatcher:
    DEFAULT_POLL_INTERVAL_SECONDS = 60.0

    async def start(self) -> None:
        """Start background polling loop"""
        while True:
            await self._poll_once()
            await asyncio.sleep(self.DEFAULT_POLL_INTERVAL_SECONDS)

    async def _poll_once(self) -> None:
        # 1. Fetch recent emails
        query = f"label:INBOX newer_than:{self._lookback_minutes}m"
        result = execute_gmail_tool(
            "GMAIL_FETCH_EMAILS",
            composio_user_id,
            {"query": query, "max_results": 50}
        )

        # 2. Filter unseen emails
        unseen = [e for e in emails if not self._seen_store.is_seen(e.id)]

        # 3. Classify importance using LLM
        for email in unseen:
            summary = await classify_email_importance(email)
            if summary:
                await self._dispatch_summary(summary)

        self._seen_store.mark_seen(processed_ids)

    async def _dispatch_summary(self, summary: str) -> None:
        """Send notification to Interaction Agent"""
        runtime = InteractionAgentRuntime()
        message = f"Important email watcher notification:\n{summary}"
        await runtime.handle_agent_message(message)
```

**Email Classification:** `server/services/gmail/classifier.py:35-107`

```python
async def classify_email_importance(email: ProcessedEmail) -> Optional[str]:
    """
    Uses email_classifier_model (Claude Sonnet 4) to determine if email
    requires user attention.

    Returns:
    - None if not important
    - Summary string if important (includes urgency and action items)
    """
    prompt = f"""
    Analyze this email for importance:

    From: {email.sender}
    Subject: {email.subject}
    Body: {email.body}

    Determine if this requires user attention and provide summary.
    """

    response = await request_chat_completion(
        model=settings.email_classifier_model,
        messages=[{"role": "user", "content": prompt}]
    )

    # Parse response for importance indicator
    return summary if is_important else None
```

### Trigger Scheduler

**Location:** `server/services/trigger_scheduler.py:61-192`

Executes scheduled reminders and recurring tasks:

```python
class TriggerScheduler:
    DEFAULT_POLL_INTERVAL_SECONDS = 30.0

    async def start(self) -> None:
        """Start background polling loop"""
        while True:
            await self._poll_once()
            await asyncio.sleep(self.DEFAULT_POLL_INTERVAL_SECONDS)

    async def _poll_once(self) -> None:
        now = datetime.now(UTC)
        due_triggers = self._service.get_due_triggers(before=now)

        for trigger in due_triggers:
            asyncio.create_task(self._execute_trigger(trigger))

    async def _execute_trigger(self, trigger: TriggerRecord) -> None:
        # 1. Format instructions
        instructions = f"""
        Trigger fired: {trigger.name}
        Description: {trigger.description}
        Scheduled for: {trigger.next_fire_time}
        """

        # 2. Execute via batch manager
        manager = ExecutionBatchManager()
        result = await manager.execute_agent(
            trigger.agent_name,
            instructions
        )

        # 3. Schedule next occurrence if recurring
        if result.success and trigger.is_recurring:
            self._service.schedule_next_occurrence(trigger)
```

**Trigger Storage:** `server/services/trigger_service.py`

Uses JSON file at `/server/data/triggers.json`:

```json
{
  "triggers": [
    {
      "id": "abc123",
      "name": "weekly-report-reminder",
      "agent_name": "report-agent",
      "description": "Remind about weekly report",
      "next_fire_time": "2025-11-25T09:00:00Z",
      "recurrence_rule": "FREQ=WEEKLY;BYDAY=MO",
      "is_recurring": true
    }
  ]
}
```

---

## 7. Application Startup & Service Initialization

**Location:** `server/app.py:41-64`

```python
from fastapi import FastAPI
from server.routes import chat
from server.services.trigger_scheduler import get_trigger_scheduler
from server.services.gmail.importance_watcher import get_important_email_watcher

app = FastAPI()

# Register routes
app.include_router(chat.router, prefix="/api/chat")

@app.on_event("startup")
async def startup_services() -> None:
    """Initialize background services"""

    # Start trigger scheduler (30s polling)
    scheduler = get_trigger_scheduler()
    asyncio.create_task(scheduler.start())

    # Start email watcher (60s polling)
    watcher = get_important_email_watcher()
    asyncio.create_task(watcher.start())

    print("✓ Trigger scheduler started")
    print("✓ Important email watcher started")

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

---

## 8. Data Persistence & State Management

### File-Based Storage Locations

```
/home/user/openpoke/server/data/
├── conversation_log.txt           # XML-tagged conversation history
├── working_memory.txt             # Agent's persistent memory
├── triggers.json                  # Scheduled triggers
├── email_seen_store.json          # Tracked email IDs
└── execution_agents/
    ├── roster.json                # Active agent registry
    ├── email-agent.log            # Per-agent execution logs
    ├── report-agent.log
    └── ...
```

### Agent Roster

**Location:** `server/services/execution/roster.py:20-67`

Tracks all active execution agents:

```python
class AgentRoster:
    def add_agent(self, name: str) -> None:
        """Register new execution agent"""

    def list_agent_names(self) -> List[str]:
        """Get all active agent names"""

    def get_agent_metadata(self, name: str) -> Optional[Dict]:
        """Get agent creation time and stats"""
```

**Example roster.json:**

```json
{
  "agents": [
    {
      "name": "email-agent",
      "created_at": "2025-11-18T10:30:00Z",
      "last_active": "2025-11-18T14:22:00Z"
    },
    {
      "name": "report-agent",
      "created_at": "2025-11-15T09:00:00Z",
      "last_active": "2025-11-18T09:00:00Z"
    }
  ]
}
```

---

## 9. Key Architecture Patterns

### 1. Asynchronous Fire-and-Forget

- HTTP endpoints return `202 Accepted` immediately
- Actual work happens in background async tasks
- No blocking on LLM calls or Gmail operations

### 2. Batch Coordination

- Multiple execution agents can run in parallel
- Batch Manager waits for all to complete
- Results combined before sending to Interaction Agent

### 3. Persistent Agent State

- Each execution agent has memory of past actions
- System prompt includes execution history
- Enables context-aware task execution

### 4. XML-Tagged Logging

- All conversation and execution logs use XML tags
- Easy to parse and reconstruct conversation context
- Timestamps on every entry

### 5. Tool Schema Pattern

- OpenAI-compatible function calling schemas
- Tools defined separately for each agent type
- Dynamic tool registry based on agent name

### 6. Singleton Service Pattern

- Single global instances of:
  - Conversation Log
  - Execution Agent Logs
  - Agent Roster
  - Trigger Scheduler
  - Email Watcher
- Ensures consistency across async tasks

---

## 10. Complete End-to-End Example

### User Request: "Check for important emails and create a draft response to urgent ones"

**1. HTTP Request**
```
POST /api/chat/send
{
  "messages": [
    {"role": "user", "content": "Check for important emails and create a draft response to urgent ones"}
  ]
}
```

**2. Chat Handler**
- Returns `202 Accepted`
- Spawns `InteractionAgentRuntime.execute()` async task

**3. Interaction Agent Loop (Iteration 1)**

**LLM Call to OpenRouter:**
```json
{
  "model": "anthropic/claude-sonnet-4",
  "system": "You are Poke, an email assistant...",
  "messages": [
    {"role": "user", "content": "Check for important emails and create a draft response to urgent ones"}
  ],
  "tools": [
    {"name": "send_message_to_agent", "description": "..."},
    {"name": "send_message_to_user", "description": "..."},
    ...
  ]
}
```

**LLM Response:**
```xml
<thinking>
I need to check for important emails and identify urgent ones.
I'll spawn an email-agent to handle this task.
</thinking>

I'll check your important emails right away.

<function_calls>
<invoke name="send_message_to_agent">
<parameter name="agent_name">email-agent</parameter>
<parameter name="instructions">
Search inbox for important emails from the last 24 hours.
For any urgent emails, create draft responses.
Provide summary of findings.
</parameter>
</invoke>
</function_calls>
```

**Tool Execution:**
- Creates/reuses `email-agent`
- Logs request in execution logs
- Spawns async task via Batch Manager
- Returns `{"status": "submitted"}`

**4. Execution Agent (email-agent) Loop**

**Iteration 1 - Search Emails:**

**LLM Call:**
```json
{
  "model": "anthropic/claude-sonnet-4",
  "system": "You are email-agent, an execution agent...\n\n[Previous execution history]",
  "messages": [
    {
      "role": "user",
      "content": "Search inbox for important emails from the last 24 hours..."
    }
  ],
  "tools": [
    {"name": "gmail_fetch_emails", "description": "..."},
    {"name": "gmail_create_draft", "description": "..."},
    ...
  ]
}
```

**LLM Response:**
```xml
<thinking>
I need to search the inbox for recent emails first.
</thinking>

<function_calls>
<invoke name="gmail_fetch_emails">
<parameter name="query">label:INBOX newer_than:1d</parameter>
<parameter name="max_results">50</parameter>
</invoke>
</function_calls>
```

**Tool Execution:**
- Calls Composio API with Gmail credentials
- Returns 12 emails from last 24 hours
- Logs to `execution_agents/email-agent.log`:
  ```xml
  <tool_response tool="gmail_fetch_emails" timestamp="2025-11-18T10:30:15Z">
  Found 12 emails from last 24 hours
  </tool_response>
  ```

**Iteration 2 - Analyze and Create Drafts:**

**LLM Response:**
```xml
<thinking>
Found 3 urgent emails that need responses:
1. Budget approval deadline - today at 5 PM
2. Client meeting reschedule - needs confirmation
3. Project deliverable question - blocking their work

I'll create drafts for each.
</thinking>

<function_calls>
<invoke name="gmail_create_draft">
<parameter name="to">finance@company.com</parameter>
<parameter name="subject">Re: Budget Approval Needed</parameter>
<parameter name="body">Hi team, I've reviewed the budget request and approve...</parameter>
</invoke>
<invoke name="gmail_create_draft">
<parameter name="to">client@example.com</parameter>
<parameter name="subject">Re: Meeting Reschedule</parameter>
<parameter name="body">Thanks for reaching out. The new time works for me...</parameter>
</invoke>
<invoke name="gmail_create_draft">
<parameter name="to">teammate@company.com</parameter>
<parameter name="subject">Re: Project Deliverable Question</parameter>
<parameter name="body">Good question - the deliverable format should be...</parameter>
</invoke>
</function_calls>
```

**Tool Execution:**
- Creates 3 drafts via Composio
- Logs each draft creation

**Iteration 3 - Final Response:**

**LLM Response (no tool calls):**
```
I found 3 urgent emails from the last 24 hours and created draft responses for each:

1. **Budget Approval** (from Finance) - Deadline today at 5 PM
   - Created draft approving the request

2. **Meeting Reschedule** (from Client) - Needs confirmation
   - Created draft confirming new time

3. **Project Deliverable Question** (from Teammate) - Blocking their work
   - Created draft with clarification

All drafts are ready for your review in Gmail.
```

**5. Batch Manager Completion**

- Execution agent completes
- Batch Manager formats result:
  ```
  [SUCCESS] email-agent: I found 3 urgent emails from the last 24 hours and created draft responses for each:

  1. **Budget Approval** (from Finance) - Deadline today at 5 PM
     - Created draft approving the request
  ...
  ```
- Dispatches to `InteractionAgentRuntime.handle_agent_message()`

**6. Interaction Agent Loop (Iteration 2)**

**New message added to conversation:**
```json
{
  "role": "user",
  "content": "[SUCCESS] email-agent: I found 3 urgent emails..."
}
```

**LLM Call to process agent result:**

**LLM Response:**
```xml
Great! I've checked your important emails and found 3 urgent messages that need responses.

I created draft replies for:
1. Budget approval request (deadline today)
2. Client meeting reschedule
3. Project deliverable question

All drafts are ready in your Gmail for review. Would you like me to send any of them, or would you prefer to review and edit first?

<function_calls>
<invoke name="wait">
<parameter name="reason">Awaiting user decision on drafts</parameter>
</invoke>
</function_calls>
```

**7. Final Response**

- Logged as `<poke_reply>` in conversation log
- No more tool calls - loop ends
- User sees final message

---

## 11. Important Clarifications

### This System Does NOT Use MCP

**Common Misconception:** The system uses Model Context Protocol (MCP)

**Reality:**
- **LLM Routing:** OpenRouter API (direct HTTP calls)
- **Gmail Integration:** Composio API (not MCP)
- **Tool Invocation:** OpenAI-compatible function calling
- **No MCP Servers:** No MCP protocol implementation

### Composio vs MCP

**Composio:**
- SaaS platform for API integrations
- Handles OAuth, rate limiting, API transformations
- Provides unified interface for Gmail, Calendar, etc.
- Used via HTTP API with API key

**MCP (not used):**
- Protocol for connecting LLMs to data sources
- Local or remote servers implementing MCP spec
- Requires MCP-compatible client
- Not present in this codebase

### Status Communication Limitations

**User asks: "Why don't I see 'fetching emails' status in real time?"**

**Answer:**
The current architecture uses async fire-and-forget:
1. Interaction Agent spawns execution agent
2. Returns "submitted" status immediately
3. Execution happens in background (30-90 seconds)
4. Results returned when batch completes

**No real-time streaming** of execution agent status back to Interaction Agent or user.

**Potential Enhancement:**
- WebSocket connection for streaming updates
- Execution agent publishes status events
- Interaction Agent subscribes and relays to user

---

## 12. System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          User Interface                              │
│                     (HTTP Client / Frontend)                         │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             │ POST /api/chat/send
                             │ (202 Accepted)
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FastAPI Application                             │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │ Startup Services:                                           │    │
│  │ • Trigger Scheduler (30s polling)                          │    │
│  │ • Important Email Watcher (60s polling)                    │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │ Routes:                                                     │    │
│  │ • /api/chat/send → Chat Handler                           │    │
│  │ • /health → Health Check                                   │    │
│  └────────────────────────────────────────────────────────────┘    │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   Interaction Agent Runtime                          │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │ Model: anthropic/claude-sonnet-4 (via OpenRouter)         │    │
│  │ System Prompt: User-facing assistant instructions          │    │
│  │ Tools:                                                      │    │
│  │  • send_message_to_agent                                   │    │
│  │  • send_message_to_user                                    │    │
│  │  • send_draft                                               │    │
│  │  • wait                                                     │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  Execution Loop (max 8 iterations):                                 │
│  1. Call LLM with conversation history                              │
│  2. Parse assistant response and tool calls                         │
│  3. Execute tools                                                    │
│  4. Append results to conversation                                  │
│  5. Repeat until no more tool calls                                 │
└────────────────┬───────────────────────────────┬────────────────────┘
                 │                               │
                 │ send_message_to_agent         │ Batch results
                 ▼                               │
┌─────────────────────────────────────────────┐ │
│    Execution Batch Manager                  │ │
│  ┌────────────────────────────────────────┐ │ │
│  │ Coordinates parallel agent execution   │ │ │
│  │ Waits for batch completion             │ │ │
│  │ Formats combined results               │ │ │
│  │ Dispatches to Interaction Agent        │ │ │
│  └────────────────────────────────────────┘ │ │
└────────────┬────────────────────────────────┘ │
             │                                   │
             │ execute_agent()                   │
             ▼                                   │
┌─────────────────────────────────────────────┐ │
│     Execution Agent Runtime (per agent)     │ │
│  ┌────────────────────────────────────────┐ │ │
│  │ Model: anthropic/claude-sonnet-4      │ │ │
│  │ System Prompt: Task execution + history│ │ │
│  │ Tools:                                 │ │ │
│  │  Gmail Tools (9):                      │ │ │
│  │   - gmail_fetch_emails                 │ │ │
│  │   - gmail_create_draft                 │ │ │
│  │   - gmail_send_email                   │ │ │
│  │   - ...                                │ │ │
│  │  Trigger Tools (3):                    │ │ │
│  │   - createTrigger                      │ │ │
│  │   - updateTrigger                      │ │ │
│  │   - listTriggers                       │ │ │
│  │  Task Tools:                           │ │ │
│  │   - search_email                       │ │ │
│  └────────────────────────────────────────┘ │ │
│                                              │ │
│  Execution Loop (max 8 iterations):         │ │
│  1. Call LLM with agent history             │ │
│  2. Parse tool calls                        │ │
│  3. Execute Gmail/Trigger tools             │ │
│  4. Record in agent logs                    │ │
│  5. Repeat until task complete              │ │
│                                              │ │
│  Returns: ExecutionResult                   │─┘
└────────────┬────────────────────────────────┘
             │
             │ Gmail tool calls
             ▼
┌─────────────────────────────────────────────┐
│         Composio Gmail Client               │
│  ┌────────────────────────────────────────┐ │
│  │ execute_gmail_tool()                   │ │
│  │  • Authenticates with Composio API    │ │
│  │  • Executes Gmail operations           │ │
│  │  • Returns structured results          │ │
│  └────────────────────────────────────────┘ │
└────────────┬────────────────────────────────┘
             │
             │ HTTP API calls
             ▼
┌─────────────────────────────────────────────┐
│        Composio API (External SaaS)         │
│  • Handles Gmail OAuth                      │
│  • Executes Gmail API operations            │
│  • Rate limiting and error handling         │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│           Background Services                │
│  ┌────────────────────────────────────────┐ │
│  │ Trigger Scheduler (30s polling)        │ │
│  │  • Checks for due triggers             │ │
│  │  • Spawns execution agents             │ │
│  │  • Handles recurring triggers          │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Important Email Watcher (60s polling)  │ │
│  │  • Fetches recent emails               │ │
│  │  • Classifies importance (LLM)         │ │
│  │  • Notifies interaction agent          │ │
│  └────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│          Data Persistence Layer              │
│  • conversation_log.txt (XML)               │
│  • working_memory.txt                        │
│  • execution_agents/*.log (XML)             │
│  • execution_agents/roster.json             │
│  • triggers.json                             │
│  • email_seen_store.json                    │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│              OpenRouter API                  │
│  • Model routing for all LLM calls          │
│  • anthropic/claude-sonnet-4                │
│  • Function calling support                 │
└─────────────────────────────────────────────┘
```

---

## Summary

**OpenPoke Architecture Key Points:**

1. **Dual-Agent System:** Interaction Agent (user-facing) + Execution Agents (task-performing)
2. **LLM Routing:** OpenRouter API with Claude Sonnet 4 as default model
3. **Gmail Integration:** Composio API (NOT MCP)
4. **Async Pattern:** Fire-and-forget with batch coordination
5. **Persistent State:** XML-tagged logs for conversation and execution history
6. **Background Services:** Email watcher (60s) and trigger scheduler (30s)
7. **Tool System:** OpenAI-compatible function calling for both agent types
8. **Status Communication:** Batch results formatted and sent to Interaction Agent
9. **Data Storage:** File-based JSON and XML logs in `/server/data/`
10. **Scalability:** Parallel execution agent coordination via Batch Manager

**No MCP involvement** - system uses direct API integrations with OpenRouter and Composio.

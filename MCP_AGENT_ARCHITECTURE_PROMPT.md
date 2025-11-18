# Prompt: Building a Dual-Agent System with MCP Server Integration

## Objective

Design and build a dual-agent orchestration system for email automation and task execution that uses the Model Context Protocol (MCP) for tool integration. The system should enable asynchronous, parallel task execution with persistent agent state and background monitoring capabilities.

---

## Core Architecture Requirements

### 1. Dual-Agent Pattern

Implement a two-tier agent architecture:

**Interaction Agent (User-Facing Layer)**
- Handle all user communication and conversation management
- Orchestrate task delegation to execution agents
- Maintain conversation history with timestamps
- Support parallel execution agent coordination
- Provide natural language responses to users
- Tools available: spawn execution agents, send user messages, create drafts, wait

**Execution Agents (Task Execution Layer)**
- Perform actual task execution using MCP tools
- Maintain persistent state and execution history
- Support multiple concurrent agent instances (each with unique name/identity)
- No direct user communication
- Tools available: all MCP server tools (Gmail, Calendar, Database, etc.)

### 2. Agent Lifecycle Management

**Agent Registry/Roster**
- Track all active execution agents by name
- Record creation time and last active timestamp
- Support agent reuse across multiple requests
- Allow dynamic agent creation when needed

**Agent Memory**
- Each execution agent maintains its own execution history
- System prompts include relevant past actions for context
- Conversation-level memory separate from agent-level memory
- Working memory for user preferences and long-term context

---

## MCP Server Integration

### 3. MCP Architecture

Replace direct API integrations with MCP protocol:

**MCP Server Setup**
- Support multiple MCP servers running simultaneously
- Each server provides specialized capabilities (Gmail, Calendar, Files, etc.)
- MCP servers run as separate processes with stdio, SSE, or WebSocket transport
- Client manages server lifecycle (start, restart, shutdown)

**Required MCP Servers**

1. **Gmail MCP Server**
   - Tools: fetch emails, send email, create draft, manage labels, search
   - Authentication: OAuth with refresh token management
   - Resources: email threads, drafts, labels
   - Prompts: email templates, search syntax helpers

2. **Calendar MCP Server** (optional but recommended)
   - Tools: create events, update events, list events, find free time
   - Resources: calendar entries, recurring events

3. **Trigger/Scheduler MCP Server**
   - Tools: create trigger, update trigger, list triggers, delete trigger
   - Support for cron-like scheduling and one-time triggers
   - Resources: scheduled tasks, recurring reminders

4. **Custom Task MCP Server**
   - Domain-specific tools for your use case
   - Tools: search email with AI, classify importance, summarize threads

**MCP Client Implementation**
- Discover available tools from all connected MCP servers
- Aggregate tool schemas for LLM function calling
- Route tool calls to appropriate MCP server
- Handle server errors and retries
- Support hot-reloading of server connections

### 4. Tool Registry Pattern

**Dynamic Tool Discovery**
- Query each MCP server for available tools on startup
- Convert MCP tool schemas to LLM-compatible function calling format
- Support different tool sets for interaction vs execution agents
- Filter tools based on agent permissions

**Tool Execution Flow**
1. LLM generates function call with tool name and arguments
2. Client identifies which MCP server owns the tool
3. Client sends MCP tool invocation request
4. MCP server executes tool and returns result
5. Client parses result and formats for LLM
6. LLM receives result and continues reasoning

---

## Model Routing & Selection

### 5. LLM Configuration

**Multi-Model Support**
- Configure different models for different agent types
- Support for multiple providers (Anthropic, OpenAI, etc.)
- Allow per-agent model override

**Recommended Defaults**
- Interaction Agent: Claude Sonnet (balance of speed and capability)
- Execution Agent: Claude Sonnet (function calling reliability)
- Email Classifier: Claude Haiku (fast, cost-effective)
- Summarizer: Claude Haiku (quick summaries)

**Model Router**
- Abstract LLM calls behind common interface
- Support OpenRouter, direct API calls, or other routing services
- Handle authentication, rate limiting, retries
- Stream responses where beneficial

### 6. Function Calling Integration

**LLM Tool Schema Format**
- Use OpenAI-compatible function calling format
- Generate from MCP tool definitions automatically
- Include detailed descriptions for better LLM understanding
- Support required vs optional parameters

**Tool Call Parsing**
- Extract function calls from LLM responses (XML tags or JSON)
- Validate arguments against schemas
- Handle parsing errors gracefully
- Support parallel tool calls when independent

---

## Request Flow & Execution Loops

### 7. HTTP API Design

**Async Fire-and-Forget Pattern**
- Accept user messages via HTTP POST
- Return 202 Accepted immediately (don't block on execution)
- Execute agent work in background async tasks
- Store results for retrieval or push via webhooks/WebSockets

**Optional: Real-Time Updates**
- WebSocket connection for streaming status updates
- Server-sent events for progress notifications
- Polling endpoint for checking task status

### 8. Interaction Agent Loop

**Maximum Iteration Limit**: 8-10 iterations to prevent infinite loops

**Loop Structure:**
```
For each iteration:
  1. Call LLM with system prompt + conversation history + available tools
  2. Parse assistant response (text + tool calls)
  3. Append assistant message to conversation
  4. If no tool calls → DONE (final response)
  5. Execute each tool call:
     - send_message_to_agent → spawn execution agent
     - send_message_to_user → record user-facing message
     - send_draft → record draft for review
     - wait → silent no-op
  6. Append tool results to conversation
  7. Continue to next iteration
```

**Conversation Logging**
- Tag all entries with XML or JSON structure
- Include timestamps on every message
- Separate user messages, agent replies, system messages
- Support conversation export/import

### 9. Execution Agent Loop

**Maximum Iteration Limit**: 8-10 iterations

**Loop Structure:**
```
For each iteration:
  1. Build system prompt with agent's execution history
  2. Call LLM with instructions + MCP tool schemas
  3. Parse assistant response (reasoning + tool calls)
  4. If no tool calls → DONE (return final response)
  5. Execute each MCP tool call:
     - Route to appropriate MCP server
     - Handle authentication and errors
     - Record tool invocation and result in agent logs
  6. Append tool results to messages
  7. Continue to next iteration
```

**Execution Logging**
- Per-agent log files with XML/JSON structure
- Record: request, actions taken, tool responses, final response
- Enable agent to learn from past executions
- Support log truncation for very active agents

### 10. Batch Coordination

**Parallel Execution Management**
- Support spawning multiple execution agents simultaneously
- Group agents into "batches" with unique IDs
- Track pending vs completed agents in batch
- Wait for all agents in batch to complete before proceeding

**Result Aggregation**
- Combine results from all agents in batch
- Format as structured message: `[SUCCESS/FAILED] agent-name: response`
- Send combined results back to interaction agent as single message
- Handle partial failures gracefully

**Timeout Handling**
- Set per-agent timeout (e.g., 90 seconds)
- Mark timed-out agents as failed
- Include timeout in aggregated results
- Allow retry on timeout

---

## Status Communication

### 11. Status Update Mechanisms

**Current State (Batch Completion)**
- Execution agents run silently in background
- Only communicate results when complete
- No real-time progress updates to user

**Enhanced Option (Streaming)**
- Execution agent publishes status events during execution
- Events: "Starting task", "Fetching emails", "Analyzing results", etc.
- Interaction agent subscribes to events
- User receives real-time updates via WebSocket/SSE

**Status Event Types**
- `agent_started`: Agent began execution
- `agent_thinking`: Agent reasoning about task
- `tool_executing`: Agent calling MCP tool (include tool name)
- `tool_completed`: Tool call finished
- `agent_completed`: Agent finished successfully
- `agent_failed`: Agent encountered error

### 12. Logging & Observability

**Conversation Log**
- Single file/database tracking full user conversation
- Include all user messages, agent replies, execution results
- Support filtering (show only user-visible vs all events)
- Enable conversation replay and debugging

**Execution Agent Logs**
- Separate log per agent (e.g., `email-agent.log`)
- Include all tool calls, responses, reasoning
- Append-only for audit trail
- Rotation/archival for old logs

**System Logs**
- Background service activity (email watcher, scheduler)
- MCP server connection status and errors
- Performance metrics (LLM latency, tool execution time)
- Error tracking and alerting

---

## Background Services

### 13. Email Importance Watcher

**Polling Service**
- Run background loop every 30-60 seconds
- Query Gmail MCP server for recent emails (last N minutes)
- Track seen vs unseen emails to avoid duplicates
- Use LLM to classify email importance

**Importance Classification**
- Send email to classification LLM (Haiku for speed)
- Determine if email requires user attention
- Extract: urgency level, action items, suggested response
- Only notify on truly important emails

**Notification Flow**
- Format importance summary as message
- Send to interaction agent as system message
- Interaction agent processes and may notify user
- Track notification to avoid repeat alerts

### 14. Trigger Scheduler

**Polling Service**
- Run background loop every 30 seconds
- Query trigger storage for due triggers (next_fire_time <= now)
- Execute due triggers by spawning execution agents
- Handle recurring triggers (reschedule next occurrence)

**Trigger Storage**
- Store triggers with: name, agent_name, description, next_fire_time, recurrence_rule
- Support cron-like recurrence (FREQ=DAILY, WEEKLY, etc.)
- Enable trigger CRUD operations via MCP server or internal API
- Track trigger execution history

**Trigger Execution**
- Create execution agent with trigger context
- Pass trigger description and scheduled time as instructions
- Record execution result
- Update trigger state (completed, rescheduled, failed)

---

## Data Persistence

### 15. Storage Architecture

**File-Based Storage** (simple, portable)
- Conversation log: single append-only file with XML/JSON
- Working memory: key-value pairs or structured document
- Execution agent logs: one file per agent
- Trigger database: JSON file with all triggers
- Email seen store: set of email IDs to track processed emails
- Agent roster: list of active agents with metadata

**Database Option** (scalable)
- Relational tables for conversations, agents, triggers, logs
- Enable complex queries and analytics
- Better concurrency support
- Requires additional setup

### 16. State Management

**Singleton Pattern**
- Single global instances for conversation log, agent roster, trigger service
- Ensure consistency across async tasks
- Thread-safe or async-safe access patterns

**Agent State Persistence**
- Each execution agent loads its history on initialization
- Execution history included in system prompt for context
- Support state snapshots for debugging
- Optional: version control for agent state

---

## Tool Specifications

### 17. Interaction Agent Tools

**send_message_to_agent**
- Parameters: `agent_name` (string), `instructions` (string)
- Creates or reuses execution agent with given name
- Spawns async execution via batch manager
- Returns: `{"status": "submitted", "agent_name": "..."}`

**send_message_to_user**
- Parameters: `message` (string)
- Records user-facing message in conversation log
- Visible to user in chat interface
- Returns: success confirmation

**send_draft**
- Parameters: `draft_content` (string with To/Subject/Body)
- Records draft email for user review
- Does NOT send automatically
- Returns: success confirmation

**wait**
- Parameters: `reason` (string, optional)
- Silent no-op to avoid duplicate responses
- Logged but hidden from user
- Use when: already responded, waiting for user input, task delegated

### 18. Execution Agent MCP Tools

**Gmail Tools** (via Gmail MCP Server)
- `gmail_fetch_emails`: Search and retrieve emails
- `gmail_send_email`: Send email directly
- `gmail_create_draft`: Create draft for user review
- `gmail_send_draft`: Send existing draft by ID
- `gmail_get_email`: Fetch single email by ID
- `gmail_add_label`: Apply label to email
- `gmail_remove_label`: Remove label from email
- `gmail_create_label`: Create new Gmail label
- `gmail_get_profile`: Get user email address

**Trigger Tools** (via Trigger MCP Server)
- `createTrigger`: Schedule one-time or recurring task
- `updateTrigger`: Modify existing trigger
- `listTriggers`: Query scheduled triggers
- `deleteTrigger`: Cancel scheduled trigger

**Custom Task Tools** (via Custom MCP Server)
- `search_email`: Natural language email search with AI
- `summarize_thread`: Summarize email conversation
- `classify_importance`: Determine if email needs attention

---

## System Prompts

### 19. Interaction Agent Behavior

**Role**: User-facing assistant named "Poke" (or your chosen name)

**Capabilities**:
- Understand user requests about email, scheduling, tasks
- Delegate work to specialized execution agents
- Coordinate multiple agents working in parallel
- Communicate results clearly to user
- Ask clarifying questions when needed

**Constraints**:
- Cannot directly access Gmail (must use execution agents)
- Should delegate rather than explain (action-oriented)
- Must wait for execution agent results before responding
- Should use natural, conversational tone

**Tools**:
- Primarily use `send_message_to_agent` for task execution
- Use `send_message_to_user` for direct responses
- Use `send_draft` when email requires user review
- Use `wait` to avoid duplicate responses

### 20. Execution Agent Behavior

**Role**: Task executor with specific name and purpose

**Capabilities**:
- Execute Gmail operations via MCP tools
- Search, analyze, and manage emails
- Create drafts and send emails
- Schedule triggers and reminders
- Maintain execution history for context

**Constraints**:
- No direct user communication
- Must complete tasks as instructed
- Should be thorough and accurate
- Return structured, informative results

**Context**:
- System prompt includes agent's execution history
- Can reference past actions and decisions
- Learns from previous tool usage patterns

---

## Error Handling

### 21. Failure Scenarios

**MCP Server Failures**
- Server disconnected: attempt reconnect with exponential backoff
- Server timeout: mark tool call as failed, provide fallback
- Server crash: restart server automatically, notify admin
- Tool execution error: parse error message, retry if transient

**LLM Failures**
- Rate limiting: queue requests, retry with backoff
- Timeout: retry with shorter context or simpler prompt
- Invalid response: parse errors gracefully, ask LLM to retry
- Context length exceeded: truncate conversation history intelligently

**Agent Failures**
- Execution timeout: mark as failed, return timeout message
- Infinite loop: enforce max iterations, return partial result
- Invalid tool calls: provide error feedback, allow retry
- Resource exhaustion: queue agents, limit concurrent executions

### 22. Graceful Degradation

**Fallback Strategies**
- MCP server down → use cached results or notify user of limitation
- LLM unavailable → return error message, queue for retry
- Database locked → use in-memory state, sync when available

**User Communication**
- Never leave user hanging (always respond, even if "failed")
- Provide actionable error messages ("Gmail is temporarily unavailable, try again in 1 minute")
- Suggest alternatives when primary path fails

---

## Security & Privacy

### 23. Authentication & Authorization

**MCP Server Authentication**
- OAuth tokens for Gmail, Calendar, etc.
- Secure token storage (encrypted, not in plaintext)
- Automatic token refresh before expiration
- Support multiple user accounts

**API Key Management**
- LLM provider API keys in environment variables
- Never log or expose keys in responses
- Rotate keys periodically

**User Isolation**
- Each user has separate conversation log, agent roster, trigger database
- Execution agents cannot access other users' data
- MCP servers use user-specific credentials

### 24. Data Privacy

**Sensitive Information**
- Never log full email content in system logs (metadata only)
- Redact sensitive data (passwords, credit cards) in logs
- Support data retention policies (auto-delete old logs)
- Enable user data export and deletion (GDPR compliance)

**LLM Context**
- Be mindful of sending sensitive email content to LLM providers
- Consider local LLM deployment for privacy-sensitive use cases
- Implement content filtering before sending to LLM

---

## Performance Optimization

### 25. Latency Reduction

**Caching**
- Cache LLM responses for identical requests
- Cache MCP server tool schemas (revalidate periodically)
- Cache email metadata to reduce Gmail API calls

**Parallel Execution**
- Run independent MCP tool calls in parallel
- Spawn multiple execution agents concurrently
- Use async/await for all I/O operations

**Smart Context Management**
- Only include relevant conversation history in LLM calls
- Summarize old messages to reduce token usage
- Use working memory for long-term facts, not full history

### 26. Cost Management

**Model Selection**
- Use cheaper models (Haiku) for simple classification tasks
- Use expensive models (Opus) only when needed
- Implement token budgets per request

**Request Optimization**
- Batch MCP tool calls when possible
- Reduce unnecessary LLM calls (don't call if no tools needed)
- Implement request queuing to avoid rate limits

---

## Testing & Validation

### 27. Test Coverage

**Unit Tests**
- Tool schema conversion (MCP → LLM format)
- Message parsing (XML tags, function calls)
- Batch coordination logic
- Trigger scheduling logic

**Integration Tests**
- Full conversation flow (user → interaction → execution → result)
- MCP server communication
- Background service behavior
- Error handling and retries

**End-to-End Tests**
- Real user scenarios (send email, schedule reminder, search emails)
- Multi-agent coordination
- Conversation continuity across sessions

### 28. Validation Criteria

**Correctness**
- Agents complete tasks as instructed
- Tool calls use correct parameters
- Results are accurate and complete

**Reliability**
- System recovers from failures gracefully
- No data loss during crashes
- Consistent behavior across restarts

**Performance**
- Requests complete within acceptable time (< 10s for simple tasks)
- Background services don't consume excessive resources
- Concurrent execution doesn't degrade performance

---

## Deployment Considerations

### 29. Environment Setup

**MCP Server Deployment**
- Run MCP servers as separate processes or containers
- Configure transport (stdio for local, SSE/WebSocket for remote)
- Set up authentication and secrets management
- Monitor server health and restart on failure

**Application Deployment**
- Web server (FastAPI, Express, etc.) for HTTP API
- Background workers for async task execution
- Process manager (PM2, systemd) for service management
- Logging and monitoring infrastructure

**Configuration**
- Environment variables for API keys, model selection, polling intervals
- Configuration file for MCP server connections
- User-specific settings (preferences, notification rules)

### 30. Monitoring & Observability

**Metrics to Track**
- Request count and latency
- LLM token usage and cost
- MCP tool call success/failure rates
- Execution agent spawn/completion counts
- Background service health

**Alerting**
- MCP server disconnections
- High error rates
- Excessive LLM costs
- Background service failures

**Debugging Tools**
- Conversation replay (step through agent reasoning)
- Execution logs with full tool call/response details
- MCP server communication logs
- Performance profiling

---

## Future Enhancements

### 31. Advanced Capabilities

**Multi-User Support**
- User authentication and session management
- Per-user conversation history and agent roster
- Shared agents for team collaboration

**Enhanced MCP Integration**
- Dynamic MCP server discovery (connect to new servers at runtime)
- MCP resource support (not just tools)
- MCP prompt templates for common tasks

**Improved Status Communication**
- Real-time streaming of execution progress
- Estimated time remaining for tasks
- Progress bars for long-running operations

**Learning & Adaptation**
- Agent performance analytics (which agents are most successful)
- Automatic tool usage optimization
- User preference learning over time

### 32. Extensibility

**Plugin Architecture**
- Support custom MCP servers without code changes
- User-defined tools and agents
- Third-party integrations via MCP

**API Extensions**
- REST API for programmatic access
- Webhooks for external system integration
- GraphQL for flexible data queries

---

## Summary: Key Architectural Decisions

1. **MCP as Primary Integration Layer**: All external capabilities (Gmail, Calendar, etc.) accessed via MCP servers, not direct API calls

2. **Dual-Agent Pattern**: Separation between user-facing orchestration (Interaction Agent) and task execution (Execution Agents)

3. **Async Fire-and-Forget**: HTTP requests return immediately, work happens in background with batch coordination

4. **Persistent Agent State**: Execution agents maintain history across invocations, enabling context-aware task execution

5. **Background Services**: Email watching and trigger scheduling run continuously, independent of user requests

6. **XML/JSON Logging**: Structured, timestamped logs for conversation and execution tracking

7. **Batch Coordination**: Multiple execution agents run in parallel, results aggregated before returning to interaction agent

8. **Configurable Models**: Different LLM models for different agent types and tasks, optimizing cost and performance

9. **Graceful Error Handling**: System continues functioning even when MCP servers or LLMs fail, providing user feedback

10. **Extensible Tool System**: Dynamic tool discovery from MCP servers, easy to add new capabilities

---

## Getting Started Checklist

- [ ] Set up MCP servers (Gmail, Trigger, Custom)
- [ ] Implement MCP client with tool schema aggregation
- [ ] Build Interaction Agent runtime with conversation management
- [ ] Build Execution Agent runtime with MCP tool execution
- [ ] Implement batch coordination manager
- [ ] Set up conversation and execution logging
- [ ] Create background services (email watcher, trigger scheduler)
- [ ] Configure LLM router with model selection
- [ ] Design system prompts for both agent types
- [ ] Implement HTTP API with async task execution
- [ ] Add error handling and retry logic
- [ ] Set up authentication and secrets management
- [ ] Deploy and test end-to-end flows
- [ ] Monitor performance and iterate

---

This prompt provides a complete architectural specification for building an MCP-powered dual-agent system. The actual implementation will depend on your chosen programming language, frameworks, and specific requirements, but the architectural patterns remain consistent.

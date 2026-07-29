# Things to Know for Exam

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

#### The 6 production scenarios

You'll see 4 of the 6 on test day, randomly chosen.

* Customer Support Resolution Agent : escalation logic, identity verification, case-fact persistence.
* Code Generation with Claude Code : multi-file edits, plan mode, hooks.
* Multi-Agent Research System : coordinator/subagent hub-and-spoke, fork\_session, provenance.
* Developer Productivity : CLAUDE.md hierarchy, skills, rules.
* Claude Code for CI/CD : -p flag, JSON output, independent-instance review.
* Structured Data Extraction : JSON schemas, validation-retry, Message Batches API.

#### The Five Exam Domains

The exam is organized around five weighted domains. Each domain tests specific knowledge and skills required for building production Claude applications. Understanding the weight distribution is essential for study planning.

| Domain                                 | Weight |
| -------------------------------------- | :----: |
| Agentic Architecture & Orchestration   |   27%  |
| Tool Design & MCP Integration          |   18%  |
| Claude Code Configuration & Workflows  |   20%  |
| Prompt Engineering & Structured Output |   20%  |
| Context Management & Reliability       |   15%  |

#### Domain 1: Agentic Architecture and Orchestration (27%)

* Agentic Loops
  * Use `stop_reason` to control execution flow.
  * `tool_use` → execute tool and continue.
  * `end_turn` → finish the agent.
  * Append tool results to conversation history before the next request.
  * Design proper termination conditions.
* Multi-Agent Orchestration
  * Hub-and-spoke (coordinator → specialists).
  * Handoff chains.
  * Parallel fan-out.
  * Centralized coordinator vs peer-to-peer delegation.
  * Use Agent SDK orchestration patterns.
* Subagent Invocation & Context
  * Subagents do not inherit parent conversation history.
  * Coordinator must explicitly pass required context.
  * Isolated execution context.
* Session State & Resumption
  * Maintain conversation history.
  * Context window management.
  * Progressive summarization.
  * Immutable fact blocks.
  * Resume long-running sessions.
* SDK Hooks
  * `PreToolUse` hooks.
  * `PostToolUse` hooks.
  * Block, modify, validate, or log tool calls.
  * Deterministic policy enforcement.
* Task Decomposition
  * Break complex tasks into subtasks.
  * Define clear boundaries.
  * Specify expected outputs.
  * Define success criteria.
* Programmatic Enforcement vs Prompt Guidance (Most Tested)
  * Hooks/interceptors enforce mandatory rules.
  * Prompts provide guidance only.
  * Use hooks for identity verification, refund limits, permissions, etc.
* Task Tool & Session Management
  * Task tool.
  * `fork_session`.
  * Coordinator/subagent patterns.
  * Agentic workflow design.

#### Domain 2: Tool Design and MCP Integration (18%)

* Effective Tool Interfaces
  * Clear tool descriptions.
  * Well-designed input schemas.
  * Enable accurate tool selection.
  * Avoid ambiguous parameters.
* Structured Error Responses
  * Use `isError: true`.
  * Differentiate:
    * Transient errors.
    * Business logic errors.
    * Permission errors.
  * Include retry information.
  * Help agents recover intelligently.
* Tool Distribution
  * Assign tools to appropriate agents.
  * Configure `tool_choice`.
  * Control automatic vs forced tool selection.
* MCP Server Integration
  * Configure MCP servers.
  * `.mcp.json` → project-level (shared).
  * `~/.claude.json` → user-level (personal).
  * Multi-server configuration.
* MCP Production Concepts
  * SSE transport trade-offs.
  * Authentication patterns.
  * Tool consolidation vs splitting.
  * Environment variable expansion.
* Tool Design Best Practices
  * High-quality descriptions.
  * Resource organization.
  * Content catalogs.
  * Reusable tool interfaces.

#### Domain 3: Claude Code Configuration and Workflows (20%)

* CLAUDE.md Hierarchy
  * User-level.
  * Project-level.
  * Directory-level.
  * Precedence rules.
  * `.claude/rules/`.
  * `@import`.
* Custom Slash Commands & Skills
  * `.claude/commands/`.
  * `.claude/skills/`.
  * `SKILL.md`.
  * Frontmatter options.
  * `fork` option for isolated sub-agents.
* Plan Mode
  * When to use planning.
  * Planning vs direct execution.
  * Complex task decomposition.
* CI/CD Integration
  * `-p` / `--print`.
  * `--output-format json`.
  * `--json-schema`.
  * Non-interactive execution.
  * Pipeline integration.
* Built-in Claude Code Tools
  * Read.
  * Write.
  * Edit.
  * Bash.
  * Grep.
  * Glob.
  * Appropriate use cases.
* MCP Configuration
  * Multi-server access.
  * Project vs user scope.
  * Environment variable expansion.

#### Domain 4: Prompt Engineering and Structured Output (20%)

* Explicit Criteria Prompting
  * Measurable requirements.
  * Specific instructions.
  * Avoid vague prompts.
* Few-Shot Prompting
  * Typically 2–4 examples.
  * Improve consistency.
  * Handle ambiguous tasks.
* Structured Output
  * `tool_use`.
  * JSON Schema.
  * Nullable fields.
  * Prevent hallucinations.
  * Schema enforcement.
* Validation & Retry Loops
  * Validate outputs.
  * Retry invalid responses.
  * Feedback-driven refinement.
  * Schema verification.
* Multi-Pass Review
  * Independent reviewer agents.
  * Multi-instance review.
  * Avoid self-review bias.
  * Separate reasoning contexts.
* Message Batches API
  * Up to 50% cheaper.
  * ≤24-hour completion.
  * No multi-turn tool support.

## Domain 5: Context Management and Reliability (15%)

* CALM Framework
  * Context-Aware LLM Management.
  * Prompt caching.
  * `cache_control` breakpoints.
  * Conversation compaction.
  * Token estimation.
* Escalation Patterns
  * Escalate for:
    * Policy gaps.
    * Explicit customer requests.
    * Capability limitations.
    * No meaningful progress.
  * Do not escalate based on:
    * Sentiment.
    * Self-confidence score.
* Error Propagation
  * Propagate errors across agents.
  * Structured error handling.
  * Recovery strategies.
* Information Provenance
  * Track information sources.
  * Maintain workflow traceability.
  * Preserve evidence across agents.
* Confidence Calibration
  * Confidence-routed human review.
  * Human-in-the-loop workflows.
  * Review thresholds.
* Context Optimization
  * Lost-in-the-middle mitigation.
  * Persistent fact blocks.
  * Trim tool outputs.
  * Scratchpad files.
  * Context window management.
* Error Handling
  * Transient errors.
  * Business logic errors.
  * Permission errors.
  * Retry strategies.
  * Escalation criteria.

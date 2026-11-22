# Claude Code Equivalence Matrix

*Generated: 2026-11-22 — maps DSH v0.2.2-rc.5 capabilities to Claude Code native equivalents*

| DSH Bundle | Category | Claude Code Equivalent | Description |
|---|---|---|---|
| `@deepseek-ai/dsh-base` | core | `bash`, `terminal_open`, `terminal_read`, `terminal_send` | Basic DSH runtime operations — shell execution, terminal control |
| `@deepseek-ai/dsh-web-app` | ui | `browser-use`, `web_fetch`, `web-search` | Web application browsing and UI interaction |
| `@deepseek-ai/dsh-experimental-auto-review` | review | `code-review`, `review` | Automated code review and quality assessment |
| `@deepseek-ai/dsh-experimental-plugin-market-bundle` | market | `plugin_manager`, `plugin_market` | Plugin marketplace browsing and installation |
| `@deepseek-ai/dsh-experimental-forge-bundle` | scaffold | `gstack`, `skill`, `create_goal` | Project scaffolding and skill generation |
| `@deepseek-ai/dsh-personalized-recommendations` | personalization | `skill`, `enhance-prompt` | Personalized recommendations and prompt enhancement |
| `@deepseek-ai/dsh-experimental-inspector-profile` | debugging | `lsp`, `str_replace_editor`, `read` | Profile inspection and debugging capabilities |
| `@deepseek-ai/dsh-experimental-cot-translation-bundle` | translation | `enhance-prompt` | Chain-of-thought translation and reasoning |
| `@deepseek-ai/dsh-experimental-session-titles-bundle` | session | `session_event_read`, `session_event_search`, `session_trace` | Session history tracking and title management |
| `@deepseek-ai/dsh-experimental-badge-skill-bundle` | skills | `skill`, `todo_write`, `working_directory` | Skill badge management and workflow tracking |
| `@deepseek-ai/dsh-deepseek-chat-import` | import | `web_fetch`, `skill` | DeepSeek chat import and migration |
| `@deepseek-ai/dsh-subagent-codex` | subagent | `subagent`, `subagent_fork`, `list_subagent_models` | Subagent delegation and codex-based agents |
| `@deepseek-ai/dsh-subagent-claude-code` | subagent | `subagent`, `send_message`, `interrupt_agent` | Claude Code-specific subagent orchestration |
| `@deepseek-ai/dsh-experimental-voice-input-bundle` | input | `enhance-prompt` (workaround) | Voice input processing (no native equivalent) |
| `@adwmc/helm-d` | third-party | `terminal_read`, `bash`, `pwsh` | Third-party Helm-d package manager integration |

## Gap Analysis

| Gap | DSH Tool | Workaround |
|---|---|---|
| Voice input | `dsh-experimental-voice-input-bundle` | `enhance-prompt` + external STT services |
| Codex workflows | `dsh-subagent-codex` | `subagent_fork` + `list_subagent_models` |
| Plugin market | `dsh-experimental-plugin-market-bundle` | Manual verification vs Claude Code Marketplace |
| CoT translation | `dsh-experimental-cot-translation-bundle` | `enhance-prompt` skill |
| Session titles | `dsh-experimental-session-titles-bundle` | `session_event_trace` (manual) |
| Chat import | `dsh-deepseek-chat-import` | `web_fetch` + custom scripts |
| Personalized recommendations | `dsh-personalized-recommendations` | `enhance-prompt` + custom skill dev |
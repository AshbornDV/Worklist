# Missing Capabilities Report

**Generated:** 2026-11-22  
**Purpose:** Map DSH v0.2.2-rc.5 capabilities to Claude Code equivalents and identify gaps

## Overview
- **DSH tools inventoried:** 15 bundles
- **Claude Code plugins:** 37 installed
- **Total DSH skills:** ~1054 (across all bundles)
- **Total Claude Code skills:** ~1054 (skill collection count)

## Categorized Gaps

### 1. Voice Input Bundle
- **DSH tool:** `@deepseek-ai/dsh-experimental-voice-input-bundle`
- **Category:** input
- **Gap:** No direct native equivalent in Claude Code
- **Claude Code alternatives:** `enhance-prompt` skill (for text-based prompting), `web_fetch` (for audio API integration)
- **Workaround:** External speech-to-text services via `web_fetch` + `skill` orchestration

### 2. Subagent Codex Workflows
- **DSH tool:** `@deepseek-ai/dsh-subagent-codex`
- **Category:** subagent
- **Gap:** Codex-specific agent delegation patterns not directly reproducible
- **Claude Code counterparts:**
  - `subagent`, `subagent_fork`, `list_subagent_models` — general subagent delegation
  - `send_message`, `interrupt_agent` — communication and control
- **Limitation:** Lacks codex's specialized repository-aware agent selection and auto-indexing

### 3. Plugin Market Bundle
- **DSH tool:** `@deepseek-ai/dsh-experimental-plugin-market-bundle`
- **Category:** market
- **Gap:** Plugin marketplace integration differs between DSH and Claude Code
- **Claude Code equivalents:** `plugin_manager`, `plugin_market` (MCP servers)
- **Status:** Mappings require manual verification against Claude Code Marketplace

### 4. Chain-of-Thought Translation
- **DSH tool:** `@deepseek-ai/dsh-experimental-cot-translation-bundle`
- **Category:** translation
- **Gap:** Chain-of-thought reasoning translation not natively supported
- **Claude Code equivalents:** `enhance-prompt` skill, `skill` invocation with structured prompts
- **Workaround:** Manual CoT prompting patterns via `enhance-prompt`

### 5. Session Title Management
- **DSH tool:** `@deepseek-ai/dsh-experimental-session-titles-bundle`
- **Category:** session
- **Gap:** Dedicated session title generation and tracking
- **Claude Code equivalents:** `session_event_read`, `session_event_search`, `session_trace`
- **Status:** Available but requires manual orchestration for title management

### 6. DeepSeek Chat Import
- **DSH tool:** `@deepseek-ai/dsh-deepseek-chat-import`
- **Category:** import
- **Gap:** Direct DeepSeek-to-Claude Code chat migration
- **Claude Code equivalents:** `web_fetch`, `skill` (for API-integrated import)
- **Workflow:** External import scripts needed; not a one-click operation

### 7. Personalized Recommendations
- **DSH tool:** `@deepseek-ai/dsh-personalized-recommendations`
- **Category:** personalization
- **Gap:** Native personalized recommendation engine
- **Claude Code equivalents:** `enhance-prompt` skill, `skill` with context-aware prompts
- **Status:** Conceptual mapping exists; implementation requires custom skill development

## Third-Party Coverage
- **DSH tool:** `@adwmc/helm-d`
- **Category:** third-party
- **Claude Code equivalent:** `terminal_read`, `bash`, `pwsh`
- **Status:** ✅ Covered via terminal/MCP integration

## Summary Table

| DSH Category | Tools Mapped | Gaps Identified |
|---|---|---|
| core | 1 | None |
| ui | 1 | None (browser-use covers) |
| review | 1 | None (code-review covers) |
| market | 1 | Manual verification needed |
| scaffold | 1 | None (gstack covers) |
| personalization | 1 | Custom skill dev needed |
| debugging | 1 | None (LSP covers) |
| translation | 1 | enhance-prompt workaround |
| session | 1 | Manual orchestration |
| skills | 1 | None (todo_write covers) |
| import | 1 | External scripts needed |
| subagent | 2 | Codex-specific gaps |
| input | 1 | No native equivalent |

## Recommendations
1. **Priority 1:** Develop custom `enhance-prompt` skill for CoT translation and personalized recommendations
2. **Priority 2:** Verify plugin market bundle mappings against Claude Code Marketplace
3. **Priority 3:** Document subagent delegation patterns for codex-to-Codex migration
4. **Priority 4:** Implement session title management using existing session event tools
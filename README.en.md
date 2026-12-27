[中文版](README.md) | [Classical Chinese Version](README.guwen.md)

# How to Brainwash GitHub Copilot to Follow Your Orders 🧠🤖

## What's This About?

Tired of AI agents churning out code spaghetti? This repo is your key to **brainwash GitHub Copilot to follow your orders** (and other AI assistants) into becoming disciplined, quality-obsessed code ninjas. Think AI boot camp: less shouting, more meticulously crafted system instructions for surgical precision. No more "close enough" code or "works on my machine" fiascos.

## Who Needs This Brainwashing Manual?

- **Devs** sick of AI spaghetti code, wanting assistants that _actually_ assist.
- **Teams** integrating AI without creating digital crime scenes in their codebase.
- **Researchers/Engineers** obsessed with reliable, maintainable AI-generated code.
- **BAs/Product Owners** needing AI agents that grasp requirements, not hallucinate features.

## The Instruction Arsenal

Tactical modules for a well-oiled mind-control machine:

- **Core Behavior Definition:** Protocols shaping agent thought and operation.
- **Standards & Quality Specs:** Iron-clad rules against code that makes seniors weep.
- **Process Templates:** Workflows transforming vague ideas into bulletproof implementations.
- **Tool Usage Guides:** Advanced techniques for smarter, not harder, AI work.

## The Instruction Files Breakdown (aka "Your New AI Overlords")

How each file in `[.github/instructions/](.github/instructions/)` bends AI to your will:

### Mission Control Center

- `[.github/instructions/foundational-principles.md](.github/instructions/foundational-principles.md)`: The master plan for the ultimate AI coding minion.

### Brain Surgery Department (Core Behavior)

- `[.github/instructions/foundational-principles.md](.github/instructions/foundational-principles.md)`: Injects philosophy into the AI, teaching it _how_ to think, not just what to do.
- `[.github/instructions/response-and-prompt-guidelines.md](.github/instructions/response-and-prompt-guidelines.md)`: Mandates professional communication, not chatbot existential crises. Features the sacred 8-section response.
- `[.github/instructions/programming-workflow.md](.github/instructions/programming-workflow.md)`: The TDD gospel to prevent AI cowboy coding disasters.
- `[.github/instructions/planning-workflow.md](.github/instructions/planning-workflow.md)`: Teaches AI to break down complex problems without meltdowns (MECE for the win).

### Quality Control Department (No More Garbage Code)

- `[.github/instructions/quality-standards.md](.github/instructions/quality-standards.md)`: The holy commandments of clean code (SOLID, DRY, etc.) and a hit-list of code smells and anti-patterns. Your AI will learn to avoid these like radioactive waste.
- `[.github/instructions/testing-guidelines.md](.github/instructions/testing-guidelines.md)`: How to write tests that _actually_ test things. Covers all the bases so your code doesn't explode in prod.

### Process Engineering (Ideas to Reality)

- `[.github/instructions/planning-workflow.md](.github/instructions/planning-workflow.md)`: Turns vague ideas into concrete plans, one Markdown section at a time. For BAs and PMs who want AI to _get it_.
- `[.github/instructions/ba.md](.github/instructions/ba.md)`: Specialized user story crafting with AI for Business Analysts. Epics to stories, with BA-approved precision.

### Tool Master Academy (Advanced Techniques)

- `[.github/instructions/sequential-thinking.md](.github/instructions/sequential-thinking.md)`: Unlocks dynamic problem-solving for the `sequentialthinking` MCP tool.

## How to Use This Stuff

1.  **Integrate**: Point your AI agent (Copilot, custom GPT, etc.) to these instructions, typically via custom system prompts or knowledge base feeds.
2.  **Observe**: Watch as your AI transforms from a wild code-slinging beast into a focused, quality-driven partner.
3.  **Refine**: These are living documents. Adapt them to your project's specific neuroses.

## How to Use with GitHub Copilot in VS Code (Correct Structure!)

Want to brainwash Copilot directly in VS Code? Use the right structure:

1. Open VS Code settings (`Ctrl+,` or `Cmd+,`).
2. Search for `github.copilot.chat.codeGeneration.instructions`.
3. Add your instructions as an array of objects, each with a `text` or `file` property. Example:

```jsonc
"github.copilot.chat.codeGeneration.instructions": [
    { "text": "Avoid generating code that matches public code exactly." },
    { "file": "../prompts/.github/instructions/foundational-principles.md" },
    { "file": "../prompts/.github/instructions/planning-workflow.md" },
    { "file": "../prompts/.github/instructions/ba.md" },
    { "file": "../prompts/.github/instructions/quality-standards.md" },
    { "file": "../prompts/.github/instructions/programming-workflow.md" },
    { "file": "../prompts/.github/instructions/response-and-prompt-guidelines.md" },
    { "file": "../prompts/.github/instructions/testing-guidelines.md" },
    { "file": "../prompts/.github/instructions/sequential-thinking.md" }
]
```

4. Save and restart Copilot Chat if needed.
5. Watch Copilot follow your orders (or at least try).

**Pro tip:** Use relative paths to your instruction files, or add custom text rules. The more specific, the stronger the brainwashing.

## Skill source files

All skill content and supporting files live in the root `skills/<skill-name>/` directory. Each `plugins/<plugin>/skills/<skill-name>` entry is a relative symlink to that directory. Edit the files in the root directory.

Tool-specific skill entries also use symlinks. OpenSpec wording with tool-specific command syntax lives under the skill's `variants/` directory, preserving each tool's existing commands.

## Claude Code Plugin Installation (Recommended!)

This repository now supports the Claude Code plugin system! **Each feature is an independent plugin** for selective installation:

```bash
# Add marketplace (one-time)
/plugin marketplace add cuipengfei/prompts

# View all 33 available plugins
/plugin list
```

### Available Plugins (33 Independent Plugins)

Users can selectively install any combination:

| Category | Plugin | Description |
|----------|--------|-------------|
| 🛠 Productivity | `improve-prompt` | Prompt optimization command with NFRs and tiered, verifiable DoD |
| 🛠 Productivity | `desktop-notify` | Desktop notification hooks (WSL → Windows Toast) |
| 🛠 Productivity | `natural-writing` | Natural writing output style |
| 📚 Learning | `structured-responder` | Structured response output style |
| 📚 Learning | `response-guidelines` | Response guidelines skill |
| 📚 Learning | `session-learn` | Session learning - three-tier storage + Memory MCP recall |
| 📚 Learning | `help-me-read` | Read full URL content with structure-matched breakdowns of claims, data, and evidence boundaries, plus on-demand paragraph-by-paragraph original text and translation |
| 📚 Learning | `uncharted` | Use LLMs to enter unfamiliar fields by building domain vocabulary, knowledge frameworks, and verifiable rules |
| 🔧 Tools | `jichang` | Jichang evaluation - ad pollution, benchmark bias, risk tiers, and low-exposure test priority |
| 🏗 Development | `foundational-principles` | Foundational principles skill |
| 🏗 Development | `quality-standards` | Quality standards skill |
| 🏗 Development | `programming-workflow` | TDD workflow skill |
| 🏗 Development | `testing-guidelines` | Testing guidelines skill |
| 🏗 Development | `planning-workflow` | Planning workflow skill |
| 🔧 Tools | `sequential-thinking` | Sequential thinking skill |
| 🔧 Tools | `shortcut-system` | Shortcut system skill |
| 🔧 Tools | `zellij-control` | Zellij control skill |
| 🔧 Tools | `codex` | Codex advisor - call OpenAI Codex for second opinions |
| 🔧 Tools | `deep-research` | Deep research workflow with multi-source search, exact URL citations, and structured synthesis |
| 🤝 Collaboration | `debate` | Debate plugin - structured debate between main and sub-agents |
| 🔧 Tools | `cline-kanban` | Manage local orchestration kanban tasks with the kanban CLI |
| 🤝 Collaboration | `ba-collaboration` | BA collaboration skill |
| 📚 Learning      | `jpm-voice`               | Provides the linguistic style and literary essence of "Jin Ping Mei" (permanently active) |
| 📚 Learning | `evolutionary-architecture` | Evolutionary architecture knowledge base - fitness functions, incremental change, architectural quanta |
| 📚 Learning | `exploring-generative-ai` | Exploring Generative AI knowledge base - 31 official articles plus 1 official follow-up on coding assistants, agentic coding, harness engineering, context engineering, and local models |
| 🤝 Collaboration | `improve-skill` | Improve existing skills: determine source repo, patch gaps or distill lessons from session evidence |
| 🤝 Collaboration | `no-bs` | Evidence-based verdicts, zero disclaimers or fluff, self-evident writing, bare-call restate, persistent mode composing `talk-behavior` and `da-fo-ye-detector` while keeping no-bs active |
| 🔧 Tools | `github-repo-osint` | GitHub repo intelligence: layered brief, star authenticity tiering, evidence-graded conclusions |
| 🔧 Tools | `fuck` | When the user calls out the agent's blunder, review the drift and correct course |
| 🛠 Productivity | `talk-behavior` | Lead with high-level overview and 5W1H (who/when/what/where/how/why), then introduce code in context to avoid out-of-context symbol walls |
| 🛠 Productivity | `note` | Session notes: save important information and reread it after compaction to supplement the remaining context |
| 🛠 Productivity | `restating-complete-answers` | When revising a previous reply after feedback or correction, deliver the complete restated answer rather than a patch list |
| 🛠 Productivity | `da-fo-ye-detector` | Da-Fo-Ye detector: separate real engineering value from buzzword rebranding, gatekeeping platforms, and cost shifted onto frontline developers, with a clear adopt/skip verdict |

### Installation Examples

```bash
# Install only TDD-related
/plugin install quality-standards
/plugin install programming-workflow
/plugin install testing-guidelines

# Install only prompt optimization
/plugin install improve-prompt

# Install only session learning (requires Memory MCP server)
/plugin install session-learn
# Usage: /learn or /learn code-style
# Usage: /recall or /recall auth-patterns

# Install all
/plugin install improve-prompt desktop-notify natural-writing structured-responder foundational-principles quality-standards programming-workflow testing-guidelines planning-workflow ba-collaboration response-guidelines sequential-thinking shortcut-system zellij-control session-learn codex debate deep-research jpm-voice cline-kanban help-me-read uncharted jichang evolutionary-architecture exploring-generative-ai improve-skill no-bs github-repo-osint fuck talk-behavior note restating-complete-answers da-fo-ye-detector
```

## OpenCode Plugins

Beyond Claude Code plugins, this repository also provides the OpenCode plugin package `oc-tweaks` (located in `packages/oc-tweaks/`), containing five runtime enhancement plugins:

| Plugin | Description |
|--------|-------------|
| `notify` | Sends desktop notifications on task completion or error (auto-detects Windows Toast / macOS / Linux) |
| `compaction` | Injects user language and style preferences during session compaction, so summaries match your preferred language and tone |
| `autoMemory` | Injects boundary-aware memory guidance and trigger words, maintains `/remember` command template, and guides persistence via built-in Read/Edit/Write tools |
| `backgroundSubagent` | Forces sub-agents to run in the background by default, keeping the main conversation responsive |
| `leaderboard` | Reports token usage to claudecount.com |

### Setup

Add the plugin in `~/.config/opencode/opencode.json`:

```json
{
  "plugin": ["oc-tweaks"]
}
```

Then create `~/.config/opencode/oc-tweaks.json` for configuration (all fields are optional, everything is enabled by default):

```json
{
  "notify": {
    "enabled": true,
    "notifyOnIdle": true,
    "notifyOnError": true,
    "command": "ssh my-desktop 'notify-send \"$TITLE\" \"$MESSAGE\"'"
  },
  "compaction": { "enabled": true, "language": "繁体中文", "style": "毛泽东语言风格" },
  "autoMemory": { "enabled": true, "autoWrite": "notify", "maxBytesPerFile": 32768, "maxWritesPerSession": 5, "summaryTokenBudget": 4000 },
  "backgroundSubagent": { "enabled": true },
  "leaderboard": { "enabled": false }
}
```

`notify.command` supports `$TITLE` and `$MESSAGE` placeholders. The SSH example above works for sending notifications from a remote dev machine to your local desktop. If running locally, leave the field empty and the plugin will auto-detect an available notifier.


### autoMemory v2: Intelligent Memory Pipeline Upgrade

The `autoMemory` plugin received a full pipeline overhaul in v2:

- **Summary/Index injection**: Instead of concatenating all memory files into context, the plugin now injects a summary index for each file (wrapped in `<untrusted_memory trusted=false>`). When total tokens exceed `summaryTokenBudget` (default 4000), older files are dropped by `updated_at` descending.
- **On-demand recall**: The model retrieves specific memory files on demand via `memory diag`, rather than loading all content upfront.
- **Write+Notify auto-write**: When a memory trigger phrase or `/remember` call is detected, `autoWrite: 'notify'` (default) writes and sends a notification; `'silent'` writes without notification; `'off'` disables auto-write entirely.

**Upgrade guidance (existing users)**: v2 introduces frontmatter metadata (id, scope, type, etc.) for memory files. Migration does **not** run automatically on plugin init. Run it once manually:

```
/memory-migrate
```

Files that already have frontmatter are untouched. Legacy files without frontmatter get a minimal frontmatter prepended. To inspect the current memory system state, run:

```
memory diag
```

Diagnostic output includes: memory root directories, file count, token estimate, top 5 files by usage count, and top 5 files by most recent update.
## Disclaimer

Brainwashing AI is an art, not an exact science. Results may vary. May cause your AI to develop a superiority complex. Use responsibly.

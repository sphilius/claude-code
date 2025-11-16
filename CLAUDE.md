# Claude Code Repository - Developer Guide

## Overview

**Claude Code** is Anthropic's official agentic coding assistant that lives in your terminal, IDE, and GitHub integration. It's an AI-powered development tool that understands codebases and helps developers code faster through natural language commands, automated workflows, and intelligent code understanding.

**Current Version:** 2.0.28
**Distribution:** NPM package `@anthropic-ai/claude-code`
**Requirements:** Node.js 18+
**License:** Commercial Terms of Service © Anthropic PBC

## Project Purpose

Claude Code transforms how developers interact with their codebase by providing:

1. **Natural Language Interface**: Execute complex coding tasks through conversational commands
2. **Intelligent Code Understanding**: Deep analysis of codebases to provide context-aware assistance
3. **Automated Workflows**: Git operations, code review, feature development, and more
4. **Extensible Plugin System**: Community-driven extensions for custom workflows
5. **Multi-Agent Architecture**: Specialized AI agents for different aspects of development

## Repository Structure

```
claude-code/
├── .claude/                    # Project-level slash commands
│   └── commands/              # commit-push-pr, dedupe
├── .claude-plugin/            # Plugin marketplace configuration
│   └── marketplace.json       # Bundled plugins registry
├── .devcontainer/             # Docker development environment
├── .github/                   # GitHub automation & templates
│   ├── ISSUE_TEMPLATE/        # 5 issue templates
│   └── workflows/             # 9 CI/CD workflows
├── examples/                  # Example implementations
│   └── hooks/                 # Hook examples
├── plugins/                   # 6 official plugins
│   ├── agent-sdk-dev/        # SDK scaffolding & verification
│   ├── code-review/          # Automated PR review
│   ├── commit-commands/      # Git workflow automation
│   ├── feature-dev/          # 7-phase feature development
│   ├── pr-review-toolkit/    # 6 specialized review agents
│   └── security-guidance/    # Security warnings & checks
├── scripts/                   # TypeScript automation scripts
├── CHANGELOG.md              # Version history (857 lines)
├── README.md                 # Getting started guide
└── SECURITY.md               # Security reporting via HackerOne
```

## Technology Stack

**Core Technologies:**
- **Node.js 18+** - Primary runtime environment
- **TypeScript** - Scripts and SDK development
- **Python 3** - Hook implementations and examples
- **Docker** - Sandboxed development containers

**AI Models:**
- **Claude Sonnet 4.5** (`claude-sonnet-4-5-20250929`) - Primary model
- **Haiku 4.5** - Fast exploration and search
- **Opus 4** - Advanced reasoning tasks

**Development Tools:**
- **ripgrep (rg)** - Fast file content search
- **GitHub CLI (gh)** - Issue and PR management
- **delta** - Enhanced git diffs
- **VS Code** - Official extension available

**Integration Points:**
- **MCP (Model Context Protocol)** - Server integration framework
- **OpenTelemetry** - Telemetry and observability
- **OAuth** - Authentication flows
- **Bedrock/Vertex AI** - Alternative AI platforms

## Core Features

### 1. Multi-Agent System
- **Explore Agent**: Efficient codebase search (Haiku-powered)
- **Plan Agent**: Complex task planning and orchestration
- **Code Explorer**: Deep feature analysis
- **Code Architect**: Feature design and blueprints
- **Code Reviewer**: Quality assurance and compliance

### 2. Plugin Architecture
Six official plugins provide extended functionality:

**agent-sdk-dev**
- `/new-sdk-app` - Interactive SDK project scaffolding
- Agents: Python & TypeScript SDK verifiers

**code-review**
- `/code-review` - Automated PR review
- 4 parallel agents with confidence scoring (≥80 threshold)
- CLAUDE.md compliance checking
- False positive filtering

**commit-commands**
- `/commit` - Smart commit messages
- `/commit-push-pr` - Complete git workflow
- `/clean_gone` - Branch cleanup

**feature-dev**
- `/feature-dev` - 7-phase development workflow
- Discovery → Exploration → Design → Implementation → Review

**pr-review-toolkit**
- 6 specialized agents: comment analyzer, test analyzer, silent failure hunter, type design analyzer, code reviewer, code simplifier

**security-guidance**
- PreToolUse hooks for security warnings
- Detects: command injection, XSS, unsafe patterns

### 3. Slash Commands System
- Custom markdown-based commands (`.claude/commands/`)
- Project and user-level commands
- Dynamic discovery and argument support
- Example: `/commit-push-pr`, `/dedupe`

### 4. Hooks System
Execute custom scripts at specific lifecycle events:
- **SessionStart/SessionEnd** - Session lifecycle
- **PreToolUse/PostToolUse** - Tool execution hooks
- **UserPromptSubmit** - Input validation
- **PreCompact** - Context management

### 5. GitHub Automation
Nine GitHub Actions workflows:
- **claude-issue-triage.yml** - AI-powered issue labeling
- **claude-dedupe-issues.yml** - Duplicate detection and closure
- **auto-close-duplicates.yml** - Automated duplicate handling
- **oncall-triage.yml** - On-call issue routing
- **lock-closed-issues.yml** - Issue management
- **log-issue-events.yml** - Event tracking
- **issue-opened-dispatch.yml** - Issue processing triggers

### 6. Advanced Capabilities
- **Thinking Modes**: Standard, "think", "ultrathink" for extended reasoning
- **Plan Mode**: Multi-step task orchestration
- **Auto-Accept Mode**: Streamlined file operations
- **Session Resume**: Continue previous conversations
- **Web Search**: Internet research integration
- **PDF Reading**: Document analysis
- **Background Commands**: Long-running process management
- **Sandbox Mode**: Secure bash execution (Linux/macOS)

## What's Been Accomplished

### Major Milestones (v2.0.x)

**v2.0.28 (Current)**
- Plan agent introduced for complex task orchestration
- Subagent resume capability
- Dynamic model selection for subagents
- Budget control with `--max-budget-usd` flag
- Git-based plugin branch/tag support
- .gitignore bypass for slash command discovery

**v2.0.27**
- Redesigned permission prompt UI
- Session resume with branch filtering and search
- VS Code .gitignored file search support

**v2.0.24-25**
- Legacy SDK migration to `@anthropic-ai/claude-agent-sdk`
- Sandbox mode release for secure bash execution
- Web → CLI teleport support
- Bedrock auth improvements

**v2.0.20-22**
- **Claude Skills system** introduced
- Haiku 4.5 model support
- Interactive question tool
- MCP structured content support
- Enterprise MCP allowlist/denylist

**v2.0.17**
- **Explore subagent** (Haiku-powered) for efficient codebase search
- Automatic Sonnet-for-planning, Haiku-for-execution
- Significant context savings

**v2.0.12**
- **Plugin System** officially released
- Plugin marketplace with `/plugin` commands
- Repository-level plugin configuration
- Community plugin ecosystem launched

### Recent Development Activity

**Latest Commits (Last 20):**
- Code review plugin added to marketplace
- Automated oncall triage workflow
- Upgraded to Claude Sonnet 4.5 in workflows
- Comprehensive plugin documentation
- Continuous changelog updates

## What's Working Well

### Proven Successes

✅ **Plugin Ecosystem**: Successfully launched with 6 official plugins, marketplace system, and community adoption

✅ **Multi-Agent Parallelization**: 4+ agents running simultaneously for code review with independent analysis

✅ **Confidence-Based Filtering**: 80+ threshold in code review dramatically reduces false positives

✅ **Git Workflow Automation**: Streamlined commits, pushes, and PR creation with intelligent messaging

✅ **GitHub Issue Automation**: AI-powered triage, duplicate detection, and labeling working in production

✅ **Performance Optimization**: Haiku 4.5 for exploration saves significant context while maintaining quality

✅ **Codebase Understanding**: Explorer agents successfully trace execution paths and dependencies

✅ **Sandbox Security**: Containerized bash execution prevents security issues

✅ **Cross-Platform Support**: Linux, macOS, Windows (WSL) all functioning

✅ **Community Engagement**: Active Discord community, comprehensive documentation, responsive issue handling

## Challenges Addressed

### Issues Resolved Through Development

**Permission Handling**
- ❌ Initial: macOS permission prompts on launch from home directory
- ✅ Fixed: v2.0.28 - Improved permission detection logic

**VS Code Integration**
- ❌ Initial: Settings reset, warmup conversation issues, Shift+Enter backslash
- ✅ Fixed: v2.0.27, v2.0.28 - Comprehensive VS Code extension fixes

**Context Management**
- ❌ Initial: Large codebases caused context overflow
- ✅ Fixed: v2.0.17 - Explore subagent with Haiku reduces context usage

**False Positives in Review**
- ❌ Initial: Too many irrelevant code review comments
- ✅ Fixed: Confidence scoring system filters issues <80

**File Edit Resumption**
- ❌ Initial: Resumed sessions couldn't edit previously created files
- ✅ Fixed: v2.0.15 - Resume state properly tracks file operations

**Security Concerns**
- ❌ Initial: Unrestricted bash execution
- ✅ Fixed: v2.0.24 - Sandbox mode for Linux/macOS

**Performance**
- ❌ Initial: Slow codebase exploration
- ✅ Fixed: Haiku-powered Explore agent, parallel agent execution

## Development Guidelines

### Code Review Standards

When contributing to this repository, code reviews use the `/code-review` plugin which checks:

1. **CLAUDE.md Compliance** (this file) - Adherence to documented guidelines
2. **Bug Detection** - Obvious errors in changes (not pre-existing issues)
3. **Context Analysis** - Historical git blame for context-based issues
4. **Confidence Threshold** - Only issues scoring ≥80 are flagged

### Commit Conventions

Use semantic commit messages:
- `feat:` - New features
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `docs:` - Documentation updates
- `refactor:` - Code restructuring

Example: `feat: Add Plan subagent for complex task orchestration`

### Plugin Development

When creating plugins for this repository:

1. **Structure**: Follow standard `.claude-plugin/plugin.json` format
2. **Documentation**: Include comprehensive README.md
3. **Testing**: Provide example usage and test cases
4. **Marketplace**: Add to `.claude-plugin/marketplace.json` if bundling
5. **Validation**: Use `/plugin validate` before submitting

### Issue Templates

Five structured templates ensure quality bug reports and feature requests:
- 🐛 Bug Report
- ✨ Feature Request
- 📚 Documentation Issue
- 🤖 Model Behavior Issue
- ⚙️ Configuration Guide Request

### Testing Approach

- **Manual Testing**: Primary validation method for CLI interactions
- **GitHub Workflows**: Automated triage and duplicate detection
- **Plugin Validation**: `/plugin validate` for structure verification
- **Integration Testing**: Real-world usage in development workflows

## What's Next

### Immediate Priorities

1. **Bug Fixes**: Ongoing resolution of user-reported issues via GitHub
2. **Performance**: Continue optimizing context usage and agent efficiency
3. **Plugin Ecosystem**: Expand community plugins and marketplace
4. **Documentation**: Keep guides current with rapid feature releases

### Roadmap Themes

**Enhanced Automation**
- More sophisticated GitHub workflows
- Intelligent test generation
- Automated dependency updates

**Deeper Code Understanding**
- Improved execution path tracing
- Better architectural analysis
- Cross-repository understanding

**Plugin Ecosystem Growth**
- Community plugin contributions
- Plugin certification program
- Marketplace discovery improvements

**Enterprise Features**
- Team collaboration tools
- Org-level policy enforcement
- Advanced security controls

**IDE Integration**
- Enhanced VS Code extension
- JetBrains IDE support
- Emacs/Vim integrations

### Community Contribution Areas

**High-Impact Contributions:**
- New plugins for common workflows
- Additional review agents for specialized domains
- Language-specific tooling (beyond Python/TypeScript)
- Documentation improvements and examples
- Bug fixes and performance optimizations

**Getting Started Contributing:**
1. Check [existing issues](https://github.com/anthropics/claude-code/issues)
2. Review plugin examples in `/plugins`
3. Read [official documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
4. Join [Claude Developers Discord](https://anthropic.com/discord)
5. Use `/bug` command for reporting issues

## Key Conventions

### File Naming
- **Commands**: Lowercase with hyphens (e.g., `commit-push-pr.md`)
- **Agents**: Lowercase with hyphens (e.g., `code-reviewer.md`)
- **Configs**: Standard naming (e.g., `plugin.json`, `marketplace.json`)

### Code Organization
- **Plugins**: Self-contained in `plugins/` with standard structure
- **Scripts**: TypeScript utilities in `scripts/`
- **Examples**: Reference implementations in `examples/`
- **Workflows**: GitHub Actions in `.github/workflows/`

### Documentation
- **README.md**: Getting started and overview
- **CHANGELOG.md**: Comprehensive version history
- **Plugin READMEs**: Detailed usage for each plugin
- **CLAUDE.md** (this file): Development guidelines and repository overview

### Security
- **Report vulnerabilities**: Via [HackerOne](https://hackerone.com/anthropic)
- **Never commit secrets**: Use `.gitignore` for sensitive files
- **Security hooks**: PreToolUse hooks warn about unsafe patterns
- **Sandbox mode**: Use for untrusted code execution

## Data & Privacy

**Data Collection:**
- Usage data (code acceptance/rejection)
- Conversation data for feedback
- `/bug` command submissions

**Data Usage:**
- See [data usage policies](https://docs.anthropic.com/en/docs/claude-code/data-usage)
- **Not used for model training** per explicit policy
- Limited retention periods for sensitive information
- Restricted access to user session data

**Privacy Controls:**
- `.gitignore` respected (except for command discovery as of v2.0.28)
- Local processing where possible
- Enterprise controls for MCP servers
- OAuth for secure authentication

## Resources

**Official Documentation:**
- Overview: https://docs.anthropic.com/en/docs/claude-code/overview
- Plugins: https://docs.claude.com/en/docs/claude-code/plugins
- Agent SDK: https://docs.claude.com/en/api/agent-sdk/overview
- Migration Guide: https://docs.claude.com/en/docs/claude-code/sdk/migration-guide

**Community:**
- Discord: https://anthropic.com/discord
- GitHub Issues: https://github.com/anthropics/claude-code/issues
- NPM Package: https://www.npmjs.com/package/@anthropic-ai/claude-code

**Legal:**
- Commercial Terms: https://www.anthropic.com/legal/commercial-terms
- Privacy Policy: https://www.anthropic.com/legal/privacy
- Security: SECURITY.md (HackerOne reporting)

## Quick Reference

### Common Commands
```bash
# Installation
npm install -g @anthropic-ai/claude-code

# Launch
claude

# Within Claude Code
/help                 # Get help
/plugin install       # Install plugins
/code-review         # Review current PR
/commit-push-pr      # Complete git workflow
/feature-dev         # Guided feature development
/bug                 # Report bugs
/config              # Configure settings
/model               # Select AI model
/doctor              # Diagnostics
```

### Development Workflow
1. Create feature branch
2. Make changes
3. Run `/code-review` for automated review
4. Use `/commit-push-pr` for git workflow
5. Merge after human review

### Plugin Development
1. Create plugin structure with `.claude-plugin/plugin.json`
2. Add commands in `commands/` and/or agents in `agents/`
3. Document in README.md
4. Validate with `/plugin validate`
5. Add to marketplace or distribute independently

---

**Last Updated:** 2025-11-16
**Version:** 2.0.28
**Maintained By:** Anthropic PBC

This file serves as the central reference for understanding and contributing to the Claude Code repository. Keep it updated as the project evolves.

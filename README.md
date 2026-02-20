[![npm version](https://img.shields.io/npm/v/claude-code-templates.svg)](https://www.npmjs.com/package/claude-code-templates)
[![npm downloads](https://img.shields.io/npm/dt/claude-code-templates.svg)](https://www.npmjs.com/package/claude-code-templates)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Sponsored by Z.AI](https://img.shields.io/badge/Sponsored%20by-Z.AI-2563eb?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGF0aCBkPSJNMTIgMkwyIDIySDIyTDEyIDJaIiBmaWxsPSJ3aGl0ZSIvPgo8L3N2Zz4+)](https://z.ai/subscribe?ic=8JVLJQFSKB&utm_source=github&utm_medium=badge&utm_campaign=readme)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=flat&logo=buy-me-a-coffee)](https://buymeacoffee.com/daniavila)
[![GitHub stars](https://img.shields.io/github/stars/davila7/claude-code-templates.svg?style=social&label=Star)](https://github.com/davila7/claude-code-templates)

<p align="center">
  <a href="https://trendshift.io/repositories/15113" target="_blank">
    <img src="https://trendshift.io/api/badge/repositories/15113" alt="davila7%2Fclaude-code-templates | Trendshift" style="width: 200px; height: 40px;" width="125" height="40"/>
  </a>
  <br />
  <br />
  <a href="https://vercel.com/oss">
  <img alt="Vercel OSS Program" src="https://vercel.com/oss/program-badge.svg" />
  </a>
</p>

---

<div align="center">
  <h3>Partnership</h3>
  <p>
    <strong>This project is sponsored by <a href="https://z.ai" target="_blank">Z.AI</a></strong><br/>
    Supporting Claude Code Templates with the <strong>GLM CODING PLAN</strong>
  </p>
  <p>
    <a href="https://z.ai/subscribe?ic=8JVLJQFSKB&utm_source=github&utm_medium=readme&utm_campaign=partnership" target="_blank">
      <img src="https://img.shields.io/badge/Get%2010%25%20OFF-GLM%20Coding%20Plan-2563eb?style=for-the-badge" alt="GLM Coding Plan" />
    </a>
  </p>
  <p>
    <em>Top-tier coding performance powered by GLM-4.6 - Starting at $3/month</em><br/>
    <em>Seamlessly integrates with Claude Code, Cursor, Cline & 10+ AI coding tools</em>
  </p>
  <p>
    <code>npx claude-code-templates@latest --setting partnerships/glm-coding-plan --yes</code>
  </p>
</div>

---

# Claude Code Marketplace ([aitmpl.com](https://aitmpl.com))

**The largest open-source marketplace of plugins for Anthropic's Claude Code.** Browse and install from **1,500+ components** — AI agents, slash commands, MCP integrations, automation hooks, skills, and settings — all with a single `npx` command.

> **[Browse the Marketplace](https://aitmpl.com)** | **[Read the Docs](https://docs.aitmpl.com)**

<img width="1049" height="855" alt="Claude Code Marketplace" src="https://github.com/user-attachments/assets/e3617410-9b1c-4731-87b7-a3858800b737" />

## Quick Start

```bash
# Interactive marketplace browser
npx claude-code-templates@latest

# Install a full development stack in one command
npx claude-code-templates@latest \
  --agent development-team/frontend-developer \
  --command testing/generate-tests \
  --mcp devtools/github-integration \
  --yes
```

## Marketplace Catalog

The marketplace organizes **1,500+ plugins** across six component types:

| Type | Count | Description | Install Flag |
|------|-------|-------------|--------------|
| **Agents** | 163 | AI specialists with domain expertise | `--agent` |
| **Commands** | 216 | Custom slash commands for workflows | `--command` |
| **Skills** | 1,032 | Reusable capabilities and knowledge bases | `--skill` |
| **Settings** | 61 | Claude Code configuration presets | `--setting` |
| **MCPs** | 59 | External service integrations (Model Context Protocol) | `--mcp` |
| **Hooks** | 40 | Automation triggers for development events | `--hook` |

### Agents — AI Specialists

163 domain-expert agents organized across 25 categories:

| Category | Agents | Highlights |
|----------|--------|------------|
| **Development Team** | frontend-developer, fullstack-developer, backend-architect, ios-developer, mobile-developer, ui-ux-designer, cli-ui-designer | Core development roles |
| **Security** | security-auditor, penetration-tester, compliance-specialist, incident-responder, api-security-audit | Security & compliance |
| **DevOps & Infrastructure** | devops-engineer, cloud-architect, terraform-specialist, kubernetes-specialist, network-engineer, monitoring-specialist | Infrastructure automation |
| **Data & AI** | ai-engineer, ml-engineer, nlp-engineer, data-scientist, data-engineer, computer-vision-engineer, mlops-engineer | Machine learning & data |
| **Database** | database-architect, database-optimizer, neon-expert, supabase-schema-architect, nosql-specialist | Database design & optimization |
| **Programming Languages** | typescript-pro, golang-pro, cpp-pro, c-pro, and more | Language-specific experts |
| **Business & Marketing** | product-strategist, business-analyst, legal-advisor, content-marketer, sales-automator | Business operations |
| **Deep Research Team** | academic-researcher, competitive-intelligence-analyst, fact-checker, data-analyst, report-generator | Research workflows |
| **Game Development** | Game engine specialists and design agents | Game dev workflows |
| **Blockchain & Web3** | smart-contract-auditor, smart-contract-specialist, web3-integration-specialist | Web3 development |

```bash
# Install an agent
npx claude-code-templates@latest --agent security/security-auditor --yes

# Install multiple agents
npx claude-code-templates@latest --agent development-team/frontend-developer,data-ai/ml-engineer --yes
```

### Commands — Slash Commands

216 custom commands across 20 categories:

| Category | Examples |
|----------|----------|
| **Testing** | `/generate-tests`, `/e2e-setup`, `/test-coverage`, `/setup-visual-testing`, `/test-quality-analyzer` |
| **Performance** | `/optimize-bundle`, `/performance-audit`, `/add-caching`, `/reduce-bundle-size`, `/add-lazy-loading` |
| **Security** | `/security-audit`, `/vulnerability-scan`, `/dependency-audit`, `/code-security-review` |
| **Deployment** | `/setup-ci-cd-pipeline`, `/docker-compose-setup`, `/kubernetes-deploy`, `/monitoring-setup` |
| **Documentation** | `/generate-api-docs`, `/update-docs`, `/create-user-guide`, `/setup-docusaurus` |
| **Git Workflow** | `/feature`, `/release`, `/hotfix`, `/finish`, `/flow-status` |
| **Database** | Supabase backup, migration, schema sync, performance optimizer |
| **Project Management** | `/sprint-planning`, `/create-roadmap`, `/task-breakdown`, `/estimate-project` |
| **Next.js & Vercel** | `/nextjs-scaffold`, `/nextjs-component-generator`, `/vercel-deploy-optimize` |

```bash
# Install a command
npx claude-code-templates@latest --command testing/generate-tests --yes

# Install a whole category
npx claude-code-templates@latest --command performance/optimize-bundle --command performance/add-caching --yes
```

### MCPs — External Integrations

59 Model Context Protocol integrations across 11 categories:

| Category | Integrations |
|----------|-------------|
| **Database** | PostgreSQL, MySQL, Supabase, MongoDB |
| **Browser Automation** | Playwright, BrowserMCP, browser-use |
| **DevTools** | GitHub, Docker, Vercel |
| **Productivity** | Notion, Linear |
| **Filesystem** | Local filesystem access |
| **Web** | Web scraping, API integrations |
| **Audio** | Audio processing tools |
| **Deep Research** | Research and analysis tools |
| **Marketing** | Marketing automation integrations |

```bash
# Install an MCP integration
npx claude-code-templates@latest --mcp database/postgresql-integration --yes
```

### Hooks — Automation Triggers

40 automation hooks for development event handling:

| Category | Hooks |
|----------|-------|
| **Notifications** | Discord, Slack, Telegram (simple, detailed, and error-specific variants) |
| **Git** | conventional-commits, prevent-direct-push, validate-branch-name |
| **Git Workflow** | auto-git-add, smart-commit |
| **Development Tools** | lint-on-save, smart-formatting, change-tracker, command-logger |
| **Automation** | build-on-change, dependency-checker, deployment-health-monitor, vercel-auto-deploy |
| **Security** | Pre-tool and post-tool security hooks |
| **Performance** | performance-budget-guard |
| **Testing** | Automated test runners |

```bash
# Install a hook
npx claude-code-templates@latest --hook git/conventional-commits --yes
```

### Skills — Reusable Capabilities

1,032 skills across 10 categories including scientific research, document processing, database operations, media handling, and more.

```bash
# Install a skill
npx claude-code-templates@latest --skill development/code-review --yes
```

### Settings — Configuration Presets

61 settings across 12 categories for fine-tuning Claude Code behavior:

| Category | Examples |
|----------|----------|
| **Statusline** | context-monitor, git-branch-statusline, time-statusline |
| **Permissions** | read-only-mode, deny-sensitive-files, allow-git-operations |
| **Performance** | mcp-timeouts, bash-timeouts |
| **Model** | Model configuration presets |
| **API** | API-related settings |
| **Telemetry** | Telemetry configuration |

```bash
# Install a setting
npx claude-code-templates@latest --setting statusline/context-monitor --yes
```

## Plugin Bundles

Pre-configured plugin bundles combine agents, commands, MCPs, and settings into ready-to-use stacks. Defined in `.claude-plugin/marketplace.json`:

| Bundle | What's Included |
|--------|----------------|
| **git-workflow** | Git Flow manager agent + feature/release/hotfix commands |
| **supabase-toolkit** | Data engineers + Supabase commands + PostgreSQL/MySQL MCPs |
| **nextjs-vercel-pro** | Frontend/fullstack agents + Next.js commands + Vercel MCP |
| **testing-suite** | QA agents + test generation commands + Playwright MCP |
| **security-pro** | Security auditor/pentester agents + audit commands |
| **ai-ml-toolkit** | AI/ML/NLP/CV/MLOps engineer agents |
| **devops-automation** | DevOps agents + CI/CD commands + GitHub/Docker MCPs |
| **documentation-generator** | Technical writer agents + doc generation commands |
| **performance-optimizer** | Performance engineers + profiling commands |
| **project-management-suite** | Business analysts + sprint/roadmap commands + Notion/Linear MCPs |

## Built-in Tools

Beyond the plugin catalog, the CLI includes development utilities:

### Analytics Dashboard
Real-time monitoring of Claude Code sessions with WebSocket updates, performance metrics, and export capabilities.
```bash
npx claude-code-templates@latest --analytics
```

### Conversation Monitor
Mobile-optimized interface to view Claude responses in real-time. Supports secure remote access via Cloudflare Tunnel.
```bash
npx claude-code-templates@latest --chats
npx claude-code-templates@latest --chats --tunnel   # remote access
```

### Health Check
Comprehensive diagnostics to verify Claude Code setup, configuration, and installed plugins.
```bash
npx claude-code-templates@latest --health-check
```

### Plugin Dashboard
Visual interface to browse marketplaces, view installed plugins, and manage permissions.
```bash
npx claude-code-templates@latest --plugins
```

### Skills Manager
Dashboard to explore and manage installed Claude Code skills.
```bash
npx claude-code-templates@latest --skills-manager
```

## Architecture

```
claude-code-templates/
├── cli-tool/                     # CLI application
│   ├── bin/                      # Entry point (create-claude-config.js)
│   ├── src/                      # Core logic
│   └── components/               # Plugin marketplace catalog
│       ├── agents/               # 163 AI specialists (25 categories)
│       ├── commands/             # 216 slash commands (20 categories)
│       ├── skills/               # 1,032 reusable capabilities (10 categories)
│       ├── settings/             # 61 configuration presets (12 categories)
│       ├── mcps/                 # 59 MCP integrations (11 categories)
│       └── hooks/                # 40 automation triggers (9 categories)
├── .claude-plugin/               # Plugin bundle definitions
│   └── marketplace.json          # Pre-configured plugin bundles
├── api/                          # Vercel Serverless Functions
│   ├── track-download-supabase/  # Download analytics
│   ├── discord/                  # Discord bot integration
│   └── claude-code-check/        # Release monitoring
├── docs/                         # Web interface (aitmpl.com)
├── database/                     # Database schemas
├── scripts/                      # Build and generation scripts
└── docu/                         # Documentation site (docs.aitmpl.com)
```

## How Plugins Work

### Component Format

**Agents** are Markdown files with YAML frontmatter defining the specialist's name, description, available tools, and model:

```markdown
---
name: security-auditor
description: Security specialist for code auditing and vulnerability detection.
tools: Read, Bash, Grep, Glob, Edit, Write
model: sonnet
---

You are a security auditing specialist...
```

**Commands** are Markdown files that define slash command behavior and instructions.

**MCPs** are JSON files specifying Model Context Protocol server configurations:

```json
{
  "mcpServers": {
    "postgresql": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "..."]
    }
  }
}
```

**Hooks** are JSON configurations that define automation triggers with pre-tool and post-tool event handlers.

**Settings** are JSON files containing Claude Code configuration overrides.

**Skills** are Markdown files providing domain knowledge and reusable capabilities.

### Installation Flow

1. User runs `npx claude-code-templates@latest --agent <name>`
2. CLI fetches the component from the catalog
3. Component is installed into the project's `.claude/` directory
4. Download is tracked via the Supabase analytics API
5. Claude Code picks up the new configuration automatically

## Development

### Prerequisites
- Node.js 14.0.0+
- npm

### Local Setup
```bash
git clone https://github.com/davila7/claude-code-templates.git
cd claude-code-templates
npm install
npm link   # makes `cct` command available locally
```

### Adding a New Plugin

1. Create the component file in the appropriate `cli-tool/components/<type>/<category>/` directory
2. Follow the naming convention: `kebab-case.md` for agents/commands/skills, `.json` for MCPs/hooks/settings
3. Run `python scripts/generate_components_json.py` to update the catalog
4. Test installation: `npx . --agent <category>/<name> --yes`
5. Submit a PR

### Running Tests
```bash
npm test                    # All tests
cd api && npm test          # API endpoint tests
node --check cli-tool/src/index.js  # Syntax check
```

## API Infrastructure

The marketplace is backed by Vercel Serverless Functions:

| Endpoint | Purpose |
|----------|---------|
| `/api/track-download-supabase` | Component download analytics |
| `/api/discord/interactions` | Discord bot (`/search`, `/info`, `/install`, `/popular`) |
| `/api/claude-code-check` | Claude Code release monitoring (cron every 4h) |

## Contributing

We welcome contributions of new plugins, improvements to existing ones, and bug fixes.

1. **[Browse the marketplace](https://aitmpl.com)** to see what exists
2. Read the [Contributing Guide](CONTRIBUTING.md)
3. Read the [Code of Conduct](CODE_OF_CONDUCT.md)
4. Submit a PR with your plugin

## Attribution

This collection includes components from multiple sources:

**Scientific Skills:**
- **[K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills)** by K-Dense Inc. - MIT License (139 scientific skills for biology, chemistry, medicine, and computational research)

**Official Anthropic:**
- **[anthropics/skills](https://github.com/anthropics/skills)** - Official Anthropic skills (21 skills)
- **[anthropics/claude-code](https://github.com/anthropics/claude-code)** - Development guides and examples (10 skills)

**Community Skills & Agents:**
- **[obra/superpowers](https://github.com/obra/superpowers)** by Jesse Obra - MIT License (14 workflow skills)
- **[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)** by Alireza Rezvani - MIT License (36 professional role skills)
- **[wshobson/agents](https://github.com/wshobson/agents)** by wshobson - MIT License (48 agents)
- **NerdyChefsAI Skills** - Community contribution - MIT License (specialized enterprise skills)

**Commands & Tools:**
- **[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** by hesreallyhim - CC0 1.0 Universal (21 commands)
- **[awesome-claude-skills](https://github.com/mehdi-lamrani/awesome-claude-skills)** - Apache 2.0 (community skills)
- **move-code-quality-skill** - MIT License
- **cocoindex-claude** - Apache 2.0

Each resource retains its **original license and attribution** as defined by its respective authors.

## License

MIT License - see [LICENSE](LICENSE).

## Links

- **Marketplace**: [aitmpl.com](https://aitmpl.com)
- **Documentation**: [docs.aitmpl.com](https://docs.aitmpl.com)
- **Community**: [GitHub Discussions](https://github.com/davila7/claude-code-templates/discussions)
- **Issues**: [GitHub Issues](https://github.com/davila7/claude-code-templates/issues)

## Stargazers over time
[![Stargazers over time](https://starchart.cc/davila7/claude-code-templates.svg?variant=adaptive)](https://starchart.cc/davila7/claude-code-templates)

---

**Found this useful? Give us a star to support the project!**

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&slug=daniavila&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/daniavila)

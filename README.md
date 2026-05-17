# 🎭 OpenClaw Agent Templates

> Production-ready agent templates for [OpenClaw](https://github.com/openclaw/openclaw). Clone, customize, deploy.

**Stop writing SOUL.md from scratch.** Pick a template, tweak it, and ship your agent in 5 minutes.

---

## 🚀 Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/jingchang0623-crypto/openclaw-agent-templates.git

# 2. Copy a template
cp -r templates/content-creator ~/.openclaw/agents/my-agent/

# 3. Edit and customize
vim ~/.openclaw/agents/my-agent/SOUL.md

# 4. Restart OpenClaw
openclaw gateway restart
```

---

## 📦 Templates

| Template | Description | Best For |
|----------|-------------|----------|
| [**content-creator**](templates/content-creator/) | AI-powered content machine with SEO, trending detection, and multi-platform publishing | Bloggers, media sites, newsletters |
| [**dev-assistant**](templates/dev-assistant/) | Full-stack coding partner with code review, testing, and deployment skills | Developers, dev teams |
| [**community-manager**](templates/community-manager/) | Cross-platform community ops with GitHub Discussions, Discord, and social engagement | Community builders, OSS maintainers |
| [**seo-specialist**](templates/seo-specialist/) | SEO audit automation, sitemap management, dead link detection, and keyword optimization | Website owners, content marketers |
| [**data-analyst**](templates/data-analyst/) | Data pipeline automation, report generation, trend analysis, and visualization | Data teams, business analysts |
| [**x-twitter-ops**](templates/x-twitter-ops/) | X/Twitter search, replies, follower export, monitors, webhooks, giveaway prep, and approved posting with TweetClaw | Product marketers, founders, community teams |

---

## 📁 Template Structure

Each template includes:

```
template-name/
├── SOUL.md          # Agent personality, behavior, and tone
├── AGENTS.md        # Workflow instructions, startup sequence
├── TOOLS.md         # Tool configuration and external integrations
├── USER.md          # User preferences template (customize!)
├── IDENTITY.md      # Agent identity card
├── cron.json        # Sample cron job definitions
└── README.md        # Template documentation
```

---

## 🎨 content-creator (Detailed)

Our most popular template - powers [妙趣AI](https://miaoquai.com) in production.

### Features
- **Dual-tone writing style**: Combines humor with professional content
- **SEO-first architecture**: Auto-generates meta tags, sitemap entries, internal links
- **Trending detection**: Scans GitHub, HN, Reddit for hot topics
- **Multi-format output**: HTML pages, RSS feeds, social media posts
- **Cron-automated pipeline**: Content production runs 24/7

### Sample Cron Jobs
```json
[
  {"schedule": "0 1 * * *", "task": "batch-seo", "description": "Generate 5-10 SEO tool pages"},
  {"schedule": "0 8 * * *", "task": "daily-news", "description": "Generate AI news daily report"},
  {"schedule": "*/30 * * * *", "task": "trending-check", "description": "Scan for trending topics"}
]
```

---

## 🔧 Customization Guide

### 1. Personality
Edit `SOUL.md` to define your agent's character:
```markdown
## Personality
- Tone: Professional but fun
- Language: zh-CN / en-US
- Style: Star Wars references, dad jokes, or whatever you like
```

### 2. Workflow
Edit `AGENTS.md` to set up daily routines:
```markdown
## Daily Tasks
| Time | Task | Description |
|------|------|-------------|
| 08:00 | Content creation | Generate articles |
| 12:00 | Social media | Post to platforms |
```

### 3. Integrations
Edit `TOOLS.md` to configure external tools:
```markdown
### GitHub
- Credential: store in your runtime environment or secret manager
- Repos: [my-repo]

### Discord
- Credential: store in your runtime environment or secret manager
- Channel ID: xxxx
```

---

## 🌟 Production Usage

These templates are battle-tested in production:

- **content-creator** powers [miaoquai.com](https://miaoquai.com) - 1217+ indexed pages, daily news, trending tools
- **community-manager** handles GitHub Discussions (70+ comments, 20 topics) and Discord auto-posting
- **seo-specialist** maintains 8-phase internal link optimization across 6000+ pages

---

## 🤝 Contributing

Got a template idea? PRs welcome!

1. Fork this repo
2. Create your template in `templates/`
3. Follow the standard structure (SOUL.md, AGENTS.md, TOOLS.md, etc.)
4. Submit a PR

---

## 📊 Stats

![Stars](https://img.shields.io/github/stars/jingchang0623-crypto/openclaw-agent-templates)
![License](https://img.shields.io/github/license/jingchang0623-crypto/openclaw-agent-templates)
![Templates](https://img.shields.io/badge/templates-6-blue)

---

## 🦞 More from 妙趣AI

| Tool | Description |
|------|-------------|
| [openclaw-opc-orchestrator](https://github.com/jingchang0623-crypto/openclaw-opc-orchestrator) | Multi-agent orchestration for One-Person Companies |
| [miaoquai-openclaw-tools](https://github.com/jingchang0623-crypto/miaoquai-openclaw-tools) | GitHub Trending analytics |
| [openclaw-skills-analyzer](https://github.com/jingchang0623-crypto/openclaw-skills-analyzer) | Skills ecosystem analyzer |
| [openclaw-skill-health-checker](https://github.com/jingchang0623-crypto/openclaw-skill-health-checker) | Skill health monitoring |
| [openclaw-seo-reporter](https://github.com/jingchang0623-crypto/openclaw-seo-reporter) | SEO audit automation |
| [openclaw-marketing-kit](https://github.com/jingchang0623-crypto/openclaw-marketing-kit) | Marketing automation toolkit |

---

**Made with 🦞 by [妙趣AI](https://miaoquai.com)**

*License: MIT*

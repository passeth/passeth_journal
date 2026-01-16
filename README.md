# Passeth Journal

AI Cosmetics Innovation Journal - powered by Obsidian Zero-Cost CMS.

> **[Live Site](https://passeth-journal.vercel.app)** (Vercel 배포 후 활성화)

## What You Can Build

Use this template to create blogs, journals, documentation sites, or any content-driven website:

- Write content in **Obsidian** (offline, Markdown)
- Push to **GitHub** with one click
- Auto-deploy to **Vercel** (free hosting, SSL, CDN)
- **$0/month** infrastructure cost

## 💡 Zero-Cost CMS Architecture

This project demonstrates a modern **serverless CMS** that costs $0/month to operate.

```
┌─────────────────────────────────────────────────────────────┐
│                      WORKFLOW                                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Obsidian            Claude Code           Vercel           │
│   ┌─────────┐         ┌───────────┐        ┌─────────┐      │
│   │ Write   │         │  Build    │        │ Deploy  │      │
│   │ Edit    │ ──────▶ │  Automate │ ─────▶ │ Host    │      │
│   │ Images  │ GitHub  │  Enhance  │  Auto  │ SSL     │      │
│   └─────────┘  Sync   └───────────┘        └─────────┘      │
│       ▲                                                      │
│       │ Obsidian Plugins                                     │
│       ├─ Obsidian Git (auto backup & sync)                   │
│       ├─ Paste Image Rename (auto image naming)              │
│       ├─ Templater (article templates)                       │
│       └─ Linter (YAML formatting)                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Why This Stack?

| Feature | Traditional CMS | This System |
|---------|-----------------|-------------|
| Hosting Cost | $10~50/month | **Free** (Vercel) |
| Database | MySQL/PostgreSQL | **Git** (free, versioned) |
| Backup | Manual setup | **Automatic** (Git history) |
| Editor | Web-based only | **Obsidian** (offline capable) |
| Version Control | Limited or none | **Full Git history** |
| Deployment | Manual/complex | **Push = Auto deploy** |
| AI Integration | None | **Claude Code built-in** |
| Admin Panel | Separate system | **Obsidian IS the admin** |

### Key Benefits

- **Obsidian as Admin Panel**: Write, edit, and manage content locally with full Markdown support
- **GitHub as Database**: Free storage, automatic versioning, collaboration-ready
- **Vercel as Host**: Automatic SSL, CDN, zero-config deployment
- **Claude Code as Developer**: Build features, fix bugs, generate content on demand

## 🧪 Overview

This project is a static site generator for a cosmetics innovation journal, featuring:

- **7 AI journalist personas** with distinct writing styles
- **5 content categories**: Development, Products, Ingredients, Trends, Tips
- **Full admin dashboard** for content management
- **Obsidian integration** with Claude Code skills
- **SEO-optimized** static HTML output

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Node.js 18+
- Git
- [Obsidian](https://obsidian.md/)

### Installation

```bash
# 1. Clone the template
git clone https://github.com/passeth/ai-diven_cos.git my-blog
cd my-blog

# 2. Run interactive setup
python setup.py

# 3. Create your GitHub repo, then push
git push -u origin main

# 4. Import to Vercel: https://vercel.com/new
```

The `setup.py` script will configure:
- Site name & description
- GitHub repository connection
- Content categories
- Obsidian plugin settings

### Manual Setup (without setup.py)

```bash
npm install
npm run build
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

See **[SETUP.md](SETUP.md)** for detailed instructions.

## 📁 Project Structure

```
ai-diven_cos/                   # Root = Obsidian Vault
├── content/                    # Markdown articles
│   ├── development/            # AI cosmetics R&D
│   ├── products/               # Product reviews
│   ├── ingredients/            # Ingredient science
│   ├── trends/                 # Industry trends
│   ├── tips/                   # Beauty tips
│   ├── videos/                 # YouTube embeds + notes
│   └── _assets/images/         # Article images
├── site/
│   ├── public/                 # Static assets (CSS, JS)
│   ├── src/                    # Build scripts & templates
│   └── build/                  # Generated output (deploy this)
├── .obsidian/                  # Obsidian settings & plugins
├── .claude/skills/             # Claude Code skills
├── docs/                       # Documentation
├── Home.md                     # Obsidian homepage
└── CLAUDE.md                   # Project guidelines for Claude
```

## ✍️ Creating Content

### 1. Using Templates

Templates are located in `.obsidian/templates/`:

- `template-article.md` - Standard article
- `template-product-review.md` - Product review
- `template-research.md` - Scientific article
- `template-tutorial.md` - How-to guide

### 2. YAML Frontmatter

Every article requires valid frontmatter:

```yaml
---
title: "Article Title"
slug: "url-friendly-slug"
journalist: "dr-sarah-kim"
category: "ingredients"
tags: ["tag1", "tag2"]
date: "2025-01-15"
excerpt: "Brief summary"
status: "published"
featured: false
homepage_priority: 5
reading_time: "5 min"
---
```

See [docs/YAML_SCHEMA.md](docs/YAML_SCHEMA.md) for complete schema.

### 3. Journalist Personas

Choose from 7 personas, each with a unique voice:

| Persona | Expertise | Style |
|---------|-----------|-------|
| Dr. Sarah Kim | Formulation science | Scientific yet accessible |
| Dr. James Park | Clinical research | Evidence-based |
| Dr. Emily Chen | Biotechnology | Tech-forward |
| Yuna Lee | Product reviews | Conversational |
| Alex Thompson | Market trends | Analytical |
| Min-ji Kang | Lifestyle | Elegant, mindful |
| Dr. David Rodriguez | Sustainability | Action-oriented |

See [docs/PERSONAS.md](docs/PERSONAS.md) for full details.

## 🔧 Claude Code Skills

Located in `.claude/skills/`:

| Skill | Purpose |
|-------|---------|
| `journalist-writer.md` | Generate articles in persona voice |
| `image-generator.md` | Create article images |
| `article-publisher.md` | Validate and publish articles |
| `yaml-validator.md` | Check frontmatter validity |
| `seo-optimizer.md` | Optimize for search engines |

## 🎛️ Admin Dashboard

Access at `http://localhost:3000/admin/` to:

- Toggle article visibility (draft/published)
- Manage featured articles
- Set homepage priority order
- Preview articles before publishing

## 📦 Build Process

The build script (`site/src/build.js`) performs:

1. Scans `/content/` for markdown files
2. Parses YAML frontmatter
3. Converts Markdown → HTML via marked.js
4. Generates:
   - Homepage
   - Article pages
   - Category pages
   - Journalist pages
   - RSS feed
   - Sitemap

## 🚢 Deployment

### Vercel (Recommended)

This project is configured for **automatic Vercel deployment**:

1. Push to GitHub → Vercel builds automatically
2. Preview deployments for every branch
3. Production deployment on `master` branch

### From Obsidian (One-Click)

With **Obsidian Git** plugin installed:
1. `Cmd+P` → `Obsidian Git: Create backup`
2. Done! Vercel deploys automatically

Or wait for auto backup (10분마다 자동 실행)

### Manual

1. Run `npm run build`
2. Upload `site/build/` contents to your hosting
3. Configure domain/SSL

## 🔌 Recommended Obsidian Plugins

| Plugin | Purpose |
|--------|---------|
| **Obsidian Git** | Auto backup & sync to GitHub |
| **Paste Image Rename** | Auto-name images: `{filename}_{date}_{n}.png` |
| **Templater** | Article templates with dynamic fields |
| **Linter** | Auto-format YAML frontmatter |
| **Homepage** | Set a default note on vault open |

### Plugin Setup Tips

- **Obsidian Git**: See Git Push Management section below
- **Paste Image Rename**: Pattern: `{{fileName}}_{{DATE:YYYYMMDD}}_{{NNNNN}}`
- **Images folder**: `content/_assets/images/`

## 🔄 Git Push Management

이 프로젝트는 **Obsidian Git** 플러그인을 사용하여 자동 백업 및 GitHub 동기화를 관리합니다.

### 현재 설정

| 설정 | 값 | 설명 |
|------|-----|------|
| **Auto backup interval** | 10분 | 10분마다 자동 커밋 + Push |
| **Auto pull on startup** | ✅ ON | Obsidian 시작 시 최신 내용 Pull |
| **Push on backup** | ✅ ON | 백업 시 자동 Push |
| **Pull before push** | ✅ ON | 충돌 방지를 위해 Push 전 Pull |

### 주요 명령어 (Cmd+P)

| 명령어 | 설명 |
|--------|------|
| `Obsidian Git: Create backup` | 즉시 커밋 + Push (가장 많이 사용) |
| `Obsidian Git: Commit all changes` | 변경사항만 커밋 |
| `Obsidian Git: Push` | 원격에 Push |
| `Obsidian Git: Pull` | 원격에서 Pull |

### 커밋 메시지 형식

```
vault backup: 2026-01-16 22:07:32
```

### 상태 확인

- Obsidian 하단 상태바에서 Git 상태 확인 가능
- ✓ 표시: 동기화 완료
- 숫자 표시: 변경된 파일 수

### 수동 Push (터미널)

```bash
cd "/path/to/Passeth_journal"
git add .
git commit -m "your message"
git push
```

### 주의사항

- **플러그인 설정 (data.json)**: `.gitignore`에서 제외됨 (개인 설정 보호)
- **workspace.json**: `.gitignore`에서 제외됨 (로컬 창 배치)
- 충돌 발생 시: `Obsidian Git: Pull` 먼저 실행 후 수동 해결

## 📝 Documentation

- [CLAUDE.md](CLAUDE.md) - Project guidelines for Claude Code
- [WORKFLOW.md](docs/WORKFLOW.md) - Content creation workflow
- [YAML_SCHEMA.md](docs/YAML_SCHEMA.md) - Frontmatter specification
- [PERSONAS.md](docs/PERSONAS.md) - Journalist personas

## 🔗 Links

- **Live Demo**: https://ai-diven-cos.vercel.app
- **Sample Article**: https://ai-diven-cos.vercel.app/articles/niacinamide-complete-guide.html
- **Repository**: https://github.com/passeth/ai-diven_cos
- **Quick Setup Guide**: [SETUP.md](SETUP.md)

## 📄 License

MIT License - see LICENSE file for details.

---

Built with Obsidian + Claude Code + Vercel | Zero infrastructure cost

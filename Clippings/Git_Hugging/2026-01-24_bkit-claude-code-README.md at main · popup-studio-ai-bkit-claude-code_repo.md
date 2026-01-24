---
title: "bkit-claude-code/README.md at main · popup-studio-ai/bkit-claude-code"
created: 2026-01-24T12:38:39+09:00
tags:
  - "클리핑/Repository"
  - "개발/오픈소스"
source_url: "https://github.com/popup-studio-ai/bkit-claude-code/blob/main/README.md"
category:
  - "AI_Tools"
---
## Repository Info

> **Repository:** [bkit-claude-code/README.md at main · popup-studio-ai/bkit-claude-code](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/README.md)
> **Author:** popup-kay, claude

---

## 1. Executive Summary

> [!summary]+ Executive Summary
> ### 1) 프로젝트 소개
> bkit은 Claude Code와 Gemini CLI를 지원하는 AI 코딩 어시스턴트 플러그인으로, PDCA(Plan-Do-Check-Act) 방법론을 통해 구조화된 개발 워크플로우와 자동 문서화를 제공하여 AI-네이티브 개발을 가능하게 합니다.
> 
> ### 2) 주요 기능
> 1. **PDCA 방법론**: 개발 과정을 Plan(계획), Do(실행), Check(검토), Act(개선) 단계로 구조화하여 자동 문서 생성을 지원합니다. 이를 통해 개발자가 체계적인 접근을 유지하며 효율성을 높일 수 있습니다.
> 
> 2. **Evaluator-Optimizer 패턴**: Anthropic의 에이전트 아키텍처를 기반으로 자동 반복 사이클을 실행하여 코드의 갭을 분석하고 최적화합니다. 이 패턴은 개발 중 발생하는 오류를 자동으로 수정하는 데 유용합니다.
> 
> 3. **9단계 개발 파이프라인**: 스키마 설계부터 배포까지 9단계의 체계적인 개발 과정을 안내합니다. 각 단계에서 AI가 적절한 도구와 템플릿을 제안하여 개발 속도를 가속화합니다.
> 
> 4. **3단계 프로젝트 레벨**: Starter(정적 사이트), Dynamic(풀스택), Enterprise(마이크로서비스) 레벨로 프로젝트를 분류하여 적합한 스택을 추천합니다. 초보자부터 전문가까지 맞춤형 개발 환경을 제공합니다.
> 
> 5. **다국어 지원 및 20개 명령어**: 영어, 한국어 등 8개 언어를 지원하며, 20개의 슬래시 명령어를 통해 공통 개발 작업을 자동화합니다. 이는 글로벌 개발자와의 협업을 용이하게 합니다.
> 
> ### 3) 기술 스택 및 의존성
> - **플랫폼**: Claude Code (Anthropic)와 Gemini CLI (Google) 듀얼 지원.
> - **언어 및 도구**: JavaScript/TypeScript 기반, Markdown/TOML 형식의 명령어, JSON 설정 파일.
> - **의존성**: Git, Obsidian (문서 시각화), Kubernetes/Terraform (Enterprise 레벨), Next.js/BaaS (Dynamic 레벨). 별도의 외부 라이브러리 설치 없이 플러그인 마켓플레이스를 통해 작동하며, Apache 2.0 라이선스 하에 오픈소스.
> 
> ### 4) 타겟 사용자 및 사용 사례
> - **타겟 사용자**: 초보 개발자(프로그래밍 미경험자 포함), 경험이 있는 개발자, 기업 개발팀. 특히 AI 코딩 도구(Claude Code, Gemini CLI) 사용자.
> - **사용 사례**: 정적 웹사이트 제작(Starter), 풀스택 앱 개발(Dynamic), 마이크로서비스 아키텍처 구축(Enterprise). PDCA를 활용한 프로젝트 관리, 자동 코드 최적화, 다국어 문서 생성.

---

## 2. What is This Tool

> [!info]+ 도구 상세 설명
> bkit은 소프트웨어 개발 과정에서 발생하는 혼란과 비효율성을 해결하기 위해 설계된 AI-네이티브 개발 키트입니다. 전통적인 개발 워크플로우는 계획 부족, 문서화 미흡, 반복적인 오류 수정으로 인해 지연이 잦지만, bkit은 PDCA 방법론을 AI 코딩 어시스턴트(Claude Code와 Gemini CLI)에 통합하여 체계적인 개발 사이클을 자동화합니다. 이를 통해 개발자는 창의적 작업에 집중할 수 있으며, 자동 문서 생성으로 유지보수성을 높입니다. 특히, AI의 강점인 패턴 인식과 최적화를 활용해 '추측 없는' 개발을 실현합니다.
> 
> bkit의 혁신성은 기존 AI 코딩 도구(예: GitHub Copilot나 기본 IDE 플러그인)와 비교해 PDCA와 Evaluator-Optimizer 패턴을 결합한 구조화된 접근에 있습니다. Copilot 같은 도구는 코드 제안을 중심으로 하지만, bkit은 9단계 개발 파이프라인(스키마 설계 → 배포)을 통해 전체 라이프사이클을 다루며, 11개의 전문 에이전트와 18개의 도메인 스킬로 맥락 인식형 지원을 제공합니다. 다국어 지원(8개 언어)과 듀얼 플랫폼 호환성(Claude Code + Gemini CLI)은 글로벌 협업을 촉진하며, 기존 솔루션의 단편적 지원을 넘어 AI-네이티브 원칙(자동화 우선, 문서=코드)을 구현합니다.
> 
> bkit의 핵심 작동 원리는 PDCA 사이클과 AI 에이전트 아키텍처입니다. Plan 단계에서 /bkit:pdca-plan 명령으로 기능 계획 문서를 생성하고, Do 단계에서 코드를 실행하며, Check 단계의 Evaluator가 갭 분석을 수행합니다. Act 단계에서는 Optimizer가 자동 수정 사이클을 돌려 최적화합니다. 기술적으로는 훅 시스템(PreToolUse/PostToolUse for Claude, BeforeTool/AfterTool for Gemini)을 통해 이벤트 트리거를 처리하며, JSON 설정(bkit.config.json)으로 사용자 정의를 허용합니다. 이는 Anthropic의 에이전트 패턴을 확장해 반복 학습 루프를 형성합니다.
> 
> 아키텍처는 모듈러로 설계되어 중앙 구성(bkit.config.json)을 중심으로 commands(20개 슬래시 명령), agents(11개 전문 AI), skills(18개 도메인 지식), hooks(이벤트 훅), scripts(26개 자동화 스크립트), templates(문서 템플릿)로 구성됩니다. 공유 디렉토리(lib, templates 등)를 통해 플랫폼 간 일관성을 유지하며, 우선순위(프로젝트 .claude/ > 사용자 ~/.claude/ > 플러그인 기본)로 사용자 커스터마이징을 지원합니다. bkit-system/은 철학(자동화 우선, 문서=코드)과 시나리오를 포함한 내부 참조로, Obsidian 그래프 뷰와 연동되어 컴포넌트 관계를 시각화합니다.
> 
> 주요 컴포넌트의 역할은 다음과 같습니다. Commands는 일상 작업 자동화(예: /bkit:init-dynamic으로 풀스택 프로젝트 초기화), Agents는 전문 태스크 처리(예: 코드 리뷰 에이전트), Skills는 도메인 지식 제공(예: 개발 파이프라인 스킬로 9단계 안내), Hooks와 Scripts는 이벤트 기반 실행(예: 도구 사용 후 자동 분석), Templates는 표준 문서 생성(예: PDCA 보고서)입니다. 이들 간 상호작용으로 Check-Act 반복 루프가 형성되어 개발 품질을 지속적으로 향상시킵니다. bkit은 Apache 2.0 라이선스로 오픈소스이며, CHANGELOG를 통해 업데이트를 관리합니다.

---

## 3. Usage Guide

> [!tip]+ 활용법 가이드
> ### 설치 단계
> bkit은 Claude Code와 Gemini CLI를 지원합니다. 추천 방법은 마켓플레이스 설치입니다.
> 
> #### Claude Code 설치 (추천)
> 1. 마켓플레이스 추가:
>    ```bash
>    /plugin marketplace add popup-studio-ai/bkit-claude-code
>    ```
> 2. 플러그인 설치:
>    ```bash
>    /plugin install bkit
>    ```
> 3. 자동 업데이트 설정 (선택): ~/.claude/settings.json에 추가
>    ```json
>    {
>      "plugins": {
>        "autoUpdate": true
>      }
>    }
>    ```
> 
> #### Gemini CLI 설치
> 1. 저장소 클론:
>    ```bash
>    git clone https://github.com/popup-studio-ai/bkit-claude-code.git ~/.gemini/extensions/bkit
>    ```
> 2. 설정 파일 수정: ~/.gemini/settings.json에 추가
>    ```json
>    {
>      "tools": {
>        "enableHooks": true
>      }
>    }
>    ```
> 3. Gemini CLI 재시작.
> 
> ### 기본 사용법
> bkit은 슬래시 명령으로 작동합니다. 프로젝트 초기화부터 시작하세요.
> 
> - **학습 시작**: `/bkit:learn-claude-code` - Claude Code 기본 사용법 안내.
> - **프로젝트 초기화 예시**: `/bkit:init-starter` - 정적 웹사이트 프로젝트 생성 (매개변수: 없음, 기본 템플릿 사용).
> - **PDCA 워크플로우 예시**: `/bkit:pdca-plan user-auth` - 'user-auth' 기능 계획 문서 생성 (필수 매개변수: {feature}, 예: 사용자 인증).
> - **분석 실행**: `/bkit:pdca-analyze` - 현재 코드 갭 분석 (매개변수: 없음).
> 
> 언어 설정: settings.json에 `"language": "korean"` 추가로 한국어 응답.
> 
> ### 고급 옵션 및 커스터마이징
> - **커스터마이징**: 플러그인 파일을 프로젝트 .claude/로 복사 후 수정 (예: skills/starter/SKILL.md 복사).
>   ```bash
>   mkdir -p .claude/skills/starter
>   cp ~/.claude/plugins/bkit/skills/starter/SKILL.md .claude/skills/starter/
>   ```
>   수정 후 git commit으로 버전 관리. 업데이트 시 커스텀 파일은 유지됨.
> - **고급 명령**: `/bkit:pdca-iterate user-auth` - Evaluator-Optimizer로 자동 수정 (매개변수: {feature}).
> - **아카이빙**: `/bkit:archive user-auth` - 완료된 PDCA 문서 보관.
> - **Obsidian 연동**: bkit-system/ 폴더를 Obsidian 볼트로 열어 그래프 뷰(Ctrl+G)로 컴포넌트 관계 탐색.
> 
> ### 실전 사용 사례
> 1. **초보자 정적 사이트 제작**: `/bkit:init-starter`로 HTML/CSS/JS 프로젝트 생성 → `/bkit:pdca-plan portfolio`로 계획 → 코드 작성 후 `/bkit:pdca-analyze`로 검토. 예상 결과: 완성된 포트폴리오 사이트와 PDCA 문서, 1시간 내 배포 가능.
> 
> 2. **풀스택 앱 개발**: `/bkit:init-dynamic`로 Next.js + BaaS 프로젝트 → `/bkit:pdca-design api-endpoint`로 설계 → `/bkit:pdca-iterate`로 자동 최적화. 예상 결과: 사용자 인증 API와 프론트엔드 통합, 오류 자동 수정으로 개발 시간 50% 단축.
> 
> 3. **엔터프라이즈 마이크로서비스**: `/bkit:init-enterprise`로 K8s 기반 프로젝트 → `/bkit:pdca-report microservice-v1`로 보고서 생성. 예상 결과: Terraform 스크립트와 MSA 아키텍처 문서, 팀 협업을 위한 자동 갭 분석.
> 
> ### 알려진 제한사항 및 문제 해결
> - **제한**: 개발 중심(비개발 작업에는 부적합), 커스텀 파일은 플러그인 업데이트 미적용.
> - **문제 해결**:
>   - 명령 인식 안 됨: `/plugin list`로 설치 확인, Claude 재시작.
>   - 언어 오류: settings.json 언어 키 확인 (기본: english).
>   - 훅 오류 (Gemini): enableHooks=true 확인.
>   - 업데이트 실패: `u` 키로 마켓플레이스 업데이트, CHANGELOG 참조.

---

## 4. Application Ideas

> [!tip]+ 적용 아이디어
> ### 1) 즉시 실행 항목
> - [ ] Claude Code 또는 Gemini CLI 설치 후 `/plugin marketplace add popup-studio-ai/bkit-claude-code` 명령으로 bkit 마켓플레이스 추가하고 `/plugin install bkit`로 설치하세요.
> - [ ] `/bkit:learn-claude-code` 명령으로 기본 학습을 시작해 PDCA 워크플로우를 이해하세요.
> - [ ] 간단한 프로젝트를 초기화하며 테스트하세요: `/bkit:init-starter`로 정적 사이트 프로젝트 생성.
> 
> ### 2) 기존 워크플로우와의 통합 가능성
> bkit을 기존 개발 환경에 통합하면 PDCA를 Git 워크플로우에 매핑할 수 있습니다. 예를 들어, Plan 단계 문서를 Git 브랜치로 관리하고, Check-Act 루프를 CI/CD 파이프라인(예: GitHub Actions)에 연결해 자동 코드 리뷰를 강화합니다. VS Code나 IntelliJ 같은 IDE에서 Claude Code 확장을 통해 bkit 명령을 호출하며, Jira나 Trello 같은 프로젝트 관리 도구와 연동해 PDCA 보고서를 티켓으로 자동 생성합니다. 이렇게 하면 기존 스크럼이나 애자일 프로세스를 AI-네이티브로 업그레이드할 수 있습니다.
> 
> ### 3) 다른 도구와의 조합 아이디어
> - **GitHub Copilot + bkit**: Copilot으로 코드 생성 후 bkit의 `/bkit:pdca-analyze`로 품질 검토, Evaluator-Optimizer로 최적화하여 코드 품질을 높임.
> - **Obsidian + bkit**: bkit-system/을 Obsidian 볼트로 열어 그래프 뷰로 문서 관계 시각화, PDCA 템플릿을 노트로 확장해 지식 베이스 구축.
> - **Kubernetes/Terraform + bkit Enterprise**: `/bkit:init-enterprise`로 MSA 프로젝트 생성 후, bkit 스크립트를 Terraform 모듈에 통합해 인프라 자동화.
> 
> ### 4) 학습 로드맵
> - **전제 개념**: PDCA 방법론(데미ング 사이클 기본 이해), AI 코딩 도구(Claude Code 또는 Gemini CLI 설치 경험), 기본 Git 사용.
> - **단계 1 (1주)**: bkit-starter로 초보자 가이드 학습 (README의 초보자 섹션 참조).
> - **단계 2 (2주)**: 기본 명령 실습 - `/bkit:init-*`와 PDCA 사이클 (CUSTOMIZATION-GUIDE.md 읽기).
> - **단계 3 (3-4주)**: 고급 커스터마이징과 에이전트 사용 (bkit-system/philosophy/ 문서 탐색, Obsidian 그래프 뷰 실습).
> - **관련 자원**: Anthropic 문서 (docs.anthropic.com), Gemini CLI 가이드 (geminicli.dev), PDCA 위키피디아, GitHub CONTRIBUTING.md.

---

## 5. Original README

[Open in github.dev](https://github.dev/) [Open in a new github.dev tab](https://github.dev/) [Open in codespace](https://github.com/codespaces/new/popup-studio-ai/bkit-claude-code/tree/main?resume=1)

and

[docs(v1.4.0): sync all documentation with codebase](https://github.com/popup-studio-ai/bkit-claude-code/commit/2a5f764116ae50eafb4bdb8cdc8ac7183d1baa87)

[2a5f764](https://github.com/popup-studio-ai/bkit-claude-code/commit/2a5f764116ae50eafb4bdb8cdc8ac7183d1baa87) ·

> **PDCA methodology + AI coding assistant mastery for AI-native development** **Dual Platform Support: Claude Code & Gemini CLI**

bkit is a plugin/extension that transforms how you build software with AI. It provides structured development workflows, automatic documentation, and intelligent code assistance through the PDCA (Plan-Do-Check-Act) methodology. Now supporting both **Claude Code** and **Gemini CLI**.

[![bkit Introduction](https://github.com/popup-studio-ai/bkit-claude-code/raw/main/images/bkit-intro.png)](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/images/bkit-intro.png)

---

## Features

[![bkit Features](https://github.com/popup-studio-ai/bkit-claude-code/raw/main/images/bkit-features.png)](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/images/bkit-features.png)

- **PDCA Methodology** - Structured development workflow with automatic documentation
- **Evaluator-Optimizer Pattern** - Automatic iteration cycles from Anthropic's agent architecture
- **9-Stage Development Pipeline** - From schema design to deployment
- **3 Project Levels** - Starter (static), Dynamic (fullstack), Enterprise (microservices)
- **Multilingual Support** - 8 languages (EN, KO, JA, ZH, ES, FR, DE, IT)
- **20 Commands** - Automate common development tasks
- **18 Skills** - Domain-specific knowledge for various development scenarios
- **11 Agents** - Specialized AI assistants for different tasks
- **26 Scripts** - Hook execution and automation scripts
- **Check-Act Iteration Loop** - Automatic gap analysis and fix cycles (v1.3.0+)

---

### 🚀 초보자라면?

> **Claude Code가 처음이신가요?**
> 
> [bkit-starter](https://github.com/popup-studio-ai/bkit-starter) 로 시작하세요!
> 
> - 완전한 한글 가이드
> - 프로그래밍 경험 없이도 시작 가능
> - 첫 프로젝트 만들기 체험
> ```
> /plugin enable bkit-starter
> ```
> 
> bkit은 bkit-starter를 마스터한 후 사용하는 고급 확장 버전입니다.

---

## Quick Start

The easiest way to install bkit is through the Claude Code marketplace.

```
# Step 1: Add bkit marketplace
/plugin marketplace add popup-studio-ai/bkit-claude-code

# Step 2: Install bkit plugin
/plugin install bkit
```

#### Managing Marketplaces

Use `/plugin` command and navigate to **Marketplaces** tab to manage your plugin sources:

[![bkit Marketplace](https://github.com/popup-studio-ai/bkit-claude-code/raw/main/images/bkit-marketplace.png)](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/images/bkit-marketplace.png)

- **bkit-marketplace**: Contains bkit and bkit-starter plugins
- **claude-plugins-official**: Official Anthropic plugins

#### Discovering Plugins

Navigate to **Discover** tab to browse and install available plugins:

[![bkit Marketplace Plugins](https://github.com/popup-studio-ai/bkit-claude-code/raw/main/images/bkit-marketplace-plugins.png)](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/images/bkit-marketplace-plugins.png)

| Plugin | Description | Best For |
| --- | --- | --- |
| **bkit** | Full PDCA methodology + Claude Code mastery | Experienced developers |
| **bkit-starter** | Korean learning guide for beginners | First-time Claude Code users |

#### Auto-Update Configuration

Keep your plugins up-to-date automatically by configuring auto-update in your settings:

```
// ~/.claude/settings.json
{
  "plugins": {
    "autoUpdate": true
  }
}
```

**Update Commands:**

- Press `u` in the Marketplaces view to update all plugins
- Press `r` to remove a marketplace
- Use `Space` to toggle plugin selection in Discover view

bkit also supports **Gemini CLI** as an extension.

```
# Step 1: Clone the repository
git clone https://github.com/popup-studio-ai/bkit-claude-code.git ~/.gemini/extensions/bkit

# Step 2: Enable hooks in Gemini CLI settings
# Add to ~/.gemini/settings.json:
{
  "tools": {
    "enableHooks": true
  }
}

# Step 3: Restart Gemini CLI
```
- **Commands**: Located in `commands/gemini/` (TOML format)
- **Context File**: `GEMINI.md` (similar to CLAUDE.md)
- **Hook Mapping**: `BeforeTool` / `AfterTool` instead of `PreToolUse` / `PostToolUse`

### Plugin/Extension Structure

```
bkit-claude-code/
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin manifest
│   └── marketplace.json     # Marketplace registry
├── gemini-extension.json    # Gemini CLI extension manifest
├── GEMINI.md                # Gemini CLI context file
├── commands/
│   ├── *.md                 # Claude Code commands (Markdown)
│   └── gemini/              # Gemini CLI commands (TOML)
├── agents/                  # Specialized AI agents
├── skills/                  # Domain knowledge
├── hooks/                   # Event hooks (hooks.json for Claude)
├── scripts/                 # Hook scripts (cross-platform)
├── lib/                     # Shared utilities
├── templates/               # Document templates
└── bkit.config.json         # Centralized configuration
```

> **Note**: Both platforms share the same `skills/`, `agents/`, `scripts/`, `lib/`, and `templates/` directories.

---

## Customization

After installing bkit via the marketplace, you can customize any component by copying it to your project's `.claude/` folder.

> **Comprehensive Guide**: See **[CUSTOMIZATION-GUIDE.md](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CUSTOMIZATION-GUIDE.md)** for detailed instructions on customizing bkit for your organization, including platform-specific paths, component examples, and license attribution requirements.

Claude Code searches for configuration files in this priority order:

1. **Project `.claude/`** (highest priority - your customizations)
2. **User `~/.claude/`**
3. **Plugin installation** (default)

### Customization Steps

```
# Step 1: Find the plugin installation location
ls ~/.claude/plugins/bkit/

# Step 2: Copy only the files you want to customize
mkdir -p .claude/skills/starter
cp ~/.claude/plugins/bkit/skills/starter/SKILL.md .claude/skills/starter/

# Step 3: Edit the copied file in your project
# Your project's .claude/skills/starter/SKILL.md will override the plugin's version

# Step 4: Commit to version control (optional)
git add .claude/
git commit -m "feat: customize bkit starter skill"
```

| Component | Location | Description |
| --- | --- | --- |
| **Commands** | `~/.claude/plugins/bkit/commands/` | Slash commands (e.g., `/pdca-plan`) |
| **Skills** | `~/.claude/plugins/bkit/skills/` | Domain knowledge and context |
| **Agents** | `~/.claude/plugins/bkit/agents/` | Specialized AI assistants |
| **Templates** | `~/.claude/plugins/bkit/templates/` | Document templates |
| **Scripts** | `~/.claude/plugins/bkit/scripts/` | Hook scripts |
| **Config** | `~/.claude/plugins/bkit/bkit.config.json` | Central configuration |

### Important Notes

- **Customized files don't receive plugin updates.** When bkit is updated, your customized files remain unchanged while non-customized files are updated automatically.
- **Check the [CHANGELOG](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CHANGELOG.md)** periodically for updates that might affect your customizations.
- **Delete a customized file** to revert to the plugin's default version.
- **Attribution required**: When creating derivative plugins, follow the [License & Attribution](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CUSTOMIZATION-GUIDE.md#license--attribution) guidelines.

---

## Usage

### Start Learning

```
/bkit:learn-claude-code
```
```
/bkit:init-starter      # Static website
/bkit:init-dynamic      # Fullstack with BaaS
/bkit:init-enterprise   # Microservices with K8s
```

### PDCA Workflow

```
/bkit:pdca-plan {feature}    # Create plan document
/bkit:pdca-design {feature}  # Create design document
/bkit:pdca-iterate {feature} # Auto-fix with Evaluator-Optimizer pattern
/bkit:pdca-analyze           # Run gap analysis
/bkit:pdca-report            # Generate completion report
/bkit:archive {feature}      # Archive completed PDCA documents
```

---

## Project Levels

| Level | Description | Stack |
| --- | --- | --- |
| **Starter** | Static websites, portfolios | HTML, CSS, JS |
| **Dynamic** | Fullstack applications | Next.js, BaaS |
| **Enterprise** | Microservices architecture | K8s, Terraform, MSA |

---

[![bkit for Non-Development](https://github.com/popup-studio-ai/bkit-claude-code/raw/main/images/to-use-non-development.png)](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/images/to-use-non-development.png)

bkit is **primarily designed for software development**. However, some components can inspire structured workflows beyond coding:

| Component | Beyond Development Uses |
| --- | --- |
| **PDCA Methodology** | Project management, process improvement |
| **Document Templates** | Planning any structured project |
| **Gap Analysis** | Comparing any plan vs. actual outcome |

> **Note**: For general writing, research, or non-technical tasks, plain Claude Code (without bkit) is better suited.

---

## Documentation

### Customization Guide

- **[CUSTOMIZATION-GUIDE.md](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CUSTOMIZATION-GUIDE.md)** - Complete guide to customizing bkit for your organization
	- Platform-specific configuration paths (macOS, Linux, Windows, WSL)
	- Component customization (agents, skills, commands, hooks, templates)
	- License attribution requirements for derivative works
	- bkit design philosophy and architecture decisions
- **[System Architecture](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/README.md)** - Plugin structure and trigger system overview
- **[Core Mission & Philosophy](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/philosophy/core-mission.md)** - 3 core philosophies (Automation First, No Guessing, Docs=Code)
- **[AI-Native Principles](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/philosophy/ai-native-principles.md)** - AI-Native development and 3 core competencies
- **[PDCA Methodology](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/philosophy/pdca-methodology.md)** - PDCA cycle and 9-stage pipeline relationship
- **[Graph Index](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/_GRAPH-INDEX.md)** - Obsidian-optimized component graph

### Component Reference

- [Development Pipeline](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/skills/development-pipeline/SKILL.md) - 9-stage pipeline skill
- [Commands Reference](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/commands) - 20 slash commands
- [Skills Reference](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/skills) - 18 domain skills
- [Agents Reference](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/agents) - 11 specialized agents

### PDCA Documents

- [Active PDCA](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/docs/pdca) - Current plan/design/analysis documents
- [Archive](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/docs/archive) - Completed PDCA + legacy documents

### Other

- **[Changelog](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CHANGELOG.md)** - Version history and release notes

The `bkit-system/` documentation is optimized for [Obsidian](https://obsidian.md/) 's Graph View:

1. Open `bkit-system/` as an Obsidian vault
2. Press `Ctrl/Cmd + G` to open Graph View
3. Explore component relationships visually

See **[bkit-system/README.md](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/bkit-system/README.md#viewing-with-obsidian)** for detailed instructions.

---

## Language Support

bkit automatically detects your language from trigger keywords:

| Language | Trigger Keywords |
| --- | --- |
| English | static website, beginner, API design |
| Korean | 정적 웹, 초보자, API 설계 |
| Japanese | 静的サイト, 初心者, API設計 |
| Chinese | 静态网站, 初学者, API设计 |
| Spanish | sitio web estático, principiante |
| French | site web statique, débutant |
| German | statische Webseite, Anfänger |
| Italian | sito web statico, principiante |

Claude Code supports configuring your preferred response language through the `language` setting in your settings file.

| File | Scope | Git Tracked |
| --- | --- | --- |
| `.claude/settings.local.json` | Project (personal) | No (gitignored) |
| `.claude/settings.json` | Project (shared) | Yes |
| `~/.claude/settings.json` | User (global) | N/A |

Add the `language` key to any settings file:

```
{
  "language": "korean"
}
```

#### Supported Languages

| Language | Setting Value |
| --- | --- |
| English | `"english"` (default) |
| Korean | `"korean"` |
| Japanese | `"japanese"` |
| Chinese | `"chinese"` |
| Spanish | `"spanish"` |
| French | `"french"` |
| German | `"german"` |
| Italian | `"italian"` |

> **Note**: Trigger keywords work in any language. The `language` setting only affects Claude's response language.

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/CONTRIBUTING.md) for guidelines.

### Branch Protection

- Only `admin` team members can merge to `main`
- All changes require pull request review
- Version releases are managed through Git tags

---

## License

Copyright 2024-2026 POPUP STUDIO PTE. LTD.

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/LICENSE) for details.

You must include the [NOTICE](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/NOTICE) file in any redistribution.

---

## Support

- **Issues**: [GitHub Issues](https://github.com/popup-studio-ai/bkit-claude-code/issues)
- **Email**: [contact@popupstudio.ai](https://github.com/popup-studio-ai/bkit-claude-code/blob/main/)

---

Made with AI by [POPUP STUDIO](https://popupstudio.ai/)

---

## 6. My Notes

### 메모
- 

### 관련 링크
- 

---

*Clipped: 2026-01-24T12:38:39+09:00*
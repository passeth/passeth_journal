# Design: Obsidian 컨텐츠 생성 강화 - 이미지/영상 자동화

**Date**: 2026-01-24
**Feature**: Enhance content creation with AI image generation and Remotion video integration
**Level**: Feature (PDCA Standard)
**Based on Plan**: [[docs/01-PLAN-enhance-content-creation.md]]

---

## 🏗️ 아키텍처 개요 (Architecture Overview)

```
┌─────────────────────────────────────────────────────────────────┐
│                         Obsidian Vault                          │
│                                                                   │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │  Article.md          │      │  .obsidian/          │        │
│  │  (frontmatter + text)│      │  ├─ plugins/         │        │
│  └──────────────────────┘      │  │  └─ quickadd/     │        │
│         │                       │  └─ snippets/        │        │
│         ↓                       └──────────────────────┘        │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │  QuickAdd Actions    │      │  .claude/skills/     │        │
│  │  - Generate Image    │─────→│  - smart-image-gen.  │        │
│  │  - Create Video      │      │  - remotion-creator  │        │
│  │  - Publish           │      │  - batch-publisher   │        │
│  └──────────────────────┘      └──────────────────────┘        │
│         │                            │                          │
│         └──────────────┬─────────────┘                          │
│                        ↓                                         │
│         ┌──────────────────────────┐                            │
│         │  Claude Code Execution   │                            │
│         │  (Node.js Scripts)       │                            │
│         └──────────────────────────┘                            │
│                        │                                         │
└────────────────────────┼─────────────────────────────────────────┘
                         │
                         ↓
        ┌────────────────────────────────────┐
        │    Content Pipeline (site/)        │
        │                                    │
        │  ┌───────────────────────────────┐ │
        │  │ 1. Parse Markdown + YAML      │ │
        │  │ 2. Optimize Images (WebP)     │ │
        │  │ 3. Process Videos (metadata)  │ │
        │  │ 4. Generate RSS/Sitemap       │ │
        │  └───────────────────────────────┘ │
        └────────────────────────────────────┘
                         │
                         ↓
        ┌────────────────────────────────────┐
        │    Web Output (site/build/)        │
        │    HTML + CSS + JS + Media         │
        └────────────────────────────────────┘
```

---

## 📊 데이터 모델 (Data Model)

### 1. 확장된 Frontmatter 스키마

```yaml
---
title: "AI 화장품 포뮬레이션"
date: 2026-01-24
author: "Dr. Sarah Kim"
category: "development"  # development | products | trends | tips | videos

# NEW: 이미지 생성 메타데이터
image:
  featured: "2026-01-24-ai-formulation-featured.webp"
  alt: "AI 화장품 포뮬레이션 이미지"
  source: "generated"  # generated | uploaded | external
  prompt: "화장품 성분, 과학적, 미니멀 디자인"  # 이미지 생성 프롬프트
  style: "scientific"  # scientific | minimal | luxury | trendy

# NEW: 영상 메타데이터
video:
  enabled: true
  type: "shorts"  # shorts | explainer | tutorial
  duration: 30  # 초
  thumbnail: "2026-01-24-ai-formulation-video-thumb.webp"
  poster: "generated"  # generated | uploaded

# SEO & Publishing
tags: ["AI", "화장품", "포뮬레이션", "성분과학"]
description: "AI가 설계한 혁신적인 화장품 포뮬레이션 기술"
publish_status: "draft"  # draft | scheduled | published
scheduled_date: 2026-01-30
---
```

### 2. 이미지 파일 구조

```
content/_assets/
├── images/
│   ├── featured/              # 대표 이미지
│   │   └── {date}-{slug}-featured.webp
│   ├── inline/                # 본문 인라인 이미지
│   │   └── {date}-{slug}-{num}.webp
│   ├── thumbnails/            # 영상/썸네일
│   │   └── {date}-{slug}-thumb.webp
│   └── metadata.json          # 이미지 메타데이터
│
└── videos/
    ├── generated/             # Remotion으로 생성된 영상
    │   └── {date}-{slug}.mp4
    └── metadata.json
```

### 3. 이미지 메타데이터 (metadata.json)

```json
{
  "images": [
    {
      "id": "2026-01-24-ai-formulation-featured",
      "filename": "2026-01-24-ai-formulation-featured.webp",
      "slug": "ai-formulation",
      "prompt": "화장품 성분, 과학적, 미니멀 디자인",
      "style": "scientific",
      "generated_at": "2026-01-24T10:30:00Z",
      "size": {
        "width": 1200,
        "height": 630,
        "filesize_bytes": 45000
      },
      "formats": {
        "webp": "2026-01-24-ai-formulation-featured.webp",
        "thumbnail": "2026-01-24-ai-formulation-featured-thumb.webp"
      }
    }
  ]
}
```

---

## 🔧 컴포넌트 설계 (Component Design)

### 1. Claude Code Skill: `smart-image-generator.md`

**목적**: Obsidian에서 AI 이미지 자동 생성

**입력**:
- `prompt`: 이미지 설명 (예: "화장품 성분, 과학적 스타일")
- `style`: 스타일 타입 (scientific | minimal | luxury | trendy)
- `size`: 이미지 크기 (featured: 1200x630, inline: 800x600, thumb: 400x300)
- `slug`: 파일명 기반 (자동 생성 또는 지정)

**프로세스**:
```
1. 프롬프트 검증 (길이, 키워드 체크)
2. NanoBanana API 호출
3. 이미지 다운로드
4. ImageMagick으로 WebP 변환 + 썸네일 생성
5. 메타데이터 JSON 업데이트
6. Obsidian에 이미지 경로 자동 삽입
7. Frontmatter 업데이트
```

**출력**:
```
✅ 이미지 생성 완료!

Generated: content/_assets/images/featured/2026-01-24-ai-formulation-featured.webp
Thumbnail: content/_assets/images/featured/2026-01-24-ai-formulation-featured-thumb.webp

Markdown 삽입됨:
![AI 화장품 포뮬레이션](/assets/images/featured/2026-01-24-ai-formulation-featured.webp)

Frontmatter 업데이트됨:
image:
  featured: "2026-01-24-ai-formulation-featured.webp"
  source: "generated"
```

**에러 처리**:
- API 실패 → 재시도 3회 (exponential backoff)
- 용량 초과 → 자동 압축
- 형식 오류 → 자동 변환

---

### 2. Claude Code Skill: `remotion-video-creator.md`

**목적**: Obsidian 노트를 Remotion 30초 쇼츠로 변환

**입력**:
- `article_path`: 마크다운 파일 경로
- `video_type`: shorts | explainer | tutorial
- `music`: 배경음악 (optional)
- `images`: 이미지 배열 (frontmatter에서 자동 추출)

**프로세스**:
```
1. Article frontmatter 파싱
   - 제목, 본문, 이미지 추출
   - 3-5개 핵심 포인트 요약

2. Remotion 컴포지션 생성
   ├── Scene 1: 제목 + 배경 (5초)
   ├── Scene 2: 키 이미지 + 텍스트 (10초)
   ├── Scene 3: 콘텐츠 하이라이트 (10초)
   └── Scene 4: CTA + 브랜딩 (5초)

3. MP4 렌더링 (Remotion CLI)

4. 썸네일 추출

5. 메타데이터 생성 및 저장
```

**Remotion 템플릿 구조**:
```typescript
// .claude/skills/remotion-templates/shorts.tsx
import { Composition } from "remotion";

export const ShortsComposition = ({
  title,
  subtitle,
  images,
  textPoints,
  musicPath,
}) => (
  <div>
    {/* 제목 씬 */}
    <TitleScene title={title} duration={5} />

    {/* 이미지 씬 */}
    <ImageScene images={images} duration={10} />

    {/* 하이라이트 씬 */}
    <HighlightScene points={textPoints} duration={10} />

    {/* CTA 씬 */}
    <CTAScene duration={5} />
  </div>
);
```

**출력**:
```
✅ 영상 생성 완료!

Generated: content/_assets/videos/generated/2026-01-24-ai-formulation.mp4
Thumbnail: content/_assets/images/thumbnails/2026-01-24-ai-formulation-thumb.webp

Duration: 30초
Resolution: 1080x1920 (for mobile shorts)

Frontmatter 업데이트됨:
video:
  enabled: true
  duration: 30
  thumbnail: "2026-01-24-ai-formulation-thumb.webp"
```

**에러 처리**:
- Remotion 렌더링 실패 → 로컬 재렌더링
- 이미지 누락 → 생성된 이미지로 자동 대체

---

### 3. Claude Code Skill: `batch-publisher.md`

**목적**: 이미지/영상 포함 마크다운 → 웹 자동 배포

**입력**:
- `article_path`: 공개할 마크다운 파일
- `publish_date`: 게시 날짜 (optional, 예약 가능)
- `social_share`: SNS 공유 활성화 (true/false)

**프로세스**:
```
1. Frontmatter 검증
   - 필수 필드 체크 (title, description, image)
   - YAML 형식 검증

2. 자산 검증
   - 이미지 파일 존재 확인
   - 영상 파일 존재 확인
   - 깨진 링크 체크

3. 빌드 실행
   - site/src/build.js 호출
   - 마크다운 → HTML 변환
   - 이미지 최적화 (WebP, 썸네일)
   - RSS 피드 업데이트
   - Sitemap 생성

4. Git 커밋
   - 메시지: "content: publish {title}"
   - 자동 푸시

5. (선택) SNS 공유
   - Twitter/LinkedIn API 호출
```

**출력**:
```
✅ 게시 완료!

URL: https://your-domain.com/development/ai-formulation/
Images optimized: 3 images (45KB → 12KB)
RSS updated: ✓
Sitemap updated: ✓

Git commit: 1a2b3c4
Deployed: ✓
```

---

### 4. Obsidian QuickAdd 액션

**목표**: 메인 메뉴에서 원클릭 실행

#### Action 1: "Generate Featured Image"
```json
{
  "id": "generate-featured-image",
  "type": "commandAction",
  "description": "현재 노트를 위한 대표 이미지 생성",
  "command": "/smart-image-generator",
  "params": {
    "auto_detect": true,  // frontmatter에서 자동 감지
    "size": "featured"
  }
}
```

#### Action 2: "Create Video Shorts"
```json
{
  "id": "create-video-shorts",
  "type": "commandAction",
  "description": "30초 쇼츠 영상 생성",
  "command": "/remotion-video-creator",
  "params": {
    "type": "shorts"
  }
}
```

#### Action 3: "Publish Article"
```json
{
  "id": "publish-article",
  "type": "commandAction",
  "description": "웹사이트에 게시",
  "command": "/batch-publisher",
  "params": {
    "validate": true,
    "commit": true
  }
}
```

**QuickAdd 설정 파일** (`.obsidian/plugins/quickadd/data.json`):
```json
{
  "choices": [
    {
      "id": "content-creation-menu",
      "name": "📸 Content Creation",
      "type": "multi",
      "commands": [
        "generate-featured-image",
        "create-video-shorts",
        "publish-article"
      ]
    }
  ]
}
```

---

## 🔄 워크플로우 (Workflow)

### 시나리오 1: 이미지 생성만

```
1. Obsidian에서 article.md 작성
2. Frontmatter 작성
   image:
     prompt: "화장품 성분, 과학적 스타일"
     style: "scientific"
3. QuickAdd → "📸 Generate Featured Image" 클릭
4. Claude Code 실행
   - NanoBanana API 호출
   - WebP 변환 + 썸네일 생성
   - Frontmatter 업데이트
   - Markdown에 이미지 경로 삽입
5. 완료! ✓ (이미지 확인)
```

### 시나리오 2: 이미지 + 영상 + 게시

```
1. article.md 작성 (제목, 본문, 이미지 프롬프트)
2. QuickAdd → "📸 Generate Featured Image"
   ↓
3. QuickAdd → "🎬 Create Video Shorts"
   - 30초 영상 자동 생성
   - Frontmatter 업데이트
   ↓
4. 웹사이트에서 미리보기 확인
5. QuickAdd → "📤 Publish Article"
   - 이미지/영상 최적화
   - Git 커밋
   - 웹 배포
   ↓
6. 완료! ✓ (https://domain.com/... 공개)
```

---

## 🛠️ 빌드 파이프라인 통합 (Build Pipeline)

### 기존 site/build.js 확장

```javascript
// site/src/build.js (수정사항)

const fs = require("fs");
const path = require("path");
const imageOptimizer = require("./utils/image-optimizer");
const videoProcessor = require("./utils/video-processor");

async function buildSite() {
  // 1. 콘텐츠 파싱
  const articles = parseMarkdown("content");

  // 2. NEW: 이미지 최적화
  for (const article of articles) {
    if (article.image) {
      await imageOptimizer.optimize({
        input: article.image.featured,
        output: `site/build/assets/images/${path.basename(article.image.featured)}`,
        formats: ["webp", "jpg"],
        generateThumbnail: true
      });
    }
  }

  // 3. NEW: 영상 메타데이터 추출
  for (const article of articles) {
    if (article.video?.enabled) {
      await videoProcessor.extractMetadata({
        videoPath: article.video.path,
        outputMetadata: "content/_assets/videos/metadata.json"
      });
    }
  }

  // 4. HTML 생성
  generateHTML(articles);

  // 5. RSS 피드 생성
  generateRSSFeed(articles);

  // 6. Sitemap 생성
  generateSitemap(articles);
}

module.exports = buildSite;
```

### 새로운 유틸리티 함수

#### `utils/image-optimizer.js`
```javascript
module.exports = {
  async optimize(options) {
    // ImageMagick 또는 Sharp 사용
    // - WebP 변환
    // - 썸네일 생성 (400x300)
    // - EXIF 데이터 제거 (보안)
    // - 메타데이터 JSON 업데이트
  }
};
```

#### `utils/video-processor.js`
```javascript
module.exports = {
  async extractMetadata(options) {
    // FFmpeg로 메타데이터 추출
    // - 길이, 해상도, 크기
    // - 첫 프레임 썸네일
    // - metadata.json 업데이트
  }
};
```

---

## 🔐 보안 및 성능 (Security & Performance)

### 보안 사항

| 항목 | 구현 방식 |
|------|---------|
| **API 키 관리** | `.env` 파일 (`.gitignore`에 추가) |
| **이미지 검증** | 파일 타입 + 크기 검증 |
| **영상 검증** | 해상도 + 길이 검증 |
| **Git 보안** | SSH 키 또는 토큰 기반 푸시 |

### 성능 최적화

| 항목 | 목표 | 구현 |
|------|------|------|
| **이미지 로딩** | < 1초 | WebP + 지연 로딩 |
| **영상 로딩** | < 2초 | 자동 썸네일 + 스트리밍 |
| **빌드 시간** | < 30초 | 병렬 이미지 처리 |
| **API 응답** | < 5초 (이미지), < 10초 (영상) | 재시도 로직 + 큐 |

---

## 📝 구현 체크리스트 (Implementation Checklist)

### Phase 1: 이미지 생성 (High Priority)
- [ ] `smart-image-generator.md` 스킬 개발
- [ ] NanoBanana API 테스트
- [ ] ImageMagick 최적화 스크립트
- [ ] QuickAdd 액션 1 설정
- [ ] 메타데이터 JSON 스키마 정의

### Phase 2: 영상 생성 (Medium Priority)
- [ ] Remotion 프로젝트 설정
- [ ] `remotion-video-creator.md` 스킬 개발
- [ ] 영상 템플릿 컴포넌트 (4개 씬)
- [ ] QuickAdd 액션 2 설정
- [ ] FFmpeg 메타데이터 추출

### Phase 3: 일괄 게시 (Medium Priority)
- [ ] `batch-publisher.md` 스킬 개발
- [ ] Frontmatter 검증 로직
- [ ] site/build.js 확장
- [ ] Git 자동 커밋 로직
- [ ] QuickAdd 액션 3 설정

### Phase 4: 문서화 & 테스트 (Low Priority)
- [ ] `ENHANCED_WORKFLOW.md` 작성
- [ ] `QUICKADD_ACTIONS.md` 작성
- [ ] 로컬 테스트 (이미지/영상 생성)
- [ ] 웹 배포 검증
- [ ] 성능 측정 (Lighthouse)

---

## 🎯 성공 지표 (Success Metrics)

| 지표 | 목표 | 측정 방법 |
|------|------|---------|
| **작성 시간** | 50% 감소 | 기존 시간 vs 신규 시간 |
| **원클릭 게시** | 3클릭 이내 | 워크플로우 스텝 카운트 |
| **Lighthouse** | > 90 | PageSpeed Insights |
| **API 성공률** | > 95% | 로그 분석 |
| **사용자 만족도** | > 4/5 | 설문조사 |

---

## 🚀 배포 전략 (Deployment)

### 1단계: 로컬 테스트
- Obsidian 로컬 테스트 (이미지 생성)
- 웹사이트 로컬 빌드 테스트
- Git 커밋 테스트

### 2단계: 스테이징
- GitHub develop 브랜치에 PR 생성
- 자동 빌드 테스트
- 웹 미리보기 확인

### 3단계: 프로덕션
- main 브랜치에 머지
- GitHub Pages 자동 배포
- 라이브 웹사이트 확인

---

## 📚 참고 문서

- **Plan Document**: [[docs/01-PLAN-enhance-content-creation.md]]
- **Obsidian 플러그인 목록**: https://obsidian.md/plugins
- **Remotion 문서**: https://www.remotion.dev/docs
- **QuickAdd 가이드**: https://quickadd.obsidian.guide
- **ImageMagick 레퍼런스**: https://imagemagick.org

---

**Status**: 🟢 Ready for Implementation
**Next Step**: `/bkit:pdca-tasks enhance-content-creation` (구현 작업 생성)


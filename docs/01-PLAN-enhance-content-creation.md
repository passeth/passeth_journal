# Plan: Obsidian 컨텐츠 생성 강화 - 이미지/영상 자동화

**Date**: 2026-01-24
**Feature**: Enhance content creation with AI image generation and Remotion video integration
**Level**: Feature (PDCA Standard)
**Author**: ObsidianCode

---

## 🎯 목표 (Objectives)

Obsidian 기반 콘텐츠 작성 환경을 **고급 생산성 도구**로 강화하여:
- **이미지**: AI가 생성한 화장품/성분 이미지 자동 최적화
- **영상**: Remotion으로 15-30초 쇼츠형 콘텐츠 자동 생성
- **워크플로우**: 노트에서 이미지/영상 추가 → 웹 자동 배포까지 **원클릭**

---

## 📋 범위 (Scope)

### 포함 항목 ✅
1. **Obsidian 플러그인 강화**
   - 이미지 자동 생성 QuickAdd 액션 추가
   - 영상 클립 생성 커스텀 커맨드 추가
   - 실시간 미리보기 스니펫 추가

2. **Claude Code 스킬 확장**
   - `smart-image-generator.md`: 화장품/성분 이미지 AI 생성
   - `remotion-video-creator.md`: 30초 쇼츠 자동 생성
   - `batch-publisher.md`: 일괄 게시 자동화

3. **빌드 파이프라인 개선**
   - Image 최적화 강화 (WebP + 썸네일 자동 생성)
   - Video 메타데이터 자동 추출

4. **문서화**
   - QuickAdd 액션 사용 가이드
   - 영상 생성 파라미터 가이드

### 제외 항목 ❌
- 풀스택 비디오 편집 기능 (Remotion 기본 만큼만)
- 타사 API 직접 통합 (예: OpenAI API 직접 호출)
- 웹 관리자 인터페이스 재작성

---

## 📊 요구사항 (Requirements)

### 함수형 요구사항 (Functional)

| # | 요구사항 | 설명 | 우선순위 |
|---|---------|------|---------|
| FR1 | 화장품 이미지 자동 생성 | Obsidian에서 `/generate-image` 커맨드 실행 → AI 이미지 생성 | 🔴 High |
| FR2 | 이미지 자동 최적화 | WebP 변환 + 썸네일 생성 + 메타데이터 추가 | 🔴 High |
| FR3 | 영상 클립 생성 | Remotion 템플릿으로 30초 쇼츠 자동 생성 | 🟡 Medium |
| FR4 | 일괄 게시 | 이미지/영상 포함 마크다운 → 웹 자동 배포 | 🟡 Medium |
| FR5 | 실시간 미리보기 | Obsidian에서 생성된 이미지/영상 즉시 확인 | 🟢 Low |

### 비함수형 요구사항 (Non-Functional)

| # | 요구사항 | 설명 |
|---|---------|------|
| NFR1 | 성능 | 이미지 생성 < 30초, 영상 생성 < 60초 |
| NFR2 | 안정성 | API 재시도 로직 + 에러 핸들링 |
| NFR3 | 보안 | 개인 API 키 `.env` 관리 |
| NFR4 | 접근성 | 초급 사용자도 3단계 내에 사용 가능 |

---

## 🔧 기술 스택 (Technical Stack)

### Obsidian 플러그인
- **QuickAdd** (기존): 커스텀 액션 추가
- **Templater** (기존): 이미지/영상 경로 자동 삽입
- **Image Converter** (기존): 포맷 변환

### Claude Code 스킬
```
.claude/skills/
├── smart-image-generator.md      # NEW: AI 이미지 생성
├── remotion-video-creator.md     # NEW: 영상 클립 생성
└── batch-publisher.md            # NEW: 일괄 게시
```

### 외부 API/도구
- **NanoBanana**: 이미지 생성 (기존 사용)
- **Remotion**: 영상 생성 (새 통합)
- **Node.js ImageMagick**: 최적화 (기존)

---

## 📈 성공 기준 (Success Criteria)

1. ✅ **작성 시간 50% 단축**: 이미지/영상 자동 생성으로 수작업 시간 절감
2. ✅ **원클릭 게시**: Obsidian → 클릭 → 웹 배포까지 자동화
3. ✅ **품질 유지**: 웹사이트 Lighthouse 점수 > 90 유지
4. ✅ **사용 용이성**: 신규 사용자 가이드 < 5분 이해 가능

---

## 🗓️ 예상 일정

| Phase | 작업 | 예상 시간 |
|-------|------|---------|
| **Design** | 아키텍처 설계 + 플러그인 구조 | 1-2시간 |
| **Implementation** | 스킬 개발 + 플러그인 설정 | 4-6시간 |
| **Testing** | 로컬 테스트 + 웹 배포 검증 | 1-2시간 |
| **Documentation** | 사용 가이드 작성 | 0.5-1시간 |

**Total**: ~7-11시간

---

## 📚 영향받는 파일/폴더

```
📁 Changes Impacting:
├── .obsidian/
│   ├── plugins/quickadd/data.json     # 커스텀 액션 추가
│   └── snippets/                       # CSS 스니펫 추가 (미리보기용)
│
├── .claude/skills/                     # NEW 스킬 3개 추가
│   ├── smart-image-generator.md
│   ├── remotion-video-creator.md
│   └── batch-publisher.md
│
├── site/src/
│   ├── build.js                        # 이미지/영상 최적화 로직 추가
│   └── utils/image-optimizer.js        # NEW
│
└── docs/
    ├── ENHANCED_WORKFLOW.md            # NEW: 강화된 워크플로우 가이드
    └── QUICKADD_ACTIONS.md             # NEW: QuickAdd 액션 목록
```

---

## ⚠️ 위험 요소 (Risks)

| 위험 | 확률 | 영향 | 대응 |
|-----|------|------|-----|
| API 요청 제한 초과 | 🟡 Mid | 🔴 High | 요청 큐잉 + 재시도 로직 |
| Remotion 복잡성 | 🟡 Mid | 🟡 Mid | 사전 튜토리얼 비디오 제작 |
| 이미지 품질 편차 | 🟢 Low | 🟡 Mid | 프롬프트 엔지니어링 + 가이드라인 |

---

## 🎯 다음 단계

1. **Design Phase**: `/bkit:pdca-design enhance-content-creation` 실행
   - 각 스킬의 상세 구현 설계
   - QuickAdd 액션 정의
   - 플러그인 통합 아키텍처

2. **Implementation**: Design 승인 후
   - Claude Code 스킬 개발
   - Obsidian 플러그인 설정
   - 테스트 및 배포

3. **Gap Analysis**: 구현 후 검증
   - 요구사항 대비 구현 확인
   - 성능 지표 측정

---

## 📝 참고 자료

- **기존 이미지 생성 스킬**: [[.claude/skills/image-generator.md]]
- **Remotion 공식 문서**: https://www.remotion.dev
- **NanoBanana API**: 기존 설정 참고
- **QuickAdd 플러그인**: https://quickadd.obsidian.guide

---

**Status**: 🔵 Draft → Ready for Design Phase

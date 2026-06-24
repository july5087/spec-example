# Domain Documentation Layout

## Structure

**Single-context layout**:
- `CONTEXT.md` at repo root — BidHub 프로젝트 전체 도메인 정의
- `docs/adr/` at repo root — 아키텍처 결정 기록 (ADR)

This layout is appropriate for BidHub as it's a single, integrated project without monorepo complexity.

## How skills use this

- `improve-codebase-architecture`: Reads `CONTEXT.md` and ADRs to understand architectural intent and domain language
- `diagnosing-bugs`: Uses `CONTEXT.md` to learn domain terminology and key concepts
- `tdd`: Consults ADRs to understand design decisions and architectural constraints
- `to-issues`: Respects domain terminology when creating issues
- `to-prd`: Uses domain context to inform PRD language and structure

## Domain context

**Project**: BidHub — AI 기반 제안서 자동 생성 플랫폼

**Core domain**: SI 제안 작성 자동화

**Technical domain**: RAG 기반 LLM 응용

**Users**: 농협 SI팀 (프로젝트 수주 담당)

**Key concepts**:
- **RFP (Request for Proposal)**: 제안요청서 — 고객이 제시한 프로젝트 요구사항
- **Proposal**: 제안서 — RFP에 대응하여 제출하는 회사의 솔루션 문서
- **RAG (Retrieval Augmented Generation)**: 참고 사례 기반 AI 생성 — 과거 성공 제안서를 학습하여 신규 제안 생성
- **Template**: 농협 표준 양식 — 5부문 45장 구조
- **E2E Pipeline**: 전체 파이프라인 — RFP 업로드 → 분석 → 검색 → PPT 생성

**Key terminology**:
- **분석 항목 (8개)**: 사업목적, 범위, 기능요구, 기술요구, 일정, 산출물, 평가기준, 제약사항
- **부문별 처리**:
  - 1부문 (일반): 템플릿 초안 (사용자 수정)
  - 2부문 (구축기술): AI 직접 작성 ⭐ 핵심
  - 3부문 (업무): AI 직접 작성 ⭐ 핵심
  - 4부문 (관리): 템플릿 초안 (사용자 수정)
  - 5부문 (교육): 템플릿 초안 (사용자 수정)

## Where to find domain docs

- **CONTEXT.md**: Project root — comprehensive domain definitions, terminology, business rules
- **docs/adr/ADR-001-rag-strategy.md**: Why and how we chose RAG over fine-tuning
- **docs/adr/ADR-002-part-based-generation.md**: Why we generate parts 2&3 via AI and parts 1,4,5 via templates
- **docs/adr/ADR-003-two-minute-slo.md**: Why we target 2-3 minute generation time and trade-offs

## Adding new ADRs

When making architectural decisions:
1. Create `docs/adr/ADR-NNN-brief-title.md`
2. Use the ADR template format (Status, Context, Decision, Consequences)
3. Link from relevant `CONTEXT.md` sections
4. Update this file if layout changes

## Editing domain docs

When updating domain knowledge:
- Edit `CONTEXT.md` directly for terminology, business rules, or process changes
- Create new ADRs for architectural decisions
- Keep terminology consistent across all domain docs
- Link ADRs from `CONTEXT.md` for traceability

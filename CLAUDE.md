# BidHub: AI 기반 제안서 자동 생성 플랫폼

**프로젝트 이름**: BidHub (빗허브)  
**팀**: 카드데이터허브팀 (DW)  
**저장소**: https://github.com/july5087/spec-example  
**상태**: MVP 개발 중 (3주 일정)

## 개요

BidHub는 AI와 RAG 기반으로 SI 제안서 작성 프로세스를 자동화하는 플랫폼입니다.

**핵심 기능**:
- RFP(제안요청서) 자동 분석
- 유사 참고사례 AI 검색 (RAG)
- 농협 표준 형식의 45장 PPT 자동 생성
- AI-사용자 협업형 수정
- 제안서 품질 평가 & 갭분석

**기대 효과**:
- 제안서 작성 공수 40% 이상 단축
- 우수 사례 기반 품질 향상
- 경험도 편차 해소

---

## 기술 스택

| 계층 | 기술 |
|------|------|
| **Frontend** | Next.js + TypeScript |
| **Backend** | Python FastAPI |
| **AI Model** | Claude API (Opus) |
| **Vector DB** | PostgreSQL + pgvector |
| **Cache** | Redis |
| **Infra** | AWS (EC2, RDS, S3) |

---

## 팀 구성

- **Backend/AI**: 백승한 (카드데이터허브팀)
- **Frontend**: 이주현 (카드데이터허브팀)

---

## Agent skills

### Issue tracker

GitHub Issues를 사용하며, 외부 PR도 이슈와 동일하게 트리에이지됩니다. See `docs/agents/issue-tracker.md`.

### Triage labels

5가지 표준 라벨 사용: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

단일 컨텍스트: 저장소 루트의 `CONTEXT.md` + `docs/adr/`. See `docs/agents/domain.md`.

---

## 주요 문서

- `PRD.md` — Product Requirements Document
- `CONTEXT.md` — 도메인 컨텍스트 및 용어 정의
- `docs/adr/` — 아키텍처 결정 기록

---

## 개발 일정

- **Week 1 (Day 1-7)**: 백엔드 기초 & RAG 준비
- **Week 2 (Day 8-14)**: AI 초안 생성 (2, 3부문)
- **Week 3 (Day 15-21)**: PPT 생성 & 통합 & E2E 테스트

---

## 성공 기준 (MVP)

- ✅ E2E 파이프라인: RFP 업로드 → 45장 PPT 생성 완료
- ✅ 생성 시간: 2-3분 이내
- ✅ 슬라이드 구성: 농협 표준 목차 완전 적용
- ✅ 콘텐츠 품질: 2, 3부문이 사용 가능한 수준
- ✅ PPT 다운로드: PowerPoint에서 열기 및 수정 가능

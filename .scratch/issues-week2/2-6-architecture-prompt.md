---
title: 2-6. 시스템 아키텍처 & 기술스택 프롬프트 & 생성
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: 2-5
user_stories: [US#3, US#8]
---

## What to build

RFP의 기술 요구사항과 참고 제안서 패턴을 기반으로 시스템 아키텍처 및 기술스택을 제안하는 프롬프트를 개발합니다.

## Acceptance criteria

- [ ] 아키텍처 프롬프트 작성 (프론트엔드, 백엔드, DB, 인프라 구분)
- [ ] 기술스택 추천 프롬프트 작성 (Python/Node.js, React/Vue 등)
- [ ] RFP 데이터 및 참고사례 활용
- [ ] 아키텍처 다이어그램 생성 (텍스트 기반 Mermaid 형식)
- [ ] `/generate-tech-section-2` API 구현
- [ ] 생성 결과 DB 저장
- [ ] E2E 테스트: 아키텍처 제안 생성 확인

## Blocked by

- 2-5

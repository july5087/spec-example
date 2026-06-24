---
title: 2-10. 업무 이해도 & 요구사항 분석 프롬프트
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: [1-6, 2-4]
user_stories: [US#9]
---

## What to build

RFP의 비즈니스 요구사항을 분석하여 업무 프로세스 이해도와 상세한 요구사항 분석 결과를 생성하는 프롬프트를 개발합니다.

E2E로 작동하는 `/generate-business-section-1` 엔드포인트를 만들어, RFP 분석 데이터 입력 → Claude 생성 → 2장 분량 텍스트 출력까지 검증합니다.

## Acceptance criteria

- [ ] 업무 이해도 프롬프트 작성 (현업 프로세스 분석)
- [ ] 요구사항 분석 프롬프트 작성 (기능/비기능 요구사항 세분화)
- [ ] RFP 데이터 활용
- [ ] `/generate-business-section-1` API 구현
- [ ] 2장 분량 생성
- [ ] E2E 테스트: 업무 이해도 생성 확인

## Blocked by

- 1-6
- 2-4

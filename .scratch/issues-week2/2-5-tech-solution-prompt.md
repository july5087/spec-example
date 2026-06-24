---
title: 2-5. 기술/성능 구현 방안 프롬프트 & 생성
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: [1-6, 2-4]
user_stories: [US#3, US#8]
---

## What to build

RFP의 기능/성능 요구사항을 분석하여 구현 방안을 생성하는 Claude 프롬프트를 개발합니다.

E2E로 작동하는 `/generate-tech-section-1` 엔드포인트를 만들어, RFP 분석 데이터 입력 → Claude 생성 → 텍스트 출력까지 검증합니다.

## Acceptance criteria

- [ ] 기술/성능 프롬프트 작성 (한글 최적화)
- [ ] RFP 분석 데이터 (기능요구, 기술요구) 활용
- [ ] 참고 제안서 패턴 학습 (선택사항)
- [ ] 구현 방안을 3장 분량의 텍스트로 생성
- [ ] `/generate-tech-section-1` API 구현
- [ ] 생성 결과를 DB에 저장
- [ ] E2E 테스트: RFP 데이터 입력 → 기술방안 텍스트 생성 확인
- [ ] 품질 검증: 생성된 텍스트가 요구사항을 반영했는지 확인

## Blocked by

- 1-6
- 2-4

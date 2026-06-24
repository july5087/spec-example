---
title: P1-1. 협업형 수정 API (슬라이드 재작성 요청)
status: needs-triage
labels: [needs-triage]
created_at: 2026-06-24
week: phase1
blocked_by: 3-7
user_stories: [US#15, US#16]
---

## What to build

사용자의 자유로운 요청에 따라 특정 슬라이드를 재작성하는 API를 구현합니다.

예: "기술 방안을 더 상세히", "일정을 3개월 단축하는 방법", "보안 요구사항 추가"

## Acceptance criteria

- [ ] `/refine-slide/{slide_index}` API 엔드포인트 구현
- [ ] 사용자 요청 입력 (자유 텍스트)
- [ ] 해당 슬라이드의 콘텐츠 + 요청을 Claude에 전달
- [ ] Claude로 개선된 슬라이드 콘텐츠 생성
- [ ] 생성 결과 반환 (원본 vs 개선안 비교)
- [ ] 여러 번 반복 수정 가능
- [ ] E2E 테스트: 요청 입력 → 슬라이드 재작성

## Blocked by

- 3-7

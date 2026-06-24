---
title: 3-5. python-pptx + Jinja2로 동적 PPT 조립
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 3
blocked_by: [3-1, 3-2, 3-3, 2-5, 2-10]
user_stories: [US#3, US#4]
---

## What to build

모든 섹션(1-5부문, 2-3부문 AI 생성 콘텐츠, 표지/가격)을 하나의 45장 PPT로 조립합니다.

E2E로 작동하는 `/generate-proposal` 엔드포인트를 만들어, 전체 파이프라인을 통과한 데이터를 최종 PPT로 변환합니다.

## Acceptance criteria

- [ ] Jinja2 템플릿 설계 (각 섹션의 텍스트 치환 규칙)
- [ ] 템플릿 + 콘텐츠 데이터 조합 로직
- [ ] 45장 전체 PPT 동적 생성
- [ ] 한글 폰트/레이아웃 정교화
- [ ] `/generate-proposal` API 구현 (입력: 분석 결과, 출력: PPT 파일)
- [ ] 생성된 PPT 검증 (45장 맞는지, 모든 콘텐츠 포함되었는지)
- [ ] E2E 테스트: 전체 파이프라인 → 45장 PPT 생성

## Blocked by

- 3-1
- 3-2
- 3-3
- 2-5
- 2-10

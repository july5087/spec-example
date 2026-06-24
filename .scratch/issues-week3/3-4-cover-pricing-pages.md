---
title: 3-4. 표지/목차/가격 페이지 자동 생성
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 3
blocked_by: 1-1
user_stories: [US#11]
---

## What to build

제안서 표지, 목차, 가격 제안 페이지를 자동으로 생성합니다.

- 표지 (1장): 프로젝트명, 제안사, 날짜
- 목차 (1장): 45장 전체 목차 자동 생성
- 가격 (2장): 비용 내역, 조건

## Acceptance criteria

- [ ] 표지 페이지 템플릿 (프로젝트명, 로고, 날짜 자동 입력)
- [ ] 목차 페이지 자동 생성 (모든 슬라이드 제목 수집)
- [ ] 가격 페이지 템플릿 (M/M 계산, 장비비 등)
- [ ] python-pptx로 4장 생성 로직 구현
- [ ] 동적 데이터 입력 (프로젝트명, 비용 정보 등)
- [ ] 로컬 테스트: 4장 자동 생성 확인

## Blocked by

- 1-1

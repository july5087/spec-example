---
title: 3-7. 전체 E2E 파이프라인 통합
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 3
blocked_by: 3-6
user_stories: [US#1, US#2, US#3, US#4]
---

## What to build

RFP 업로드부터 PPT 다운로드까지의 전체 E2E 파이프라인을 통합하고 검증합니다.

입력: RFP PDF 파일
출력: 45장 완성된 PPT 파일
목표: 2-3분 내에 완료

## Acceptance criteria

- [ ] 전체 API 엔드포인트 체인 통합 (업로드 → 분석 → 검색 → 생성 → 다운로드)
- [ ] 비동기 작업 처리 (FastAPI asyncio)
- [ ] 진행상황 추적 API (`GET /proposal/{id}/status`)
- [ ] 에러 처리 및 롤백 로직
- [ ] 로깅 및 모니터링
- [ ] 성능 최적화 (병렬 처리 등)
- [ ] E2E 테스트: 짝짓은 RFP → 45장 PPT 생성 확인 (2-3분)

## Blocked by

- 3-6

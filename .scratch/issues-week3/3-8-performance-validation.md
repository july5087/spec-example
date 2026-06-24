---
title: 3-8. 성능 검증: 2-3분 이내 45장 생성
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 3
blocked_by: 3-7
user_stories: []
---

## What to build

E2E 파이프라인의 성능을 검증합니다. 목표: RFP 업로드 → 45장 PPT 완성이 2-3분 내에 완료되어야 합니다.

## Acceptance criteria

- [ ] 성능 벤치마크 테스트 (짝짓은 RFP 1건 사용)
- [ ] 각 단계별 소요 시간 측정:
  - RFP 분석: < 30초
  - RAG 검색: < 10초
  - AI 작성 (2부문): < 60초
  - AI 작성 (3부문): < 30초
  - PPT 생성: < 30초
  - 총 합계: < 3분
- [ ] 병목 지점 식별 및 최적화
- [ ] 리소스 사용량 모니터링 (CPU, 메모리, 토큰 비용)
- [ ] 성능 리포트 작성

## Blocked by

- 3-7

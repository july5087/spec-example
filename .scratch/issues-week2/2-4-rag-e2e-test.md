---
title: 2-4. RAG 엔드포인트 E2E 테스트
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: 2-3
user_stories: [US#2]
---

## What to build

RAG 검색 엔드포인트의 전체 동작을 E2E로 테스트합니다.

입력 RFP → 분석 → 임베딩 → 검색 → 응답까지의 전체 경로가 정상적으로 작동하는지 검증합니다.

## Acceptance criteria

- [ ] E2E 테스트 케이스 작성 (pytest 또는 유사 프레임워크)
- [ ] 테스트: 대상 RFP 입력 → 검색 결과 반환 확인
- [ ] 검색 결과가 실제 참고 사례와 일치하는지 확인
- [ ] 신뢰도 스코어가 합리적인 범위인지 확인 (0~1)
- [ ] 메타데이터가 모두 포함되었는지 확인
- [ ] 에러 케이스 테스트 (유효하지 않은 RFP, 검색 실패 등)
- [ ] 성능 테스트 (검색 시간 < 2초)
- [ ] 테스트 리포트 생성

## Blocked by

- 2-3

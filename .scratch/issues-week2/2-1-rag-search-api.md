---
title: 2-1. 벡터 유사도 검색 API 구현
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: 1-9
user_stories: [US#2]
---

## What to build

대상 RFP의 임베딩을 생성하고 벡터DB에서 가장 유사한 참고 사례를 검색하는 API를 구현합니다.

E2E로 작동하는 `/search-similar-rfp` 엔드포인트를 만들어, RFP 입력 → 임베딩 생성 → 유사도 검색 → 참고 사례 반환까지 검증합니다.

## Acceptance criteria

- [ ] 대상 RFP 텍스트의 임베딩 생성
- [ ] pgvector를 사용한 코사인 유사도 검색 쿼리 작성
- [ ] `/search-similar-rfp` API 엔드포인트 구현
- [ ] 가장 유사한 참고 사례 1건 반환
- [ ] 검색 결과에 유사도 스코어 포함
- [ ] 에러 처리 (검색 실패, 참고 데이터 없음 등)
- [ ] E2E 테스트: 대상 RFP 입력 → 참고 사례 검색 확인

## Blocked by

- 1-9

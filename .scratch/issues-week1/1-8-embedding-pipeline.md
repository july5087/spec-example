---
title: 1-8. 텍스트 임베딩 생성 & 벡터DB 저장 파이프라인
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: [1-2, 1-7]
user_stories: []
---

## What to build

텍스트를 입력받아 임베딩을 생성하고 PostgreSQL의 pgvector에 저장하는 전체 파이프라인을 구현합니다.

E2E로 작동하는 `/embed-text` 엔드포인트를 만들어, 텍스트 입력 → 임베딩 생성 → 벡터DB 저장까지 검증합니다.

## Acceptance criteria

- [ ] 텍스트 → 임베딩 생성 함수 구현
- [ ] pgvector를 사용한 벡터 저장 쿼리 작성
- [ ] `/embed-text` API 엔드포인트 구현
- [ ] 배치 임베딩 처리 (여러 텍스트 동시 처리)
- [ ] 메타데이터와 함께 저장 (원본 텍스트, 문서 ID 등)
- [ ] 에러 처리 및 로깅
- [ ] E2E 테스트: 텍스트 입력 → 임베딩 생성 → DB 저장 확인

## Blocked by

- 1-2
- 1-7

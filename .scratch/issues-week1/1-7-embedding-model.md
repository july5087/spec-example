---
title: 1-7. 한글 특화 임베딩 모델 통합 (KoE5/KoSimCSE)
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: [1-2, 1-3]
user_stories: []
---

## What to build

한글에 최적화된 임베딩 모델(KoE5 또는 KoSimCSE)을 FastAPI에 통합합니다.

이후 RFP와 과거 제안서를 벡터로 변환하여 유사도 검색을 수행할 기반을 마련합니다.

## Acceptance criteria

- [ ] 한글 특화 임베딩 모델 선택 및 다운로드 (KoE5 또는 KoSimCSE)
- [ ] 임베딩 모델 로드 및 캐싱 구현 (성능 최적화)
- [ ] 간단한 텍스트 입력 → 벡터 출력 함수 구현
- [ ] 벡터 차원 및 데이터 타입 확인 (pgvector 호환성)
- [ ] 에러 처리 (모델 로드 실패, 메모리 부족 등)
- [ ] 로컬 테스트: 샘플 텍스트 임베딩 생성 및 차원 확인

## Blocked by

- 1-2
- 1-3

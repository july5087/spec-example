---
title: 1-9. 참고 RFP-제안서 쌍 1건 로드 & 임베딩
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: [1-8]
user_stories: [US#12, US#13]
---

## What to build

데모용 참고 RFP-제안서 쌍 1건(예: 농협 클라우드 마이그레이션)을 로드하고, RFP 텍스트를 임베딩하여 벡터DB에 저장합니다.

이를 통해 Week 2의 RAG 검색 기능을 테스트할 수 있는 기반을 마련합니다.

## Acceptance criteria

- [ ] 데모용 참고 RFP 파일 준비 (PDF 형식)
- [ ] 참고 제안서 메타데이터 준비 (프로젝트명, 도메인, 기술스택 등)
- [ ] 참고 RFP 텍스트 추출 및 임베딩 생성
- [ ] 임베딩을 벡터DB (reference_cases 테이블)에 저장
- [ ] 저장된 참고 데이터 조회 API 구현 (`GET /reference-cases`)
- [ ] E2E 검증: 참고 데이터 로드 → 임베딩 저장 → 조회 가능 확인
- [ ] 신뢰도 스코어 계산 로직 준비 (Week 2에서 사용)

## Blocked by

- 1-8

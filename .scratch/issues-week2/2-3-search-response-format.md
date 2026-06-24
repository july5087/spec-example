---
title: 2-3. 검색 결과 응답 포맷 & 메타데이터 추가
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 2
blocked_by: 2-2
user_stories: [US#13]
---

## What to build

RAG 검색 결과의 API 응답 포맷을 표준화하고, 참고 사례의 메타데이터(도메인, 기술스택, 프로젝트명 등)를 포함합니다.

사용자가 "어떤 참고 사례를 왜 선택했는지" 투명하게 알 수 있어야 합니다.

## Acceptance criteria

- [ ] API 응답 스키마 정의 (검색 결과, 신뢰도, 메타데이터 포함)
- [ ] 참고 RFP 메타데이터 추가 (프로젝트명, 도메인, 기술, 규모, 성공 여부)
- [ ] 선택 이유 자동 생성 (유사도가 높은 항목 설명)
- [ ] 참고 제안서 기본 정보 포함 (장수, 주요 기술방안 요약)
- [ ] 응답 포맷 예시 JSON 작성
- [ ] OpenAPI/Swagger 문서 업데이트
- [ ] E2E 테스트: 응답 포맷 및 메타데이터 검증

## Blocked by

- 2-2

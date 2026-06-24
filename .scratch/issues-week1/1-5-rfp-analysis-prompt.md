---
title: 1-5. RFP 구조화 분석: 8개 항목 추출 프롬프트
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: [1-3, 1-4]
user_stories: [US#5]
---

## What to build

추출된 RFP 텍스트를 Claude API로 분석하여 8개 항목(사업목적, 범위, 기능요구, 기술요구, 일정, 산출물, 평가기준, 제약사항)을 구조화된 형태로 추출합니다.

E2E로 작동하는 `/analyze-rfp` 엔드포인트를 만들어, 텍스트 입력 → Claude 분석 → 구조화된 JSON 출력까지 검증합니다.

## Acceptance criteria

- [ ] RFP 분석 프롬프트 작성 (8개 항목 명시, 한글 최적화)
- [ ] Claude API로 분석 요청 및 응답 파싱
- [ ] 추출 결과를 JSON 형식으로 반환하는 API 엔드포인트 구현
- [ ] 구조화된 데이터 검증 (필수 필드 확인)
- [ ] 분석 결과를 PostgreSQL에 저장
- [ ] E2E 테스트: 샘플 RFP 텍스트 입력 → 8개 항목 추출 확인
- [ ] 프롬프트 품질 검증 (추출 정확도 확인)

## Blocked by

- 1-3
- 1-4

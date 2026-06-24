---
title: P1-3. 갭분석 엔진 (RFP vs PPT 자동 비교)
status: needs-triage
labels: [needs-triage]
created_at: 2026-06-24
week: phase1
blocked_by: 3-7
user_stories: [US#17, US#18, US#19]
---

## What to build

확정된 PPT를 원본 RFP 요구사항과 자동으로 비교하여 충족도를 분석합니다.

## Acceptance criteria

- [ ] `/analyze-gaps/{proposal_id}` API 엔드포인트 구현
- [ ] RFP 요구사항 vs PPT 콘텐츠 매핑
- [ ] Claude로 자동 평가 (충족/부분충족/미충족)
- [ ] 점수 계산 (0-100점, 가중치 기반)
- [ ] 갭 분류 결과 반환
- [ ] 메타데이터 저장 (평가 결과, 점수)
- [ ] E2E 테스트: 갭분석 실행 → 결과 반환

## Blocked by

- 3-7

---
title: P1-4. 갭분석 리포트 생성 (점수 + 개선 권고)
status: needs-triage
labels: [needs-triage]
created_at: 2026-06-24
week: phase1
blocked_by: p1-3
user_stories: [US#17, US#18, US#19]
---

## What to build

갭분석 결과를 시각화한 리포트를 생성합니다. 사용자는 이를 통해 제안서의 강점과 개선할 부분을 명확히 파악할 수 있습니다.

## Acceptance criteria

- [ ] 갭분석 리포트 생성 API
- [ ] 대시보드 시각화:
  - 예상 평가 점수 (0-100)
  - 충족/부분충족/미충족 항목 수
  - 각 요구사항별 충족도
- [ ] AI 개선 권고사항 생성 ("이 항목을 추가하면 +N점")
- [ ] PDF 또는 HTML 리포트 다운로드
- [ ] 액션 리스트 (개선할 항목 체크리스트)
- [ ] E2E 테스트: 리포트 생성 → 다운로드 확인

## Blocked by

- P1-3

---
title: 3-6. 최종 PPT 검증 & S3 저장
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 3
blocked_by: 3-5
user_stories: [US#4]
---

## What to build

생성된 PPT를 검증하고 AWS S3에 저장하여 사용자가 다운로드할 수 있도록 합니다.

## Acceptance criteria

- [ ] PPT 파일 검증 (손상 없음, 45장 맞음, 모든 슬라이드 정상)
- [ ] AWS S3 클라이언트 설정
- [ ] PPT를 S3에 업로드 (경로: /proposals/{proposal_id}/proposal.pptx)
- [ ] 다운로드 가능한 URL 생성 (pre-signed URL)
- [ ] 메타데이터 저장 (S3 객체 ID, 생성 시간, 파일 크기)
- [ ] PostgreSQL에 PPT 저장 경로 기록
- [ ] E2E 테스트: PPT 생성 → 검증 → S3 저장 → 다운로드 가능 확인

## Blocked by

- 3-5

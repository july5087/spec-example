---
title: 1-4. PDF 파싱 엔진 (PyPDF2 + Langchain)
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: 1-1
user_stories: [US#5]
---

## What to build

대상 RFP(PDF) 파일을 업로드받아 텍스트를 추출하는 PDF 파싱 엔진을 구현합니다.

E2E로 작동하는 `/upload-rfp` 엔드포인트를 만들어, PDF → 텍스트 추출 → DB 저장까지의 전체 경로를 검증합니다.

## Acceptance criteria

- [ ] PDF 파일 업로드 API 엔드포인트 (`POST /upload-rfp`) 구현
- [ ] PyPDF2 또는 pdfplumber로 텍스트 추출
- [ ] Langchain Document 형식으로 변환
- [ ] 추출된 텍스트를 PostgreSQL에 저장
- [ ] 파일 검증 (PDF 형식 확인, 크기 제한 등)
- [ ] 에러 처리 (손상된 PDF, 빈 PDF 등)
- [ ] E2E 테스트: 샘플 PDF 업로드 → 텍스트 추출 확인

## Blocked by

- 1-1

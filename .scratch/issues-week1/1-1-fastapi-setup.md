---
title: 1-1. FastAPI 프로젝트 초기화 & 기본 구조
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: null
user_stories: []
---

## What to build

FastAPI 프로젝트를 초기화하고 BidHub의 기본 API 구조를 설계합니다. 

E2E로 동작하는 간단한 health check 엔드포인트부터 시작하여, 이후 RFP 분석, RAG 검색, PPT 생성 등의 엔드포인트가 추가될 기반을 마련합니다.

## Acceptance criteria

- [ ] FastAPI 프로젝트 폴더 구조 생성 (app/, models/, routes/, services/ 등)
- [ ] 기본 main.py 및 요구 라이브러리 설치 (FastAPI, uvicorn, python-dotenv, etc.)
- [ ] Health check 엔드포인트 (`GET /health`) 구현 및 테스트
- [ ] 환경 변수 설정 파일 (.env.example) 작성
- [ ] 기본 에러 핸들링 구조 구현
- [ ] 로컬에서 서버 실행 및 API 응답 확인 완료

## Blocked by

None - can start immediately

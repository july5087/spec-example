---
title: 1-2. PostgreSQL + pgvector 로컬 개발 환경 셋업
status: ready-for-agent
labels: [ready-for-agent]
created_at: 2026-06-24
week: 1
blocked_by: 1-1
user_stories: []
---

## What to build

PostgreSQL 데이터베이스와 pgvector 확장을 로컬 개발 환경에 셋업합니다. 

RFP 분석 결과, 문서 메타데이터, 임베딩 벡터 등을 저장할 기반 인프라를 구축하고, 기본 테이블 스키마를 정의합니다.

## Acceptance criteria

- [ ] PostgreSQL 로컬 설치 또는 Docker로 컨테이너 실행
- [ ] pgvector 확장 설치 및 활성화
- [ ] 기본 테이블 스키마 정의 (proposals, rfp_analyses, reference_cases 등)
- [ ] FastAPI에서 PostgreSQL 연결 테스트 (sqlalchemy 또는 asyncpg)
- [ ] 환경 변수에 DB 연결 정보 추가
- [ ] 마이그레이션 스크립트 또는 초기화 SQL 작성

## Blocked by

- 1-1

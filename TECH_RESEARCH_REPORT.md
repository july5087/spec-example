# 🔍 농협 AI 제안서 생성 플랫폼 (BidHub) - 기술 문서 조사 리포트

**작성일**: 2026-06-24  
**프로젝트**: BidHub (빗허브) - 농협 표준 매뉴얼 기반 AI 제안서 작성 에이전트 플랫폼 MVP  
**목표**: Spec 문서 기반 구현에 필요한 최신 기술 스택 및 라이브러리 조사

---

## 📋 Executive Summary

BidHub의 3주 MVP 구현을 위해 다음 **6개 핵심 기술 영역**에서 최신 문서/라이브러리가 필요합니다:

| 영역 | 핵심 라이브러리 | 버전 | 우선순위 | 상태 |
|------|-----------------|------|---------|------|
| **Backend API** | FastAPI | 0.104+ | ⭐⭐⭐ | 필수 |
| **RAG 엔진** | Langchain | 0.1.14+ | ⭐⭐⭐ | 필수 |
| **PDF 처리** | PyPDF2, pdfplumber | 4.0+, 0.10+ | ⭐⭐⭐ | 필수 |
| **PPT 생성** | python-pptx | 0.6.23+ | ⭐⭐⭐ | 필수 |
| **임베딩/벡터DB** | pgvector (PostgreSQL) | 0.5+ | ⭐⭐⭐ | 필수 |
| **AI/LLM** | Claude API (Anthropic) | claude-opus | ⭐⭐⭐ | 필수 |
| **Frontend** | Next.js, TypeScript | 14.0+, 5.3+ | ⭐⭐ | 부가 |
| **Template 엔진** | Jinja2 | 3.1+ | ⭐⭐ | 필수 |
| **데이터베이스** | PostgreSQL, psycopg2 | 15+, 2.9+ | ⭐⭐ | 필수 |
| **캐싱** | Redis, redis-py | 7+, 5.0+ | ⭐ | 선택 |

---

## 1️⃣ Backend API: FastAPI

### 📌 개요
- **용도**: REST API 서버, RFP 분석 엔진, PPT 생성 오케스트레이션
- **선택 이유**: 비동기 지원, 타입 힌팅, Claude API 통합 용이
- **최신 버전**: 0.104.1 (2024년 6월)

### 🔧 필수 학습 항목

#### 1. 기본 설정 (Day 1-2)
```
- 프로젝트 초기화 및 폴더 구조
- Uvicorn 서버 설정
- CORS, 미들웨어 설정
- 환경 변수 관리 (.env, python-dotenv)
```

#### 2. 비동기 처리 (Day 3-5)
```
- async/await 패턴 (Python asyncio)
- FastAPI에서의 비동기 엔드포인트 작성
- 동시 Claude API 호출 (병렬화)
- 진행상황 추적 (BackgroundTasks, WebSocket)
```

#### 3. 파일 업로드 처리 (Day 6-7)
```
- UploadFile 타입 핸들링
- 멀티파트 폼 데이터 처리
- 임시 파일 저장 및 스트리밍
- 파일 유효성 검사
```

#### 4. 에러 핸들링 & 로깅 (Day 8)
```
- HTTPException, custom exceptions
- 구조화된 로깅 (Python logging)
- 요청/응답 로깅
- 타임아웃 처리
```

### 📚 주요 문서 링크
- **공식 문서**: https://fastapi.tiangolo.com/
- **비동기 가이드**: https://fastapi.tiangolo.com/async-sql-databases/
- **파일 업로드**: https://fastapi.tiangolo.com/tutorial/request-files/
- **의존성 주입**: https://fastapi.tiangolo.com/tutorial/dependencies/

### 💡 BidHub 구현 포인트
```python
# 예: 비동기 RFP 분석 엔드포인트
@app.post("/analyze-rfp")
async def analyze_rfp(file: UploadFile = File(...)):
    # 1. 파일 저장
    contents = await file.read()
    
    # 2. Claude API와 병렬 호출 (asyncio.gather)
    analysis = await asyncio.gather(
        analyze_with_claude(contents),  # RFP 분석
        extract_metadata(contents),      # 메타데이터 추출
    )
    
    return {"analysis": analysis}
```

---

## 2️⃣ RAG 엔진: Langchain

### 📌 개요
- **용도**: PDF/PPT 문서 임베딩, 벡터 검색, 유사도 스코어 계산
- **선택 이유**: Claude API 통합, 한글 임베딩 지원, RAG 파이프라인 추상화
- **최신 버전**: 0.1.14+ (2024년 6월)

### 🔧 필수 학습 항목

#### 1. 문서 로더 (Day 3-4)
```
- PyPDFLoader: PDF 파싱
- Document 객체 구조
- 청킹 전략 (chunk size, overlap)
- 메타데이터 추출
```

#### 2. 임베딩 모델 (Day 5-6)
```
- OpenAIEmbeddings (기본)
- HuggingFaceEmbeddings (한글 최적)
  → KoE5, KoSimCSE 추천
- 임베딩 비용 최적화
- 임베딩 캐싱
```

#### 3. 벡터 스토어 (Day 7-8)
```
- Langchain에서 PostgreSQL pgvector 연동
  → from langchain.vectorstores.pgvector import PGVector
- 문서 저장 및 인덱싱
- 신뢰도 스코어 기반 필터링
```

#### 4. 검색 및 RAG 체인 (Day 9-10)
```
- 유사도 검색 (similarity_search)
- MMR(Maximal Marginal Relevance) 검색
- 통합 RAG 체인 (RetrievalQA)
- 출처 추적 (metadata 활용)
```

### 📚 주요 문서 링크
- **공식 문서**: https://python.langchain.com/docs/
- **문서 로더**: https://python.langchain.com/docs/modules/data_connection/document_loaders/
- **임베딩**: https://python.langchain.com/docs/modules/data_connection/text_embedding/
- **벡터 스토어**: https://python.langchain.com/docs/modules/data_connection/vectorstores/
- **한글 임베딩**: https://huggingface.co/models?language=ko (KoE5, KoSimCSE)

### 💡 BidHub 구현 포인트
```python
# 예: Langchain RAG 파이프라인
from langchain.document_loaders import PyPDFLoader
from langchain.embeddings.huggingface import HuggingFaceEmbeddings
from langchain.vectorstores.pgvector import PGVector

# 1. PDF 로드 및 청킹
loader = PyPDFLoader("reference_rfp.pdf")
docs = loader.load_and_split(chunk_size=1000, chunk_overlap=100)

# 2. 한글 최적 임베딩
embeddings = HuggingFaceEmbeddings(model_name="ko-e5-base")

# 3. 벡터DB 저장
db = PGVector.from_documents(
    docs, 
    embeddings,
    connection_string="postgresql+psycopg2://..."
)

# 4. 검색 (신뢰도 스코어 포함)
retriever = db.as_retriever(
    search_kwargs={"k": 1, "score_threshold": 0.7}
)
```

---

## 3️⃣ PDF 처리: PyPDF2 + pdfplumber

### 📌 개요
- **용도**: RFP(PDF) 텍스트 추출, 구조 분석
- **PyPDF2**: PDF 분할/병합, 메타데이터
- **pdfplumber**: 테이블/레이아웃 추출 (더 정확)
- **최신 버전**: PyPDF2 4.0+, pdfplumber 0.10+

### 🔧 필수 학습 항목

#### 1. 텍스트 추출 (Day 3)
```
- PDF 페이지 순회
- 텍스트 추출 (PyPDF2 vs pdfplumber 비교)
- 인코딩 문제 처리
- OCR 필요 여부 판단
```

#### 2. 레이아웃 분석 (Day 4-5)
```
- pdfplumber로 테이블 추출
- 이미지 검출
- 페이지 구조 파악
- 텍스트 좌표 정보 활용
```

#### 3. 메타데이터 추출 (Day 6)
```
- PDF 정보 (제목, 저자, 생성일)
- 페이지 수, 크기
- 암호화 여부
```

### 📚 주요 문서 링크
- **PyPDF2**: https://github.com/py-pdf/PyPDF2
- **pdfplumber**: https://github.com/jsvine/pdfplumber
- **PyPDF2 Docs**: https://pypdf.readthedocs.io/

### 💡 BidHub 구현 포인트
```python
# 예: RFP PDF 분석
import pdfplumber

with pdfplumber.open("target_rfp.pdf") as pdf:
    for page_num, page in enumerate(pdf.pages):
        # 텍스트 추출
        text = page.extract_text()
        
        # 테이블 추출 (있으면)
        tables = page.extract_tables()
        
        # 메타데이터
        print(f"Page {page_num}: {page.width}x{page.height}")
```

---

## 4️⃣ PPT 생성: python-pptx + Jinja2

### 📌 개요
- **python-pptx**: PPT 파일 생성/편집, 슬라이드 조작
- **Jinja2**: PPT 슬라이드 템플릿 엔진
- **목표**: 고정 템플릿(45장) 기반 동적 PPT 생성
- **최신 버전**: python-pptx 0.6.23+, Jinja2 3.1+

### 🔧 필수 학습 항목

#### 1. PPT 기본 구조 (Day 8-9)
```
- Presentation, Slide, Shape 객체
- 슬라이드 레이아웃 (마스터 슬라이드)
- 기본 template.pptx 생성
- 슬라이드 추가 및 제거
```

#### 2. 콘텐츠 삽입 (Day 10-11)
```
- 텍스트 박스 추가
- 텍스트 포매팅 (폰트, 크기, 색상)
- 도형, 테이블, 차트 추가
- 이미지 삽입
```

#### 3. 템플릿 기반 생성 (Day 12-14)
```
- 기본 템플릿 설계 (45장)
- Jinja2로 템플릿 렌더링
- 동적 콘텐츠 치환
- 부문별 슬라이드 구성
```

#### 4. 고급 기법 (Day 15)
```
- 마스터 슬라이드 커스터마이징
- 테마 색상 적용
- 문서 속성 설정
- 파일 압축 및 최적화
```

### 📚 주요 문서 링크
- **python-pptx 공식**: https://python-pptx.readthedocs.io/
- **기본 튜토리얼**: https://python-pptx.readthedocs.io/user/quickstart.html
- **슬라이드 레이아웃**: https://python-pptx.readthedocs.io/user/slides.html
- **Jinja2 공식**: https://jinja.palletsprojects.com/

### 💡 BidHub 구현 포인트
```python
# 예: 템플릿 기반 PPT 생성 (Day 17)
from pptx import Presentation
from pptx.util import Inches, Pt
import json

# 1. 고정 템플릿 로드
prs = Presentation('template_45slides.pptx')

# 2. JSON 형식 콘텐츠 준비
content = {
    "부문1": {
        "슬라이드1": {"제목": "...", "본문": "..."},
        "슬라이드2": {...},
    },
    ...
}

# 3. 각 슬라이드 채우기
for slide_idx, slide in enumerate(prs.slides):
    # 슬라이드 ID에 해당하는 콘텐츠 찾기
    content_data = get_content_by_slide_index(slide_idx, content)
    
    # 텍스트 박스 채우기
    for shape in slide.shapes:
        if shape.has_text_frame:
            shape.text = content_data.get(shape.name, "")

# 4. 저장
prs.save('generated_proposal_45slides.pptx')
```

---

## 5️⃣ 벡터DB: PostgreSQL + pgvector

### 📌 개요
- **PostgreSQL**: 관계형 DB + 벡터 확장
- **pgvector**: PostgreSQL 벡터 검색 플러그인
- **용도**: 임베딩 저장, 유사도 검색, 메타데이터 관리
- **최신 버전**: PostgreSQL 15+, pgvector 0.5+

### 🔧 필수 학습 항목

#### 1. pgvector 설치 & 설정 (Day 1-2)
```
- PostgreSQL 설치
- pgvector 확장 설치 (CREATE EXTENSION vector)
- 벡터 타입 설정 (dimension 설정)
- 인덱스 생성 (IVFFlat, HNSW)
```

#### 2. 테이블 스키마 설계 (Day 2-3)
```
- documents 테이블 (메타데이터)
  - id, content, embedding (vector), 
  - source_type, created_at
- reference_rfps 테이블
- embeddings 캐시 테이블
```

#### 3. Python 연동 (Day 4-5)
```
- psycopg2 / psycopg3 연결
- SQLAlchemy ORM (선택)
- 벡터 삽입 및 검색 쿼리
- 신뢰도 스코어 계산 (cosine similarity)
```

#### 4. 성능 최적화 (Day 6-7)
```
- 인덱스 생성 전략
- 배치 삽입
- 쿼리 최적화
- 백업 및 복구
```

### 📚 주요 문서 링크
- **pgvector GitHub**: https://github.com/pgvector/pgvector
- **PostgreSQL 공식**: https://www.postgresql.org/docs/
- **psycopg2**: https://www.psycopg.org/
- **SQLAlchemy**: https://docs.sqlalchemy.org/

### 💡 BidHub 구현 포인트
```python
# 예: pgvector를 이용한 유사도 검색
import psycopg2
from pgvector.psycopg2 import register_vector

conn = psycopg2.connect("dbname=bidhub user=postgres")
register_vector(conn)

# 1. 임베딩 저장
with conn.cursor() as cur:
    cur.execute(
        "INSERT INTO documents (content, embedding) VALUES (%s, %s)",
        (text_content, embedding_vector)
    )

# 2. 유사도 검색 (Top-1)
with conn.cursor() as cur:
    cur.execute(
        """
        SELECT content, embedding <-> %s as distance
        FROM documents
        ORDER BY embedding <-> %s
        LIMIT 1
        """,
        (query_embedding, query_embedding)
    )
    result = cur.fetchone()
```

---

## 6️⃣ AI/LLM: Claude API

### 📌 개요
- **모델**: claude-opus (최신, 성능 최고)
- **용도**: 
  - RFP 분석 (구조화)
  - 2,3부문 제안서 작성 (기술방안, 업무 계획)
  - 협업형 수정 (사용자 대화)
  - 갭분석 (점수 계산, 미충족 항목 식별)
- **최신 버전**: Claude 3.5 (2024년 6월)
- **API 비용**: 월 $40-50 (예상)

### 🔧 필수 학습 항목

#### 1. API 기본 설정 (Day 1-2)
```
- API 키 발급 및 관리 (.env)
- python-sdk 설치 (anthropic)
- 기본 메시지 API 호출
- 에러 처리 (RateLimitError, InvalidRequestError)
```

#### 2. 프롬프트 엔지니어링 (Day 3-7)
```
- 한글 특화 프롬프트 작성
  → 농협/IT 도메인 용어 사전 포함
  → Few-shot 예제 포함
- RFP 분석 프롬프트 (8개 항목 추출)
- 기술방안 작성 프롬프트 (2부문)
- 업무 계획 작성 프롬프트 (3부문)
```

#### 3. 비용 최적화 (Day 8)
```
- 토큰 사용량 모니터링
- 캐싱 전략 (prompt caching)
- 배치 처리
- 모델 선택 (opus vs sonnet)
```

#### 4. 고급 기능 (Day 9-10)
```
- Tool use (Functions)
  → RFP 분석, 텍스트 생성, 점수 계산
- Streaming (실시간 응답)
- Vision (이미지 분석, 선택)
```

### 📚 주요 문서 링크
- **Claude API 문서**: https://claude.ai/claude-api-docs
- **Python SDK**: https://github.com/anthropics/anthropic-sdk-python
- **프롬프트 가이드**: https://claude.ai/docs/guides/prompt-engineering
- **API 모니터링**: https://console.anthropic.com/

### 💡 BidHub 구현 포인트
```python
# 예: RFP 분석 (Day 4)
from anthropic import Anthropic

client = Anthropic()

# 1. RFP 텍스트 준비
rfp_text = extract_text_from_pdf("target_rfp.pdf")

# 2. 분석 프롬프트
analysis_prompt = f"""
다음 농협 RFP를 분석하고 JSON 형식으로 다음을 추출하세요:
1. 사업 목적
2. 사업 범위
3. 요구 기능
4. 기술 요구사항
5. 구축 일정
6. 산출물
7. 평가 기준
8. 제약사항

RFP 내용:
{rfp_text}

응답 형식:
{{
  "사업목적": "...",
  "범위": {{...}},
  ...
}}
"""

# 3. Claude 호출
response = client.messages.create(
    model="claude-opus",
    max_tokens=4000,
    messages=[
        {"role": "user", "content": analysis_prompt}
    ]
)

analysis_result = response.content[0].text
```

---

## 7️⃣ Frontend: Next.js + TypeScript

### 📌 개요
- **용도**: 파일 업로드, 진행상황 표시, PPT 다운로드
- **선택 이유**: 풀스택 통합, 빠른 개발, 타입 안정성
- **최신 버전**: Next.js 14.0+, TypeScript 5.3+

### 🔧 필수 학습 항목

#### 1. 기본 프로젝트 설정 (Day 1-3)
```
- create-next-app 초기화
- TypeScript 설정
- ESLint, Prettier
- 폴더 구조 (/app, /api, /components)
```

#### 2. API 라우트 (Day 4-5)
```
- Route Handlers (/app/api/*)
- POST /api/upload (파일 업로드)
- GET /api/status (진행상황)
- GET /api/download (PPT 다운로드)
```

#### 3. 컴포넌트 & UI (Day 6-8)
```
- 파일 업로드 폼
- 진행률 표시 (ProgressBar)
- 상태 표시 (Loading, Success, Error)
- 다운로드 버튼
```

#### 4. 상태 관리 (Day 9)
```
- React hooks (useState, useEffect)
- 또는 Zustand (간단한 상태 관리)
- 폼 라이브러리 (React Hook Form)
```

### 📚 주요 문서 링크
- **Next.js 공식**: https://nextjs.org/docs
- **API Routes**: https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- **TypeScript**: https://www.typescriptlang.org/docs/

### 💡 BidHub 구현 포인트
```typescript
// 예: 파일 업로드 엔드포인트
// /app/api/upload/route.ts

import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const formData = await request.formData();
  const file = formData.get('file') as File;
  
  // Backend에 전달
  const backendFormData = new FormData();
  backendFormData.append('file', file);
  
  const response = await fetch(
    'http://localhost:8000/analyze-rfp',
    { method: 'POST', body: backendFormData }
  );
  
  return NextResponse.json(await response.json());
}
```

---

## 8️⃣ 템플릿 엔진: Jinja2

### 📌 개요
- **용도**: PPT 슬라이드 템플릿 렌더링
- **선택 이유**: Python 표준, 강력한 조건/반복, 필터 풍부
- **최신 버전**: 3.1+

### 🔧 필수 학습 항목

#### 1. 기본 문법 (Day 1-2)
```
- 변수 {{ variable }}
- 조건문 {% if %}
- 반복문 {% for %}
- 필터 {{ text | upper }}
```

#### 2. 커스텀 필터 (Day 3)
```
- 사용자 정의 필터 등록
- 날짜 포매팅
- 텍스트 정규화
```

#### 3. PPT 템플릿 설계 (Day 4-5)
```
- 각 슬라이드를 Jinja2 템플릿으로 표현
- JSON 데이터로 부분 채우기
- 동적 슬라이드 수 조절
```

### 📚 주요 문서 링크
- **Jinja2 공식**: https://jinja.palletsprojects.com/

---

## 9️⃣ 데이터베이스: PostgreSQL

### 📌 개요
- **버전**: 15+
- **용도**: 문서 메타데이터, 임베딩, 벡터 검색, 버전 관리
- **필수 확장**: pgvector, uuid-ossp

### 🔧 필수 학습 항목

#### 1. 테이블 설계
```
- documents (id, content, embedding, metadata)
- reference_rfps (title, content, ppt_path)
- analysis_results (rfp_id, result_json)
- proposals (id, rfp_id, slides_json)
```

#### 2. 인덱싱
```
- B-tree 인덱스 (메타데이터)
- pgvector IVFFlat/HNSW 인덱스 (유사도)
```

---

## 🔟 캐싱: Redis (선택)

### 📌 개요
- **용도**: 자주 사용되는 참고사례 캐싱, 세션 저장
- **라이브러리**: redis-py 5.0+
- **기대 효과**: API 호출 30% 감소

---

## 📊 기술 우선순위 & 학습 순서

### Phase 1: 기초 (Day 1-7)
| 순서 | 기술 | 학습 내용 | 예상 일수 |
|------|------|---------|----------|
| 1️⃣ | **FastAPI** | 프로젝트 셋업, 기본 API, 비동기 | 2일 |
| 2️⃣ | **PyPDF2 / pdfplumber** | PDF 파싱, 텍스트 추출 | 2일 |
| 3️⃣ | **Claude API** | API 설정, 기본 호출, 프롬프트 | 2일 |
| 4️⃣ | **PostgreSQL** | DB 설정, 기본 테이블, 연결 | 1일 |

### Phase 2: 핵심 엔진 (Day 8-17)
| 순서 | 기술 | 학습 내용 | 예상 일수 |
|------|------|---------|----------|
| 5️⃣ | **Langchain** | 문서 로더, 임베딩, 벡터 검색 | 3일 |
| 6️⃣ | **pgvector** | 벡터 저장, 유사도 검색, 신뢰도 스코어 | 2일 |
| 7️⃣ | **Claude 고급** | RFP 분석 프롬프트, 기술방안 작성 | 3일 |
| 8️⃣ | **python-pptx** | PPT 기본, 콘텐츠 삽입, 템플릿 | 4일 |
| 9️⃣ | **Jinja2** | 템플릿 문법, 커스텀 필터 | 1일 |

### Phase 3: 통합 (Day 18-21)
| 순서 | 기술 | 학습 내용 | 예상 일수 |
|------|------|---------|----------|
| 🔟 | **Next.js** | UI 기본, API 라우트, 파일 업로드 | 3일 |
| 1️⃣1️⃣ | **통합 테스트** | E2E 파이프라인, 성능 최적화 | 2-3일 |

---

## 🚀 구현 체크리스트

### Backend Setup (Week 1)
- [ ] FastAPI 프로젝트 초기화
- [ ] PostgreSQL + pgvector 설치
- [ ] Claude API 키 발급
- [ ] PyPDF2 / pdfplumber 설치 및 테스트
- [ ] Langchain 환경 설정

### RAG 파이프라인 (Week 1-2)
- [ ] 참고 RFP 1건 임베딩 및 저장
- [ ] 유사도 검색 테스트 (신뢰도 > 0.7)
- [ ] 참고 PPT 분석 (구조 학습)

### PPT 생성 (Week 2)
- [ ] 기본 템플릿(45장) 설계
- [ ] python-pptx로 슬라이드 추가 테스트
- [ ] Jinja2 템플릿 렌더링
- [ ] 동적 콘텐츠 삽입 (JSON → PPT)

### 통합 테스트 (Week 3)
- [ ] E2E 파이프라인 (RFP → PPT)
- [ ] 성능 벤치마크 (2-3분 목표)
- [ ] Frontend UI (업로드, 다운로드)
- [ ] 오류 처리 & 엣지 케이스

---

## 💾 추천 설치 순서

```bash
# 1. 가상 환경
python3 -m venv venv
source venv/bin/activate

# 2. 핵심 라이브러리 (Day 1)
pip install fastapi uvicorn
pip install psycopg2-binary sqlalchemy
pip install anthropic

# 3. PDF 처리 (Day 2-3)
pip install PyPDF2 pdfplumber

# 4. RAG 엔진 (Day 4-5)
pip install langchain langchain-community
pip install -U sentence-transformers

# 5. 벡터DB (Day 6)
pip install pgvector

# 6. PPT 생성 (Day 7-8)
pip install python-pptx Jinja2

# 7. Frontend (Day 9)
npm install -g create-next-app
npx create-next-app@latest bidhub-frontend --typescript
```

---

## 📚 핵심 문서 북마크

### 공식 문서
- FastAPI: https://fastapi.tiangolo.com/
- Langchain: https://python.langchain.com/docs/
- python-pptx: https://python-pptx.readthedocs.io/
- Claude API: https://claude.ai/claude-api-docs
- Next.js: https://nextjs.org/docs
- PostgreSQL: https://www.postgresql.org/docs/

### 추천 튜토리얼
- Real Python FastAPI: https://realpython.com/fastapi-python-web-apis/
- Langchain Course: https://github.com/DataTalksClub/llm-zoomcamp
- PPT with Python: https://realpython.com/python-pptx/

---

## 🎯 핵심 요약

**BidHub MVP (3주)를 위한 최소 학습 범위:**

1. **FastAPI** (비동기 API) ✅
2. **Langchain** (RAG 검색) ✅
3. **Claude API** (텍스트 생성) ✅
4. **python-pptx** (PPT 생성) ✅
5. **PostgreSQL + pgvector** (벡터 검색) ✅

**초과 시간이 있으면:**
6. **Next.js** (Frontend UI 개선)
7. **Redis** (캐싱)

---

**작성 완료**: 2026-06-24 14:30  
**다음 단계**: 기술 문서 스터디 시작 → Day 1부터 구현 착수

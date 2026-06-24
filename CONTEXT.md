# BidHub: Domain Context

**Project**: BidHub — AI 기반 제안서 자동 생성 플랫폼  
**Organization**: 농협 (Nonghyup)  
**Team**: 카드데이터허브팀 (DW)  
**MVP Timeline**: 3주 (21일)

---

## 1. 비즈니스 문제

### 현재 상황
SI팀이 프로젝트 수주를 위해 제안서를 작성하는 데 **일주일 이상** 소요됩니다.

### 핵심 문제점
1. **시간 소모**: 주 1-2건의 프로젝트 제안에 많은 인력과 시간 필요
2. **자산 파편화**: 과거 제안 자산이 분산되어 있어 재사용 어려움
3. **일관성 부족**: 농협 표준 양식을 매번 수작업으로 적용
4. **품질 편차**: 작성자 경험도에 따라 제안서 품질이 불균등

### 비즈니스 영향
- 수주 성공률 저하 (경쟁사 대비 제안서 품질 낮음)
- 팀의 업무 과부하 (야근, 번아웃)
- 기술 입찰 경쟁력 약화

---

## 2. 해결책: BidHub

### 목표
**RFP(제안요청서) 분석부터 최종 PPT 생성까지의 전체 제안서 작성 프로세스 자동화**

### 핵심 가치 제안
- **시간 단축**: 2-3분 내 45장 제안서 자동 생성 (기존 대비 40% 이상 단축)
- **품질 향상**: 우수 사례 기반 RAG로 논리적이고 일관성 있는 제안 구조
- **자산 활용**: 과거 성공 제안 패턴을 AI가 학습하여 신규 제안에 재활용
- **경험 평준화**: 경험 부족 직원도 고품질 제안서 생성 가능

### E2E 파이프라인 (4단계)

**Step 1: RFP 분석**
- 입력: 대상 RFP (PDF)
- 처리: PDF 파싱 → Claude AI로 구조화된 분석
- 출력: 8개 항목 추출
  - 사업목적, 범위, 기능요구, 기술요구, 일정, 산출물, 평가기준, 제약사항

**Step 2: 유사 참고사례 검색 (RAG)**
- 입력: 분석된 RFP 특성
- 처리: 임베딩 생성 → 벡터DB 검색 → 신뢰도 필터링
- 출력: 가장 유사한 참고 RFP-제안서 쌍 (1건)

**Step 3: PPT 동적 생성**
- 입력: RFP 분석 결과 + 참고 제안서 패턴 + 농협 표준 템플릿
- 처리: 부문별 처리 (템플릿 + AI 작성)
- 출력: 45장 PPT (농협 표준 양식)

**Step 4: 협업형 수정 & 갭분석 (부가 기능)**
- 사용자 ↔ AI 대화로 슬라이드 재작성
- RFP vs 제안서 품질 평가 (0-100점)

---

## 3. 주요 용어 정의

### RFP (Request for Proposal, 제안요청서)
- **형식**: PDF
- **의미**: 고객이 제시한 프로젝트 요구사항 문서
- **역할**: AI의 분석 입력 자료
- **예시**: "농협 클라우드 마이그레이션 프로젝트 RFP"

### 제안서 (Proposal)
- **형식**: PPT (PowerPoint)
- **의미**: RFP에 대응하여 회사가 제출하는 솔루션 문서
- **구성**: 45장 (농협 표준 양식)
- **역할**: BidHub의 최종 산출물

### 참고 RFP & 참고 제안서 (Reference pair)
- **의미**: 과거에 실제 수주한 성공 사례
- **관계**: 1:1 짝지음 (각 RFP에 대응하는 제안서 존재)
- **역할**: AI 학습 데이터 (RAG의 검색 대상)
- **관리**: 데이터베이스에 임베딩 저장

### 대상 RFP & 대상 제안서 (Target pair)
- **대상 RFP**: 현재 수주를 위해 사용자가 업로드한 새로운 RFP
- **대상 제안서**: BidHub가 생성해야 할 최종 제안서

### 부문 (Section)
제안서의 5대 섹션 (농협 표준):

| 부문 | 장수 | 설명 | 생성 방식 |
|------|------|------|---------|
| **1부문 (일반)** | 5장 | 제안 개요, 제안사 현황, 유사경험 | 템플릿 초안 |
| **2부문 (구축기술)** ⭐ | 15장 | 기술방안, 아키텍처, 위험대응 | AI 직접 작성 |
| **3부문 (업무)** ⭐ | 8장 | 요구사항 분석, 업무 계획, 기준 준수 | AI 직접 작성 |
| **4부문 (관리)** | 8장 | 조직, 품질, 일정, 보안 | 템플릿 초안 |
| **5부문 (교육)** | 5장 | 교육, 유지보수, 기술이전, 비상대책 | 템플릿 초안 |
| **표지/목차/가격** | 4장 | 문서 메타, 비용 계산 | 자동 생성 |

**핵심**: 2부문과 3부문 (23장, 51%)이 AI의 주요 작성 대상. 시간 단축의 핵심 포인트.

### RAG (Retrieval Augmented Generation, 검색 증강 생성)
- **의미**: 과거 사례를 검색하고, 그 패턴을 학습하여 AI가 신규 내용 생성
- **프로세스**:
  1. 참고 제안서를 텍스트 임베딩으로 변환
  2. 대상 RFP와의 유사도 계산
  3. 가장 유사한 참고 제안서 선택
  4. 그 구조와 스타일을 학습하여 신규 제안서 작성
- **효과**: 할루시네이션 감소, 일관성 있는 제안서 생성

### 템플릿 초안 (Template draft)
- **의미**: 사전에 정의된 슬라이드 구조와 기본 내용
- **특징**: 사용자가 쉽게 수정할 수 있는 형태
- **대상**: 1, 4, 5부문 (기본 정보, 조직도, 일정 등)

### AI 직접 작성 (AI-generated content)
- **의미**: Claude AI가 RFP 분석 결과를 기반으로 작성한 콘텐츠
- **특징**: 고도의 커스터마이징, 근거 있는 내용
- **대상**: 2, 3부문 (기술방안, 업무 계획 등)

### 협업형 수정 (Collaborative refinement)
- **의미**: 사용자가 AI와 대화형으로 제안서 내용 수정
- **예시**:
  - 사용자: "기술 방안을 더 상세히 설명해줄래?"
  - AI: [슬라이드 재작성]
- **효과**: 사용자 요구사항을 반영한 최종 제안서

### 갭분석 (Gap analysis)
- **의미**: 생성된 제안서가 RFP 요구사항을 얼마나 충족했는지 평가
- **결과**:
  - 점수 (0-100점)
  - 충족도 분류 (✓ 충족, △ 부분충족, ✗ 미충족)
  - AI 개선 권고사항
- **효과**: 제안서 품질 향상, 수주 성공률 증대

---

## 4. 기술 아키텍처

### 기술 스택

| 계층 | 기술 | 선택 이유 |
|------|------|---------|
| **Frontend** | Next.js + TypeScript | 빠른 개발, 풀스택 통합, 타입 안정성 |
| **Backend** | Python FastAPI | AI 라이브러리 풍부, 비동기 처리 |
| **AI Model** | Claude API (Opus) | 한글 이해도 우수, 대화형 협업 |
| **Vector DB** | PostgreSQL + pgvector | 문서 메타데이터 + 벡터 인덱싱 |
| **Cache** | Redis | 참고사례 캐싱 (성능 최적화) |
| **Infra** | AWS (EC2, RDS, S3) | 확장성, 보안, 모니터링 |

### E2E 시간축
- **RFP 업로드**: 사용자가 PDF 파일 선택
- **분석 (Day 3-4)**: PDF 파싱 → Claude로 구조화 (수초)
- **검색 (Day 5-7)**: 임베딩 생성 → 벡터DB 검색 (1-2초)
- **생성 (Day 8-17)**: Claude로 2,3부문 작성 + 템플릿 조립 (30-90초)
- **다운로드**: 최종 45장 PPT 다운로드

**목표**: 전체 Step 1-3 완료 = **2-3분 이내**

### 성능 목표

| 지표 | 목표 |
|------|------|
| **생성 시간** | RFP 업로드 → PPT 완성: 2-3분 |
| **API 응답성** | 각 엔드포인트: 500ms 이내 |
| **동시성** | 최소 10명 동시 사용자 |
| **캐싱** | Redis로 API 호출 30% 감소 |

---

## 5. 데이터 모델

### 제안 프로젝트 (Proposal project)
```
{
  id: UUID,
  user_id: UUID,
  project_name: string,
  rfp_file: File (PDF),
  rfp_analysis: {
    business_objective: string,
    scope: string,
    functional_requirements: string,
    technical_requirements: string,
    timeline: string,
    deliverables: string,
    evaluation_criteria: string,
    constraints: string
  },
  reference_case_id: UUID (참고사례 1건),
  generated_ppt_file: File (PowerPoint),
  metadata: {
    domain: string (클라우드, IoT, 빅데이터 등),
    scale: string (소, 중, 대),
    status: string (analyzing, searching, generating, completed)
  },
  created_at: timestamp,
  updated_at: timestamp
}
```

### 참고사례 (Reference case)
```
{
  id: UUID,
  reference_rfp_file: File (PDF),
  reference_proposal_file: File (PowerPoint),
  embedding_vector: vector (pgvector),
  metadata: {
    domain: string,
    scale: string,
    technology_stack: string[],
    success: boolean
  },
  created_at: timestamp
}
```

---

## 6. 비즈니스 규칙

### 제안서 생성 원칙

**✅ 적극 활용**
- 참고 제안서의 구조 (목차, 섹션 배치, 논리 흐름)
- 성공 패턴 (요구사항-해결방안 연결 방식)
- 표현 스타일 (농협/건설 도메인 관용 표현, 기술 언어)

**❌ 엄격히 금지**
- 무단 복사: 참고 제안서 내용의 그대로 복사
- 근거 없는 내용: 정보 없이 임의로 작성
- 부정확한 정보: 확실하지 않은 기술/일정 명시

**⚠️ 조건부 허용**
- 합리적 가정: 정보 부족 시 가정을 명시하고 진행
  - 예: "RFP에 명시되지 않아 일반적인 네트워크 대역폭 200Mbps로 가정"
  - 예: "구축 기한이 명확하지 않아 프로젝트 규모 대비 18개월로 제안"

### 할루시네이션 방지

**신뢰도 필터링** (RAG 검색 결과)
- 유사도 점수 < 임계값 → 사용자에게 명확한 선택지 제시
- 예상 효과: 할루시네이션 85% 이상 방지

**검증 체크리스트** (최종 제안 전)
- 기술 항목 검토했나?
- 견적 검증했나?
- 일정 현실적인가?

---

## 7. 제외 범위 (Out of scope)

### MVP 범위 밖
- ❌ 다국어 지원 (한국어만)
- ❌ 실시간 협업 편집 (개별 작성만)
- ❌ 이메일 전송 기능
- ❌ 다중 표준 매뉴얼 (농협 표준 1개만)
- ❌ 팀 리뷰/승인 워크플로우
- ❌ 자동 Fine-tuning
- ❌ 초대형 RFP 처리 (파일 크기 > 200K 토큰)
- ❌ DOCX/HWP 포맷 (PPT만)

### Phase 2 예정
- 협업형 리뷰/승인 워크플로우
- 제안 데이터 자동화 파이프라인
- HWP/DOCX 다운로드 지원
- 제안서 템플릿 커스터마이징
- 사용자 피드백 기반 AI 모델 개선

---

## 8. 아키텍처 결정 기록 (ADRs)

주요 아키텍처 결정은 `docs/adr/` 에 기록됩니다:

- **ADR-001-rag-strategy**: RAG를 선택한 이유 및 trade-offs
- **ADR-002-part-based-generation**: 부문별 처리 방식 (2,3부문 AI, 1,4,5부문 템플릿)
- **ADR-003-two-minute-slo**: 2-3분 목표 달성 전략

---

## 9. 참고 자료

- **PRD**: `PRD.md` — 전체 Product Requirements Document
- **GitHub Issues**: https://github.com/july5087/spec-example/issues
- **Agent Skills Config**:
  - `docs/agents/issue-tracker.md`
  - `docs/agents/triage-labels.md`
  - `docs/agents/domain.md`

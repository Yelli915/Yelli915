# Status: Active | Yelli915

> 모델의 답변을 원본 데이터와 대조하고 실험으로 오류의 원인을 찾아 개선하는 AI 엔지니어입니다.

[![Naver Blog](https://img.shields.io/badge/Naver_Blog-yelli915-03CF5D?style=for-the-badge&logo=naver&logoColor=white)](https://blog.naver.com/yeri8791)
[![Tistory](https://img.shields.io/badge/Tistory-yelli915-EA5328?style=for-the-badge&logo=tistory&logoColor=white)](https://yelli915.tistory.com/)

---

## Engineering Focus

- 근거 없는 문장은 내보내지 않기: 수율 일탈 CAPA 에이전트에서 검색 결과에 없는 인용은 오류로, 입력에 없는 수치는 "Agent 제안 수치"로 표시하고 근거를 못 찾은 조치는 `제안 보류`로 남깁니다.
- 보여줄 범위를 데이터로 정하기: ReadWith에서 스포일러를 막기 위해 관계 델타를 현재 읽는 이벤트까지만 누적하도록 그래프의 데이터 범위를 나눴습니다.
- 한계 기록하기: 측정하지 못한 항목과 남은 문제는 문서에 남깁니다.

---

## Awards

- 🥇 졸업작품전시회 최우수상 (ReadWith)
- 🏅 의료 빅데이터 분석 경진대회 장려상

---

## Tech Stack

| Category | Tools |
| :--- | :--- |
| AI & Agent | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![LangGraph · LangChain](https://img.shields.io/badge/LangGraph_·_LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) |
| ML & Data | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost · LightGBM · CatBoost](https://img.shields.io/badge/XGBoost_·_LightGBM_·_CatBoost-2E7D32?style=flat-square) ![Optuna](https://img.shields.io/badge/Optuna-3B6EB5?style=flat-square) |
| Backend | ![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 3](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) |
| Frontend | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vue.js 3](https://img.shields.io/badge/Vue.js_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Cytoscape.js](https://img.shields.io/badge/Cytoscape.js-EA5328?style=flat-square) |
| Test & Infra | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |

---

## Projects

### 고형제 수율 일탈 AI — KGMP·SOP 원문을 근거로 CAPA 초안을 쓰는 에이전트
> SKALA 팀 프로젝트 (CreatorCrew) · 담당: 근거 문서 RAG(Qdrant)·인용 검증, CAPA Agent·API(공동), 요구사항 검증 테스트

#### Problem
수율 일탈 1건을 종결하려면 발생보고서 → RCA → CAPA → 유효성 평가 → 완료보고서를 순서대로 쓰고 승인받아야 하며 조치마다 약 400쪽 분량의 KGMP·사내 SOP에서 근거 조항을 찾아 대조해야 함. 문장 생성을 LLM에 그대로 맡기면 원문에 없는 조치나 수치가 보고서에 들어갈 수 있음.

#### Solution
- KGMP·SOP PDF를 본문·표 단위 인용 구절로 바꿔 Qdrant에 적재. 폴더별 내용 해시로 새 컬렉션을 만들고 구절 수를 검증한 뒤 별칭을 옮겨 BE 재시작 없이 근거 문서를 교체
- CAPA Agent(LangGraph): 채택 원인 × 조치 유형(CA·PA)마다 검색 → 작성 → 검증을 최대 3회 반복. 사내 SOP를 먼저, KGMP를 보강용으로 검색
- 인용·수치 검증을 코드로 수행: 검색 결과에 없는 구절 인용은 오류, 입력에 없는 수치는 "Agent 제안 수치"로 표시, 근거를 못 찾은 조치는 `제안 보류`
- 승인 → 조치 수행 기록 대기 → 유효성 평가로 이어지는 상태 흐름, 진행 상황 SSE, 과거 이력 조회 API(기간 오류는 422)
- AI 저장소 테스트는 API 키 없이 메모리 Qdrant와 모의 응답으로 적재·검색·CAPA 검토 흐름을 확인
- 요구사항 TC-01~07 검증 테스트 작성: 정답을 앱 코드에서 가져오지 않고 테스트에 따로 적어 규칙이 틀리면 실패하도록 함. 역할·상태별 권한 조합 전수 확인, 배치 100건 식별자·수율 정합성, k6 동시 50명 조회 P95 3초 기준
- 한계: 근거 검증 일부도 모델이 하므로 승인 전 원문 확인 필요, RCA 비교용 과거 배치 24개는 합성 데이터

Tech: `Python` `FastAPI` `LangGraph` `OpenAI API` `Qdrant` `PostgreSQL` `pytest` `k6`  
Links: [AI Repo](https://github.com/0CreatorCrew/AI) | [BE Repo](https://github.com/0CreatorCrew/BE)  

<br>

### ReadWith — 읽은 위치까지만 등장인물 관계를 보여주는 EPUB 뷰어
> Team Project · 졸업작품전시회 최우수상 · FE 전체 담당 (설계·구현·배포·리팩터링)

#### Problem
책 전체 관계도를 보여주면 아직 읽지 않은 부분의 관계가 드러나 스포일러가 됨. 이벤트 순서가 밀리면 그래프가 실제 읽는 위치와 어긋나고 노드가 많은 책에서는 레이아웃이 느려짐. 사용자가 올린 EPUB의 XHTML을 그대로 렌더하면 스크립트 주입 위험.

#### Solution
- 백엔드의 챕터·이벤트 단위 관계 델타를 현재 읽는 이벤트까지만 누적해 그래프 생성, 책 전체 관계도는 챕터 사이드바로 범위를 분리
- `chapterIndex + blockIndex + offset` locator로 읽기 위치를 저장·재개하고 locator ↔ 진행률 변환과 이벤트 순번 해석을 공용 유틸로 통합
- 겹침 해소를 노드 쌍 전수 비교에서 spatial hash 인접 셀 검사로 바꾸고 증분 갱신 시 새 노드와 1·2-hop 이웃만 이동
- DOMPurify로 XHTML sanitize, 빌드 시 CSP 메타 주입. 토큰 만료 임박 시 선제 갱신, 401이면 1회 재발급 후 재시도
- 뷰어·전체 관계도에 중복되던 그래프 로직을 공용 모듈로 분리(#40, #41). 1차 개편(#38) 배포 오류는 즉시 revert 후 원인 수정해 재적용
- 무료 플랜 백엔드 콜드 스타트(50~90초)를 GitHub Actions 5분 주기 `/health` 핑으로 우회
- 한계: 테스트 코드 없음, 성능 개선 효과 미측정, 리프레시 토큰을 `localStorage`에 저장

Tech: `React 19` `Vite` `Cytoscape.js` `DOMPurify` `Vercel` `GitHub Actions`  
Links: [Live Demo](https://readwith-frontend.vercel.app/) | [Repo](https://github.com/Read-With/Frontend)  

<br>

### KV cache 최적화 기술 평가 — 근거의 일치·상충을 정리하는 Agentic RAG
> SKALA 5인 팀 프로젝트 · 담당: 평가 에이전트(기술조사·TRL 성숙도·도메인 적용성 노드), 검색 품질 측정 스크립트

#### Problem
SW(TurboQuant)와 HW(ITME) 기술을 한 보고서에서 비교하면, 성숙도 기준이 섞이거나 서로 다른 실험 환경의 성능 수치를 그대로 비교하기 쉬움. LLM이 "최신 논문이라 TRL이 낮다"처럼 근거 없는 판단을 쓰거나, 검색되지 않은 문서를 인용할 수 있음.

#### Solution
- 평가 노드 3개(`research`·`maturity`·`domain_assessment`)를 LangGraph 노드로 구현. 노드마다 State에서 자기 필드와 `trace`만 갱신하도록 팀 인터페이스 계약에 맞춤
- TRL 판정 규칙표: TRL 1~9를 구간별 실증 근거(PoC·재현 벤치마크·운영 유사 환경·상용 배포)로 정의하고 "확인된 최고 구간 / 그 근거 / 상위 미도달 이유" 형식으로만 판정
- 가드레일을 프롬프트와 후처리에 반영: CXL 표준과 ITME 아키텍처 성숙도 분리, SW 기술에 HW 수율 기준 적용 금지, 발표 시기로 TRL 가감 금지, 다른 실험 환경의 성능 배수 직접 비교 금지
- 본문에 실제 인용된 청크만 근거로 등록하고 허위 인용이 있으면 노드를 실패로 판정해 trace에 기록. 근거가 없는 항목은 `근거 공백`으로 분리하며 기술 간 결합 효과는 실증과 섞지 않고 `결합 가설`로 따로 서술
- 검색 품질 측정 스크립트: 언어(한·영) × 검색 모드별 Hit@k·MRR@k와, 같은 사실의 한·영 질의가 모두 회수된 비율(완전 회수율) 산출. 같은 페이지의 다른 청크를 정답으로 세면 지표가 부풀려지므로 정답 청크 ID로만 판정
- 평가 노드 3개 단위 테스트 작성
- 한계: 정답 청크 라벨링이 끝나지 않아 검색 품질 수치는 미확정. 같은 코퍼스로 두 번 실행하면 `maturity` 노드는 인용 근거 5건이 같아도 본문 유사도가 0.258로, 주장 문장은 재현되지 않음

Tech: `Python` `LangGraph` `multilingual-e5` `OpenAI API` `pytest`  
Links: [Repo](https://github.com/MK513/kv-cache-rag)

---

## More

- [LocalLink — 지역 공동물류 플랫폼 (B2G2B, MSA)](https://github.com/Yelli915/LocalLink) (팀 → 개인 확장): 정산 완료 이벤트로 신청 상태를 PENDING → ACTIVE로 바꾸고 타임아웃·5xx는 PENDING을 유지해 늦게 온 이벤트로 복구. `UPDATE ... WHERE status = ...` 조건부 갱신으로 같은 이벤트 동시 8건에도 부수효과 1회, 내부 API 토큰 검사와 `X-User-Id` 위조 차단 (Java 21, Spring Boot 3, Spring Cloud, FastAPI, Vue 3, MariaDB, Docker Compose)
- [은행 고객 이탈 예측](https://github.com/Yelli915/dataAnalystic): 결측 대체를 Pipeline 안에 넣고 Test는 마지막 1회만 평가하는 누수 방지 설계, CatBoost 튜닝으로 평균 AUC 0.77 → 0.87
- 의료 빅데이터 분석 경진대회 (장려상): 임상 데이터 결측치·이상치 정제와 클래스 가중치 조정, LightGBM/XGBoost로 소수 위험군 분류
- [한국어 커스텀 토크나이저](https://github.com/Yelli915/NLP) (팀): 순수 Python으로 빈도·Okt·BPE 토크나이저와 vocab 학습을 구현하고 KoBERT 파인튜닝에 연결

---

© 2026 Yelli915. All rights reserved.

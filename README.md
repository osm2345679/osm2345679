# 오상민 (Oh SangMin)

AI 응용과 LLM Agent 서비스 개발을 준비하고 있습니다.
모델을 학습하는 데서 끝내지 않고, 실제로 돌아갈 환경에서 정확도와 속도가 어떻게 달라지는지까지 확인하려고 합니다.

- 가천대학교 AI·소프트웨어학부 소프트웨어전공 4학년
- 퓨리오사 AI 에이전트 스쿨 수강 중 (NPU 기반 LLM Agent 서비스 구축 과정, 2026.08–12)
- 팀 프로젝트는 **팀이 만든 것과 제가 맡은 일을 나눠** 적고, 제 작업은 커밋·브랜치 링크로 연결했습니다.

**Portfolio** · [Notion 포트폴리오](https://osangmin.notion.site/Portfolio-42e9f5c39f3280baba0bc3c067797fee)

---

## Projects

### 보물에이아이 기업 매칭 PoC — 유아 교육 앱용 사물인식 모델 경량화·고도화

`교육 연계 기업 매칭 PoC` · `2026.11 ~ 진행 중` · `비공개 저장소`

- EfficientNet-Lite0 전이학습과 ONNX 변환·동적 INT8 양자화를 적용하고, 기존 앱 Baseline과 비교했습니다.
  - **전체 16챕터**: 동일 챕터 테스트셋(총 6,890장)에서 챕터별 Top-1의 비가중 평균 **55.92% → 65.40% (+9.49%p)**, **15/16챕터 개선**
  - **전체 16챕터 ONNX INT8**: CPU 추론 시간 평균 **9.37ms**(batch=1). 선정 PyTorch 모델과의 챕터별 Top-1 차이는 **±0.19%p 이내**
  - **Ch1 별도 결과**: 활성 19클래스·테스트 519장, Top-1 **62.62% → 72.45% (+9.83%p)**. INT8 변환 후에도 **72.45% 유지**, CPU 추론 **10.10ms**(batch=1)
- 위 개선폭은 반올림 전 값으로 계산했습니다. Ch13은 Top-1이 하락했고, 전체 정확도 개선이 모든 클래스의 성능 개선을 뜻하지는 않습니다.
- 저장소에 Git 브랜치·PR 규칙과 ADR(설계 결정 기록) 템플릿을 도입했습니다.
- 기업 저장소라 코드는 공개할 수 없습니다. 실험 조건과 결과는 [Notion 포트폴리오](https://osangmin.notion.site/Portfolio-42e9f5c39f3280baba0bc3c067797fee)에 정리했습니다.

### FinMate — 금융 초보자의 첫 투자 계획을 돕는 웹 서비스

`졸업작품` · `3인 팀, 조장` · `2025.09 ~ 2026.06` · [tandang6/finMate](https://github.com/tandang6/finMate) · [발표 영상](https://youtu.be/KuKHeoTT9Kw)

- **팀이 만든 것**: React 화면, FastAPI 백엔드, 전략 기반 투자 플래너, AI 금융 멘토 등 서비스 전체
- **제가 맡은 일**
  - DART 공시 데이터를 FastAPI로 제공하고 웹 캘린더에 연결 — [`a6031e5`](https://github.com/tandang6/finMate/commit/a6031e56bb5553523de313b4050558fec5963b3e)
  - 금융 LLM 답변에서 투자 권유 표현을 감지해 안내 문구로 바꾸는 검사를 추가하고, 위험 답변 20건 처리와 정상 교육 답변 통과를 확인하는 테스트 작성 — [`d6a0f77`](https://github.com/tandang6/finMate/commit/d6a0f77f95e4f852b9274e9d3e9f54612afb66a2)
  - 팀원이 만든 전략 기능을 기존 API 응답 형식(V1)을 유지하면서 통합 — [`fd96085`](https://github.com/tandang6/finMate/commit/fd960852f89ea7ef4166574c5d234111d02a4df0)
  - 경제 일정 캘린더 도입 — [`33e0a80`](https://github.com/tandang6/finMate/commit/33e0a80046e5e432e1e3144e318e1f9bdb7b6231)

### RoadPush — LiDAR 점군에서 보행 공간 단절 구간 탐지

`교육 과정 팀 프로젝트` · `5인 팀` · `2026.10 ~ 2026.11` · [KingHaKyung/RoadPush_AI](https://github.com/KingHaKyung/RoadPush_AI)

- **팀이 만든 것**: 카메라 기반 분석, 백엔드·프론트엔드, 팀 최종 모델
- **제가 맡은 일**: LiDAR 점군 분할 모델(LitePT-S)의 학습 방식 3가지를 같은 검증셋으로 비교하고, 검증 방향을 정리했습니다. 비교에서 고른 방식의 검증 mIoU는 84.60%입니다(검증 153프레임, 단일 실행).
  - 학습·검증 로그를 비교해 과적합 가능성을 점검했고, 호환성 오류가 확인된 PTv3 추론 결과는 평가에서 뺐습니다.
  - 실험 조건과 검증 방향은 제가 정했고, 학습·평가 코드 작성과 일부 원격 GPU(RunPod) 실행에는 Codex를 활용했습니다.
  - 근거: [`0edda2d`](https://github.com/KingHaKyung/RoadPush_AI/commit/0edda2d4737be16b1fc0c973ab4bd3f701e63c14) (`lidar/package-review` 브랜치, 기본 브랜치에는 병합되지 않음)

### OpenSource TermProject — RAG & Agent 모듈

`오픈소스SW 팀 과제` · [whitekuj02/OpenSource_TermProject](https://github.com/whitekuj02/OpenSource_TermProject/tree/feat/osangmin-rag) (`feat/osangmin-rag` 브랜치)

- BM25와 벡터 검색 결과를 RRF로 합치는 하이브리드 검색을 구현했습니다.
- 답변 가드레일과 도구 3개를 선택하는 규칙 기반 에이전트를 붙이고, FastAPI 서버와 Streamlit 화면으로 실행할 수 있게 했습니다.
- 브랜치의 `OSangmin/` 폴더에 구현과 실험 기록을 정리했습니다. 단위 테스트 18개 통과 기록도 함께 남겼습니다.

---

## AI / LLM / DL 교육 실습

교육 과정·스터디에서 한 실습입니다. 계측 결과와 실행 예시는 코드 주석에 남긴 기록입니다.

| 저장소 | 내용 |
|---|---|
| [furiosa-study](https://github.com/osm2345679/furiosa-study) | Furiosa NPU에서 LLM 추론 API를 호출해 TTFC(스트리밍 첫 콘텐츠 도착 시간)·TPS 측정, 동시 작업자 1·2·4·8에 따른 응답 비교 / LangChain Tool Calling — [계측](https://github.com/osm2345679/furiosa-study/commit/6d6dcdb2703e4eef64df061f91869c07e8a6797b) · [도구 호출](https://github.com/osm2345679/furiosa-study/commit/38cba8271e1a086a7e6126942ceaa32a2027e584) |
| [study](https://github.com/osm2345679/study) | Chroma 기반 RAG, 같은 질의에서 BM25·벡터·혼합 검색이 반환하는 문서 비교 / ML·Keras 실습 — [Chroma](https://github.com/osm2345679/study/commit/1cece3926ffdd8f62d54946a10e785fdc570306d) · [검색 비교](https://github.com/osm2345679/study/commit/9a1d6988d24c7c7a6ae0df4075c1c4f7567bf98d) |
| [study-torch](https://github.com/osm2345679/study-torch) | PyTorch 모델 학습·전이학습 실습 |
| [all-in-one-ai-agent/react-shop-agent](https://github.com/all-in-one-ai-agent/react-shop-agent) | 논문 스터디 ReAct 실습. 매점 품절을 확인한 뒤 다른 매점을 다시 조회하는 흐름 |

---

## Repository Guide (저장소 구분 안내)

프로젝트, 교육 실습, 수업 제출 기록을 구분했습니다.

| 구분 | 저장소 |
|---|---|
| **팀·개인 프로젝트** | [tandang6/finMate](https://github.com/tandang6/finMate) · [KingHaKyung/RoadPush_AI](https://github.com/KingHaKyung/RoadPush_AI) · [whitekuj02/OpenSource_TermProject](https://github.com/whitekuj02/OpenSource_TermProject/tree/feat/osangmin-rag) · [SE-My-refrigerator-project](https://github.com/osm2345679/SE-My-refrigerator-project) · 보물에이아이 PoC (비공개) |
| **AI / LLM / DL 교육 실습** | [furiosa-study](https://github.com/osm2345679/furiosa-study) · [study](https://github.com/osm2345679/study) · [study-torch](https://github.com/osm2345679/study-torch) · [all-in-one-ai-agent/react-shop-agent](https://github.com/all-in-one-ai-agent/react-shop-agent) |
| **대학 수업·오픈소스SW 실습 제출용 (공개 유지)** | [temp-repo](https://github.com/osm2345679/temp-repo) · [git-practice](https://github.com/osm2345679/git-practice) · [branch-test](https://github.com/osm2345679/branch-test) · IoT25-HW01~07(아래 링크) |

- `SE-My-refrigerator-project`: 소프트웨어공학 5인 팀 과제(Django 식재료 관리 웹). 백엔드 2명 중 1명으로 식재료 데이터·필터, 유통기한 경고와 레시피 화면 변경을 맡았습니다.
- IoT 수업 제출: [HW01](https://github.com/osm2345679/IoT25-HW01-ESP32-Blink-LED) · [HW02](https://github.com/osm2345679/IoT25-HW02-ESP32-Button-blink-LED) · [HW03](https://github.com/osm2345679/IoT25-HW03-ESP32-Read-Potentiometer-Value) · [HW04](https://github.com/osm2345679/IoT25-HW04-ESP32-Bluetooth-Classic) · [HW05](https://github.com/osm2345679/IoT25-HW05-ESP32-BLE-Server-and-Client) · [HW06](https://github.com/osm2345679/IoT25-HW06-ESP32-Web-Server) · [HW07](https://github.com/osm2345679/IoT25-HW07-ESP32-BLE-based-Distance-Estimation-System)
- 제출용 저장소는 Git 명령·브랜치 실습과 수업 과제 제출 기록이며, 프로젝트 역량의 근거로 쓰지 않습니다.

---

## Tech Stack

근거 저장소가 있는 기술만 적었습니다.

| 분야 | 기술 | 근거 |
|---|---|---|
| Language | Python | furiosa-study, study, study-torch, finMate |
| ML·DL | PyTorch, TensorFlow/Keras, timm, ONNX Runtime(INT8) | study-torch, study, 보물에이아이 PoC(비공개), RoadPush_AI |
| LLM·RAG | LangChain Tool Calling, Chroma, BM25·벡터 하이브리드 검색(RRF) | furiosa-study, study, OpenSource_TermProject |
| 추론 환경 | Furiosa NPU(LLM API 계측), RunPod GPU | furiosa-study, RoadPush_AI |
| Backend·UI | FastAPI, Django, Streamlit | finMate, SE-My-refrigerator-project, OpenSource_TermProject |
| 협업 | Git, GitHub PR, ADR | finMate, 보물에이아이 PoC(비공개) |

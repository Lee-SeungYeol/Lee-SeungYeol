<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2f5cf6,100:7aa2ff&height=220&section=header&text=Lee%20SeungYeol&fontSize=56&fontAlignY=36&fontColor=ffffff&desc=AI%20Engineer%20%C2%B7%20LLM%20%C2%B7%20Agent%20%C2%B7%20Voice&descSize=20&descAlignY=56" width="100%"/>

**API 호출에서 멈추지 않고, 모델을 직접 파인튜닝해 서비스에 올리는 AI 엔지니어**<br/>
번역 SLM 파인튜닝 · 전화 상담 음성봇 · 업무용 AI Agent · 적대적 공격/방어 연구

<a href="https://drive.google.com/file/d/1ev9FXvxEmZYm-FItxYzszd91xSX17sfp/view"><img src="https://img.shields.io/badge/Portfolio-2f5cf6?style=for-the-badge&logo=googledrive&logoColor=white"/></a>

</div>

---

### 🙋‍♂️ About Me

- 🔭 지금은 **번역 SLM**, **전화 상담 음성봇**, **사내 AI Agent**를 만들고 있어요.
- 🧪 대학원에서 **자율주행·객체 탐지 모델의 적대적 공격과 방어**를 연구했고, 논문 5편(SCI 1, KCI 4)을 냈어요.
- 🧠 상용 API만 쓰지 않고 **번역 모델·TTS·말 끝 판단 모델을 직접 파인튜닝**해요. 데이터 구성 → 학습 → loss·평가 지표로 비교 → 모델 선택까지 직접 해요.
- ⚙️ 학습한 모델을 **양자화·CPU 서빙·운영 화면 연동**까지 이어서 실제 서비스에 올려요.

---

### 🚀 Recent Work

| 프로젝트 | 내용 | 키워드 |
|---|---|---|
| 🌐 **번역 SLM 파인튜닝** | 다국어 메시지 번역 모델 학습. 용어 학습으로 용어 정답률 **44.5% → 79.4%** (FLORES 성능 유지), GGUF Q4 양자화 후 llama.cpp CPU 서빙 | `MADLAD-400` `Hy-MT` `GGUF` `llama.cpp` |
| 📞 **전화 상담 음성봇** | 통화 엔진 직접 구현, 상담원 목소리 TTS 파인튜닝, 한국어 말 끝 판단 모델 학습. 끼어들기 판단 **1.48초 → 0.61초** | `Qwen3-TTS` `Smart Turn` `STT/TTS` |
| 💬 **메시징 AI Suite** | 메시징 서비스에 수신 메시지 자동 번역·AI 답변 작성 기능 연동 (Gateway → Translate / AutoReply → llama-server) | `LLM Serving` `API Gateway` |
| 🤖 **업무용 AI Agent · 지식 DB** | 업무별 Agent, 문서 청킹·Q&A·그래프 데이터 연계, MCP 기반 도구 연결 | `MCP` `LangGraph` `Neo4j` `RAG` |
| ⚓ **항만 건설 AI 챗봇** | 항만 문서 파싱·검색·재순위화, 문서 질의응답과 조직 관계 데이터 연계 | `RAG` `Reranker` `Graph` |
| 🏭 **공정 로그 이상 탐지 Agent** | 공정 로그 전처리, 이상 탐지용 Agent 프롬프트·도구 설계 | `LLM Agent` `Anomaly Detection` |
| 🚚 **물류 로봇 경로 최적화** | PPO/MAPPO 기반 경로 탐색, Dijkstra 대비 이동 거리·작업 시간 비교 | `RL` `MAPPO` |

---

### 🛠 Tech Stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

**AI / ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-333333?style=flat-square)

**Database**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-FF6B6B?style=flat-square)

**App / Infra**<br/>
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

### 📌 Featured Repositories

| Repository | 설명 |
|---|---|
| [Adversarial-Attacks-in-CARLA](https://github.com/Lee-SeungYeol/Adversarial-Attacks-in-CARLA) | CARLA 자율주행 시뮬레이터에서 적대적 공격·방어 실험 |
| [AGV-deadlock-detection](https://github.com/Lee-SeungYeol/AGV-deadlock-detection) | 물류 AGV 교착 상태 탐지 |
| [inkray-preview](https://github.com/Lee-SeungYeol/inkray-preview) | 위치 기반 뷰티샵 찾기 앱 UI 미리보기 |

---

### 📚 Publications

| 제목 | 저널 | 게재 |
|---|---|---|
| 자율주행 자동차에 대한 적대적 공격 및 기울기 제거를 통한 방어 대책 | 정보보호학회 (KCI) | 2025.03 |
| 객체 탐지기에 대한 적대적 패치 공격에 대응하는 경쟁 학습 기반의 범용적인 잡음 주입 기법 | INCA (KCI) | 2024.11 |
| 강화학습 모델에 대한 적대적 공격과 이미지 필터링 기법을 이용한 대응 방안 | 정보보호학회 (KCI) | 2024.10 |
| **SSIM-Based Autoencoder Modeling to Defeat Adversarial Patch Attacks** | Sensors (SCI) | 2024.10 |
| 적대적 회피 공격에 대응하는 안전한 자율주행 자동차 시스템 | 정보보호학회 (KCI) | 2023.10 |

---

### 📜 Certificates

| 취득일 | 자격증 | 발급기관 |
|---|---|---|
| 2026.08 | AI-POT (AI프롬프트활용능력) 1급 | 한국생산성본부 |
| 2025.11 | Microsoft Certified: Azure AI Engineer Associate (만료 2026.11) | Microsoft |
| 2025.07 | 빅데이터분석기사 | 한국데이터산업진흥원 |
| 2021.08 | 한국사능력검정시험 1급 | 국사편찬위원회 |

---

### 🏆 Awards

| 날짜 | 구분 | 내용 | 발행처 |
|---|---|---|---|
| 2025.01 | 우수상 | 한국디스플레이산업협회장상 | 한국디스플레이산업협회 |
| 2024.06 | 우수논문상 | 한국전자통신연구원 원장상 | 한국정보보호학회 |
| 2023.12 | 우수논문상 | 한국인터넷진흥원 원장상 | 한국정보보호학회 |
| 2023.09 | 최우수상 | 충청남도지사상 | 충청남도 |
| 2023.06 | 우수논문상 | 정보보호학회장상 | 한국정보보호학회 |

---

### 📊 GitHub Stats

<div align="center">
<img src="https://github-readme-stats.vercel.app/api?username=Lee-SeungYeol&show_icons=true&hide_border=true&title_color=2f5cf6&icon_color=2f5cf6" height="160"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Lee-SeungYeol&layout=compact&hide_border=true&title_color=2f5cf6" height="160"/>
</div>

### 🔗 Links

- 📂 [Portfolio](https://drive.google.com/file/d/1ev9FXvxEmZYm-FItxYzszd91xSX17sfp/view)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2ff,100:2f5cf6&height=100&section=footer" width="100%"/>

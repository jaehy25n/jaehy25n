# 김재현 (Jae Hyeon Kim)

**물리적 제약을 수식과 데이터로 정의하고, 시뮬레이션과 실물의 간극을 좁히는 로보틱스 · AI 계획 엔지니어**

기구학·역학 계산으로 문제의 성립 범위를 먼저 가르고, 모델·알고리즘 설계 결과를 시뮬레이션과 실물 계측으로 대조해 개선해 왔습니다.

[![Web Portfolio](https://img.shields.io/badge/Web_Portfolio-jaehy25n.github.io-1D4ED8?style=flat-square&logo=githubpages&logoColor=white)](https://jaehy25n.github.io)
[![Notion Portfolio](https://img.shields.io/badge/Notion-Portfolio-0F172A?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/42ac9f99439c8113a593df67ee21795a)
[![Email](https://img.shields.io/badge/Email-wogus061%40naver.com-047857?style=flat-square&logo=gmail&logoColor=white)](mailto:wogus061@naver.com)

---

## Key Highlights

| 지표 | 개선 결과 | 검증 맥락 |
| :--- | :--- | :--- |
| **5축 유효 파지 후보** | **`0~2 → 199~200 / 200`** | GraspGenX 재학습 없는 `x̂₀` 디노이징 투영 (엄격 IK `300/300`) |
| **엣지 3객체 계획 시간** | **`246초 → 53초 → 19초`** | Jetson Orin Nano 기준 약 13배 단축 (닫힌 꼴 IK · H200 분리 · 동시 생성) |
| **접촉 역학 실물 운반** | **`169건 중 162건 (96%)`** | 패드 닫힘 방향 폭 감소 정렬 + 이중 마찰원뿔(`μ=0.5 / 0.01`) 판정 |
| **제동 충격 핀 재설계** | **`SF 0.42 → 1.82`** | SIMULIA Explicit Dynamics 제동 충격 해석 기반 직경·배열·재질 변경 |

---

## Featured Projects

### 1. Jais-Pick — 5축 로봇팔 트레이 키팅 *(SSAFY 15기 × 자이스웍스 기업연계, 2026.10–12)*
- **작업공간 재정의:** 5축 팔 수직 도달 한계(`85–167 mm`) 계산 후 실물 마찰 확인 → 기울여 파지·xy+yaw 안착 전환으로 반경 **+70 mm 확장**, MVP 12/12 통과
- **확산 모델 5축 투영:** 재학습 없이 디노이징 단계 내 `x̂₀`를 5축 세로 평면·손 기울기 구간으로 투영 + 가운데 맞춤(v3)으로 치우친 후보 **45% → 5%** 감소
- **엣지 계획 최적화:** 7종 플래너 비교 후 **OMPL RRT-Connect + coal**(`190/190`) 채택 (`cuRobo` 비충돌 48% 오판 배제), 후보 품질 근거로 **DDPM-20** 유지 → Orin 3객체 계획 **`246 → 53 → 19초`**
- **실물 오차 분해:** 그리퍼 끝 핀(볼펜촉) 꼭짓점 교시 실험(7시행 51점 재현)으로 1번 관절 오차식(`×1.053 − 1.37°`, 식별성 `0.995`) 규명

### 2. MAGA — 형상 맞춤 이동모듈 핀 설계 · 제동 충격 해석 *(CATIA 첨단 모빌리티 스쿨 캡스톤, 2025.10–2026.01)*
- 핀·스프링·블로커·픽서·하우징 등 핀 모듈 기구 상세설계(CATIA) 및 초기 BOM 14종 구성
- 제동 관성 충격(`30 km/h → 2초 정지`) Explicit Dynamics 해석 기반 Ø10(61개, AL6061-T6, SF 0.42) → **Ø15(37개, MS1200 물성, SF 1.82)** 재설계 및 메시 수렴성 검증

### 3. 유체투과 음향 메타구조 방음패널 설계 *(홍익대 졸업논문 1저자, 2023-1, A+)*
- COMSOL 음향해석(`TL ≥ 20 dB` 구간 `206.8–534.2 Hz`) · STAR-CCM+ 교실 환기 해석(`ACH 0.598 회/h`) 수행
- 3D 프린팅 시편 **4-마이크로폰 임피던스관 실측** 및 MATLAB 음압분리법 후처리로 해석–시험 경향 일치 및 편차 원인 규명

### 4. Additional Robotics & AI Projects
- **마법공학 데이터 수집기** *(2026.08–09)*: Jetson 실물 5DoF 로봇팔(OMX-F) 자체 ROS 2 Humble 제어 스택·Docker 배포, `hw_error 17` 자동 복구, 중력 처짐(`-1.3°/-2.0°`) 및 I 게인 셧다운 경계 실측
- **IRONA** *(2026.07–08)*: Jetson Orin Nano 온디바이스 LLM 6조합(모델당 87건) 벤치 → `Kanana-2-1.3B bf16`(첫 문장 `658 ms`) 채택 권고 및 LoRA 홀드아웃 권고 유지율 `25% → 64%` 개선

---

## Tech Stack

**SW · Robotics · AI**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2_Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![Isaac Sim](https://img.shields.io/badge/NVIDIA_Isaac_Sim-76B900?style=flat-square&logo=nvidia&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jetson](https://img.shields.io/badge/Jetson_Orin_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Django](https://img.shields.io/badge/Django_/_DRF-092E20?style=flat-square&logo=django&logoColor=white)

**CAD · CAE · Verification**

![CATIA](https://img.shields.io/badge/CATIA_V5%2FV6-005386?style=flat-square)
![SIMULIA](https://img.shields.io/badge/SIMULIA_Explicit-005386?style=flat-square)
![COMSOL](https://img.shields.io/badge/COMSOL-1E3A8A?style=flat-square)
![STAR-CCM+](https://img.shields.io/badge/STAR--CCM%2B-009999?style=flat-square)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square)

---

## Education & Certifications
- **홍익대학교** 기계시스템디자인공학과 졸업 *(2017.03 – 2024.08 · 3.64/4.5)*
- **삼성청년SW·AI아카데미 (SSAFY) 15기** *(2026.01 – 2026.12)*
- **현대엔지비 H-Mobility Class** 자율주행(2024) · 로보틱스(2026) 수료
- **다쏘시스템 CATIA 첨단 모빌리티 스쿨 2기** *(960시간, 2025.07 – 2026.01)*
- **자격 · 어학:** 일반기계기사 (2026.09) · CATIA V5 Part / Surface Design Associate · OPIc IM2

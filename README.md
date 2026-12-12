# Eum Taewook

**Autonomous Driving & Embedded Software**

성균관대학교 · 석사과정 (2027.02 졸업 예정)

자율주행 소프트웨어, 센서 고장 진단 및 차량 안전 시스템을 연구하고 개발합니다.

**🟢 Open to Work**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![CARLA](https://img.shields.io/badge/CARLA-555555?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Say-gRoAAAAJ&hl=ko&oi=sra)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@TaewookSKKU)
[![Email](https://img.shields.io/badge/utsi09%40g.skku.edu-555555?style=flat-square&logo=gmail&logoColor=white)](mailto:utsi09@g.skku.edu)


## Featured Project

### 자율주행차 센서 고장 대응 시스템 (석사 연구)

<p align="center">
  <a href="https://www.youtube.com/watch?v=HWZhuI2dCxg">
    <img src="https://img.youtube.com/vi/HWZhuI2dCxg/maxresdefault.jpg" width="100%" alt="Proposed Fail-Safe System vs. Stock Autoware" />
  </a>
</p>

<p align="center">
  ▶ <a href="https://www.youtube.com/watch?v=HWZhuI2dCxg">데모 영상 보기</a> — Proposed Fail-Safe System vs. Stock Autoware
</p>

- **개발 배경:** 센서 고장을 인식하지 못하거나 단순히 차량이 도로 위에 정차하면 추가 사고가 발생할 수 있습니다.
- **개발 내용:** 고장 정도 (부팅시 통계 기반)와 주변 도로 상황에 따라 주행을 유지하거나 안전한 장소로 이동해 정차하는 시스템을 개발했습니다.
- **성능 검증:** 총 **3,070회의 시뮬레이션 실험**을 통해 기존 시스템과 성능을 비교하고 안전성을 검증했습니다.
- **주요 성과**
  - 의도적으로 주행을 유지하도록 설계한 경미한 고장 조건을 제외하고 센서 고장 검출률 **98\~100%** 달성
  - 센서 완전 고장 시 최대 **1.2초 이내** 고장 판정
  - 카메라·GNSS 고장 대표 사례에서 기존 Autoware 대비 고장 상태 주행거리 **238\~251m → 32\~58m 단축**
    
## Selected Repositories

| Repository | 개발 내용 | 기술 |
|---|---|---|
| [sensor_watchdog](https://github.com/utsi09/sensor_watchdog) | 실차 센서 상태 감시 및 장애 발생 시 자동 복구 시스템. **실차 적용 및 검증 완료** | `C++` `ROS 2` `Linux` |
| [autonomous_vehicle_monitor](https://github.com/utsi09/autonomous_vehicle_monitor) | 행동 트리 기반 자율주행차 센서 고장 감지 및 대응 시스템 | `C++` `ROS 2` `Behavior Tree` |
| [face_aware_3dbbox](https://github.com/utsi09/face_aware_3dbbox) | 차량의 보이는 면을 활용한 3차원 객체 위치 추정 정확도 개선 | `3D Detection` |
| [stm32-autosar-study](https://github.com/utsi09/stm32-autosar-study) | AUTOSAR 구조를 참고한 임베디드 소프트웨어 개발 프로젝트 | `C` `STM32` `AUTOSAR` |

## Problem Solving

[![Solved.ac Profile](https://mazassumnida.wtf/api/v2/generate_badge?boj=utsi12345)](https://solved.ac/profile/utsi12345)

| 항목 | 내용 |
|---|---|
| Repository | [algorithm-study](https://github.com/utsi09/algorithm-study) |
| Language | C++ |
| Practice | 백준 · 삼성 SW 기출 · HSAT · 프로그래머스 |
| Competition | 2026 서울대학교 SCPC 참가 |
| Certification | PCCE · PCCP |

## Research Highlights

### 자율주행차 센서 고장 진단 및 대응

<p align="center">
  <img height="220" alt="Sensor Monitoring" src="https://github.com/user-attachments/assets/b9a0ac44-75c4-4da0-b93d-1f5a647bb6ca" />
  <img height="220" alt="Behavior Tree Fault Detection" src="https://github.com/user-attachments/assets/6ffe708e-cf7b-4eb3-a2e2-513ca58d2adb" />
</p>

<p align="center">
  주행 상황 기반 센서 모니터링 | 행동 트리 기반 고장 감지
</p>

### 실도로 기반 디지털 트윈 구축

<p align="center">
  <img height="220" alt="Real Road Environment" src="https://github.com/user-attachments/assets/673dced5-20fa-43a1-a107-b4ac5472310b" />
  <img height="220" alt="CARLA Digital Twin Map" src="https://github.com/user-attachments/assets/027af688-d169-4c3f-820c-a88f3aaf37d4" />
</p>

<p align="center">
  실제 도로 환경 | CARLA 디지털 트윈 맵
</p>

### 3차원 객체 위치 추정 및 보정

<p align="center">
  <img height="185" alt="Simulation Environment" src="https://github.com/user-attachments/assets/8e975bd6-4195-4c5d-9c57-072b3f3b9ce4" />
  <img height="185" alt="3D Bounding Box Refinement" src="https://github.com/user-attachments/assets/0139795d-a2a9-488f-bbf7-27c67f4ba351" />
</p>

<p align="center">
  시뮬레이션 환경 | 3차원 객체 위치 보정
</p>

## Publications

제1저자 8편 · 공동저자 6편 · 총 14편

### Selected Publications

| 제목 | 학회 | 역할 |
|---|---|:---:|
| [Real-time Sensor Diagnosis and Behavior Tree-based Fault Handling Framework using ROS2 CDR Data Parsing](https://doi.org/10.1109/UR69537.2026.11626748) | UR 2026 (IEEE Xplore) | 제1저자 |
| [Behavior Tree-Based Fail-Safe Mechanism for Autonomous Vehicles Using Digital Twin](https://ieeexplore.ieee.org/document/11301083) | ICCAS 2025 (IEEE Xplore) | 제1저자 |
| [Building CARLA Digital Twin Maps Directly from LiDAR-Only Point Clouds](https://isis-kiis.org/?page_id=1288) | ISIS 2025 | 제1저자 |

<details>
<summary><b>기타 제1저자 논문 보기 (5편)</b></summary>

<br>

| 제목 | 학회 | 역할 |
|---|---|:---:|
| [LiDAR 보정 신뢰도 피드백 기반 적응적 3D 다중 객체 추적](https://ksae.org/journal_list/search_index.php?mode=view&sid=59436) | KSAE Spring 2026 | 제1저자 |
| [HD Map 기반 CARLA 시뮬레이터 초정밀 디지털트윈 맵 생성](https://www.earticle.net/Article/A474109) | KITS Fall 2025 | 제1저자 |
| 모바일 로봇의 안전 운용을 위한 비헤이비어 트리 기반 페일세이프 구조 | KIIS Fall 2025 | 제1저자 |
| 자율주행 차량을 위한 위험도 기반 갓길 주차 페일세이프 메커니즘의 CARLA 시뮬레이터 기반 검증 | ICROS 2025 | 제1저자 |
| 다중 센서 자율주행 차량을 위한 행동 트리 기반 의사결정 페일-세이프 메커니즘 | KIIS Spring 2025 | 제1저자 |

</details>

<details>
<summary><b>공동저자 논문 보기 (6편)</b></summary>

<br>

| 제목 | 학술지 및 학회 | 역할 |
|---|---|:---:|
| [차량 제어기의 열 효율 향상을 위한 심층 강화학습 기반 레이아웃 최적화 프레임워크](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003373590) | IEMEK 2026 (KCI) | 공동저자 |
| [임베디드 시스템에서 고대역폭 센서 데이터 로깅의 Page Cache Writeback 병목 분석 및 완화 방안](https://doi.org/10.14372/IEMEK.2026.21.2.83) | IEMEK 2026 (KCI) | 공동저자 |
| [차량 내 다중 센서 시간 오차 정합을 위한 시멘틱 기반 오프셋 추정 방법](https://doi.org/10.14372/IEMEK.2025.20.4.183) | IEMEK 2025 (KCI) | 공동저자 |
| [Semantic Behavior Reasoning for Autonomous Driving on a TOSM-Based Semantic Map](https://ras.papercept.net/conferences/scripts/rtf/ICCAS2026_ContentListWeb_2.html) | ICCAS 2026 | 공동저자 |
| [고대역폭 센서 환경에서 자율주행 임베디드 시스템의 데이터 로깅 한계 분석 및 구조 설계](https://ksae.org/journal_list/search_index.php?mode=view&sid=59435) | KSAE Spring 2026 | 공동저자 |
| [자율주행 및 경로 계획을 위한 센서 융합 기반 로컬 코스트맵 생성 방법](https://www.earticle.net/Article/A474107) | KITS Fall 2025 | 공동저자 |

</details>

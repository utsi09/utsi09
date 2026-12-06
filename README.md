# Eum Taewook

🎓 성균관대 석사과정 졸업 (CNR Lab)  
🚗 자율주행차 Fail-Safe · CARLA 디지털 트윈  
🛠️ ROS 2 Humble · C++ · Python  
💼 **현재 구직 중입니다**

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Say-gRoAAAAJ&hl=ko&oi=sra)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@TaewookSKKU)
[![Email](https://img.shields.io/badge/utsi09%40g.skku.edu-555555?style=flat-square&logo=gmail&logoColor=white)](mailto:utsi09@g.skku.edu)

## Problem Solving

[![Solved.ac 프로필](https://mazassumnida.wtf/api/v2/generate_badge?boj=utsi12345)](https://solved.ac/profile/utsi12345)

- 풀이 : [algorithm-study](https://github.com/utsi09/algorithm-study) (백준, 삼성 SW 기출, HSAT, 프로그래머스. C++)
- 대회 : 2026 서울대학교 SCPC 참가
- 자격증 : PCCE, PCCP

## 졸업 주제

<p align="center">
  <a href="https://www.youtube.com/watch?v=HWZhuI2dCxg">
    <img src="https://img.youtube.com/vi/HWZhuI2dCxg/maxresdefault.jpg" width="100%" alt="Proposed Fail-Safe System vs. Stock Autoware (CARLA) 데모 영상" />
  </a>
</p>
<p align="center">▶ <a href="https://www.youtube.com/watch?v=HWZhuI2dCxg">데모 영상</a> : 제안한 fail-safe 시스템 vs 기본 Autoware (CARLA)</p>

자율주행차의 센서가 고장 났을 때 무조건 정차하는 것이 아니라, 고장 정도와 주변 도로 상황에 따라 주행을 유지하거나 안전한 장소로 이동해 정차하는 시스템을 개발했습니다. 
총 3,070회의 시뮬레이션 실험을 통해 기존 방식과 성능을 비교하고 안전성을 검증했습니다.

## 연구

<p align="center">
  <img width="400" height="220" alt="Image" src="https://github.com/user-attachments/assets/b9a0ac44-75c4-4da0-b93d-1f5a647bb6ca" />
  <img width="400" height="220" alt="Image" src="https://github.com/user-attachments/assets/6ffe708e-cf7b-4eb3-a2e2-513ca58d2adb" />
</p>
<p align="center"> 주행 기반 중요 센서 모니터링 | 행동 트리 기반 고장 감지 </p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/673dced5-20fa-43a1-a107-b4ac5472310b" height="240" />
  <img src="https://github.com/user-attachments/assets/027af688-d169-4c3f-820c-a88f3aaf37d4" height="240" />
</p>
<p align="center">실제 도로 | CARLA 디지털 트윈 맵</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8e975bd6-4195-4c5d-9c57-072b3f3b9ce4" height="200" />
  <img src="https://github.com/user-attachments/assets/0139795d-a2a9-488f-bbf7-27c67f4ba351" height="200" />
</p>
<p align="center">시뮬레이터 | 3D bbox 탑뷰 보정</p>

## 논문

| 제목 | 학회 | 역할 |
|---|---|:---:|
| [Real-time Sensor Diagnosis and Behavior Tree-based Fault Handling Framework using ROS2 CDR Data Parsing](https://doi.org/10.1109/UR69537.2026.11626748) | UR 2026 (IEEE Xplore) | 제1저자 |
| [Behavior Tree-Based Fail-Safe Mechanism for Autonomous Vehicles Using Digital Twin](https://ieeexplore.ieee.org/document/11301083) | ICCAS 2025 | 제1저자 |
| [Building CARLA Digital Twin Maps Directly from LiDAR-Only Point Clouds](https://isis-kiis.org/?page_id=1288) | ISIS 2025 | 제1저자 |
| [LiDAR 보정 신뢰도 피드백 기반 적응적 3D 다중 객체 추적](https://ksae.org/journal_list/search_index.php?mode=view&sid=59436) | KSAE Spring 2026 | 제1저자 |
| [HD Map 기반 CARLA 시뮬레이터 초정밀 디지털트윈 맵 생성](https://www.earticle.net/Article/A474109) | KITS Fall 2025 | 제1저자 |
| 모바일 로봇의 안전 운용을 위한 비헤이비어 트리 기반 페일세이프 구조 | KIIS Fall 2025 | 제1저자 |
| 자율주행 차량을 위한 위험도 기반 갓길 주차 페일세이프 메커니즘의 CARLA 시뮬레이터 기반 검증 | ICROS 2025 | 제1저자 |
| 다중 센서 자율주행 차량을 위한 행동 트리 기반 의사결정 페일-세이프 메커니즘 | KIIS Spring 2025 | 제1저자 |

## 레포

- [sensor_watchdog](https://github.com/utsi09/sensor_watchdog) : 실차에서 센서 드라이버 죽으면 systemd 로 다시 띄우는 와치독. 실차 테스트 완료
- [autonomous_vehicle_monitor](https://github.com/utsi09/autonomous_vehicle_monitor) : 비헤이비어 트리로 센서 고장 판단하는 모니터 (ICCAS 논문)
- [face_aware_3dbbox](https://github.com/utsi09/face_aware_3dbbox) : 보이는 면 추정해서 3D bbox 위치 보정
- [stm32-autosar-study](https://github.com/utsi09/stm32-autosar-study) : STM32 에 AUTOSAR 구조 참고해 BSW 직접 짜보는 스터디 프로젝트 



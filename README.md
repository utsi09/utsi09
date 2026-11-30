# Eum Taewook

성균관대 석사과정 (CNR Lab). 자율주행차 fail-safe, CARLA 디지털 트윈, 3D bbox 인지 쪽을 함
주로 ROS 2 Humble, C++, Python 씀

- 논문 : [Google Scholar](https://scholar.google.com/citations?user=Say-gRoAAAAJ&hl=ko&oi=sra)
- 메일 : utsi09@g.skku.edu

## 논문

| 연도 | 제목 | 학회 | 역할 |
|:---:|---|---|:---:|
| 2025 | [Behavior Tree-Based Fail-Safe Mechanism for Autonomous Vehicles Using Digital Twin](https://ieeexplore.ieee.org/document/11301083) | ICCAS 2025 (IEEE Xplore) | 1저자 |
| 2025 | Building CARLA Digital Twin Maps Directly from LiDAR-Only Point Clouds | ISIS 2025 | 1저자 |
| 2025 | [HD Map-Based High-Precision Digital Twin Map Generation for CARLA Simulation](https://www.earticle.net/Article/A474109) | KITS Fall 2025 | 1저자 |

## 레포

- [sensor_watchdog](https://github.com/utsi09/sensor_watchdog) : 실차에서 센서 드라이버 죽으면 systemd 로 다시 띄우는 와치독. 실차 테스트함
- [autonomous_vehicle_monitor](https://github.com/utsi09/autonomous_vehicle_monitor) : 비헤이비어 트리로 센서 고장 판단하는 모니터 (ICCAS 논문 쪽)
- [face_aware_3dbbox](https://github.com/utsi09/face_aware_3dbbox) : 보이는 면 추정해서 3D bbox 위치 보정
- [lanelet2_to_xodr](https://github.com/utsi09/lanelet2_to_xodr), [kiss-icp2pcd](https://github.com/utsi09/kiss-icp2pcd) : CARLA 디지털 트윈 맵 만들 때 쓴 변환 스크립트
- [stm32-autosar-study](https://github.com/utsi09/stm32-autosar-study) : STM32 에 AUTOSAR 구조 흉내내서 BSW 직접 짜보는 공부
- [algorithm-study](https://github.com/utsi09/algorithm-study) : 알고리즘 문제 풀이

## 연구

<p align="center">
  <img src="https://github.com/user-attachments/assets/b9a0ac44-75c4-4da0-b93d-1f5a647bb6ca" height="220" />
  <img src="https://github.com/user-attachments/assets/35b3a613-b7fe-44aa-8a4d-b9b4707a2373" height="220" />
</p>
<p align="center">주행 경로 기반 센서 선택 | 비헤이비어 트리</p>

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

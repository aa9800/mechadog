# MechDog Physical AI

> Autonomous quadruped patrol system that runs night-security guarding and industrial-safety inspection in separate modes on a single Hiwonder MechDog: perception, patrol decisions, and LiDAR forward/emergency stops run on a host PC, while onboard link-loss, low-voltage, and ultrasonic stops run in the robot firmware.<br>
> 야간 경비 순찰과 산업안전 점검을 4족 보행 로봇 한 대가 운용 모드로 나눠 수행하는 자율 순찰 시스템입니다. 인지·순찰 판단과 LiDAR 정면·비상 정지는 호스트 PC가 맡고, 링크 두절·저전압·초음파 자체 정지는 로봇 펌웨어가 처리합니다.

[![CI](https://github.com/PJW-1/mechadog/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/PJW-1/mechadog/actions/workflows/ci.yml)
![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

[English Summary](#english-summary) · [Screenshots](#screenshots) · [Quick Start](#quick-start) · [한국어 상세 설명](#해결하려는-문제)

---

## English Summary

MechDog Physical AI automates repetitive patrol and first-pass judgement on a quadruped robot (Hiwonder MechDog). Each patrol runs in either **guard mode** (confirm, authenticate, and alarm on intruders) or **factory mode** (detect fallen people, fallen objects, and blocked aisles), and never mixes the two. A human operator confirms and clears alarms on the control dashboard and can request an emergency stop from a connected, non-read-only control view (physical stop must still be confirmed on the robot itself).

### Key Features

- **Two-tier safety:** Link loss, low voltage, and onboard ultrasonic obstacle stops are handled by the robot firmware (Tier 1), so the robot stops by itself if the host goes down. Person confirmation, authentication, alarms, and LiDAR forward/emergency stop checks run on the GPU host PC (Tier 2).
- **Fail-safe control link:** 10 Hz commands and telemetry. The robot latches fail-safe after 600 ms without a valid command, and only a human reset plus the robot's own report clears it.
- **Vision pipeline (Host PC):** YOLOX-S person detection (ONNX Runtime DirectML), a local VLM (Qwen2-VL-2B-Instruct) for single-scene questions such as a fallen person, and a custom-trained PPE (helmet and vest) detector.
- **LiDAR mapping:** An ESP32 relay sends LD19 scans over UDP to the host, which forwards them to a ROS 2 container running slam_toolbox. The saved map can be exported as static collision walls for Isaac Sim ([`map_to_usd.py`](tools/lidar/map_to_usd.py)). Position accuracy was not measured separately.
- **Control server & observability:** FastAPI server with 10 Hz WebSocket status, manual control, emergency stop, an incident blackbox, and SQLite incident history.
- **Hardware-free testing:** Using the mock robot (`tools/mock/mock_mechdog.py`), the host runtime and dashboard can be run without hardware. CI runs lint, type checks, pytest, and firmware builds.

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Host & AI** | Python 3.12, YOLOX-S (ONNX Runtime DirectML), Qwen2-VL-2B-Instruct |
| **Control & Dashboard** | FastAPI, WebSocket (10 Hz), SQLite, three.js |
| **Embedded & Sensors** | ESP32 firmware (Hiwonder MechDog, Seeed XIAO ESP32S3 Sense camera, FHL-LD19 LiDAR relay) |
| **Testing & CI** | pytest, jsdom (dashboard tests), ruff, mypy, arduino-cli, GitHub Actions |

### Role & Team

- **Team size:** 3 members.
- **Award:** Excellence Award (우수상) at the final showcase of a youth Physical AI work-experience program, December 2026.
- **Contributions:** Authored 127 of the 501 pull requests opened in the repository (the Korean section's 479 counts merged PRs as of 2026-10-09).
- **My scope:** LiDAR localization on a saved map and patrol route following (a teammate wrote the first version of mapping and localization), LD19 relay firmware, mount-angle calibration, ROS 2 pose bridge, LiDAR map to Isaac Sim USD, FastAPI/WebSocket control dashboard integration, and the Korean voice assistant pipeline.
- **AI tools:** AI coding tools helped write the code; I was responsible for the LiDAR design, integration and tests on the real robot.

### Demo

The [demo-final release](https://github.com/PJW-1/mechadog/releases/tag/demo-final) includes the demo video (3 min 9 s, faces mosaicked): the demo unit `mechdog-02` completing one factory-mode lap (`S0→A→B→C→D→S0`) and a guard-mode authentication and alarm sequence.

### Known Limitations

- **3D dashboard view:** The 3D factory scene is a built-in example layout (`factory-layout.json`) shown when the control server (`/health`) does not respond; robots, markers, and routes in that view are sample data, and the virtual camera window is labeled not live.
- **PPE validation scope:** The deployed PPE model (`ppe-v5`) passed XIAO acceptance on upright subjects across 4 wearing conditions (`standing-all`, `standing-nohelmet`, `standing-novest`, `standing-none`), each tested in 4 directions. Passing the per-direction threshold (≥3 directions) relies on the pre-fixed carry-over rule counting an already-confirmed violation across turns; counting only new violation-confirmation edges yields 2, 2, and 1 directions across the three violation conditions. Crouching, cropped heads, and post-posture-change (`pitch-up`, `sit`) frames are outside the validated scope.
- **Fire-hazard detector:** In an offline evaluation of 9 real photos, `hazard-synth-v2` detected two unseen lighter photos at scores `0.87` and `0.88`, detected `0/5` power bank photos, and had 1 false positive (score `0.54`). It was not re-verified live on the robot, and the power bank item was dropped from the demo.
- **Safety & soak tests:** The ultrasonic stop threshold was revised from 25 cm to 7 cm on 2026-10-06 without repeating the bench test at 7 cm. No standalone 600 s continuous run test was conducted (30 logged field sessions on 2026-10-06 had 12 `LINK_LOST` events across 10 sessions, with 0 during the completed patrol laps).
- **VLM & replay scope:** The local 2B VLM is restricted to single-image closed questions (two-image comparison failed). Session replay was verified on synthetic sessions only because no recorded field session was available.

---

## Screenshots

![Control dashboard, integrated view: 3D digital twin of a factory floor with two robots, an attention marker and a patrol route](docs/screenshots/dashboard-3d-twin.jpg)

*Integrated control view (통합 관제) with the three.js digital twin. This is the built-in example factory layout (`factory-layout.json`) that the dashboard shows when its control server does not answer (`/health`), as in a static preview; robots, the "확인 필요" marker, and the route are sample data.*

| | |
| :---: | :---: |
| ![2D view of the saved LiDAR occupancy map with zones A to D and the robot pose marker](docs/screenshots/dashboard-lidar-map.jpg) | ![Zones and routes page with the saved demo route S0 to A, B, C, D and back drawn as numbered waypoints over the LiDAR map](docs/screenshots/zones-routes.jpg) |
| **2D LiDAR Map (Mock Runtime)**<br>Saved LiDAR map of the demo site (`maps/home_20261006_remap2`) with zones A to D. The robot marker is the seeded start pose `S0`; the mock sends no LiDAR scans, so the pose does not move. The stored-events counter comes from local test history. | **Zones & Routes (구역 · 동선)**<br>Same mock-robot runtime showing the saved demo route `S0→A→B→C→D→S0` over the map. The straight segments pass the collision check on the saved map (17.1 m total). |
| ![Event review page listing sample incidents with escalation level and review status](docs/screenshots/event-review.jpg) | ![Integrated view with the virtual robot camera window open over the 3D factory](docs/screenshots/dashboard-3d-robot-view.jpg) |
| **Event Review (사건 검토)**<br>Sample incidents with escalation level, review status, and evidence fields. | **3D Example View + Virtual Camera**<br>Same built-in example factory view with the camera window open; in example mode it renders the robot's virtual 3D viewpoint and labels it `"예시 화면 · 실시간 아님"` (not live). |

<p align="center"><img src="docs/screenshots/robot-demo-frame.jpg" alt="MechDog quadruped with the LiDAR and camera mounted, walking along tape lines on a wooden floor" width="360"></p>
<p align="center"><em>Frame from the team demo video: <code>mechdog-02</code> with its LiDAR and camera mounted, walking along the floor tape lines.</em></p>

---

## Quick Start

Requires **Python 3.12+**. Run the second and third commands in separate terminals, then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The mock robot starts latched in `FAILSAFE`, so press `RESET_SAFE` on the dashboard before driving it.

### 1. Basic Mock Runtime

```sh
pip install -r requirements.txt
python tools/mock/mock_mechdog.py --device mechdog-01
python -m host.runtime --device mechdog-01 --robot-ip 127.0.0.1 --no-vision --dashboard-port 8000
```

### 2. Saved LiDAR Map, Zones & Demo Route

Stop the two processes from step 1 first, then run these two `mechdog-02` commands in separate terminals instead (no LiDAR hardware is needed; the map loads from `maps/`):

```sh
python tools/mock/mock_mechdog.py --device mechdog-02
python -m host.runtime --device mechdog-02 --robot-ip 127.0.0.1 --no-vision --dashboard-port 8000 --lidar-device lidar-mock --pose-seed=-0.02,-0.694,-4.5 --reset-on-start
```

### 3. Built-in 3D Example Factory View

The built-in 3D example factory scene appears when the dashboard cannot reach its control server — for example, by serving `host/dashboard/` with `python -m http.server` and opening `/glass-preview/`.

---

_이하 한국어 상세 설명입니다. 저장소 이름 `mechadog` 은 이 MechDog 순찰 로봇 프로젝트를 가리킵니다._

## 해결하려는 문제

야간 경비와 산업안전 점검은 사람이 정해진 경로를 반복해서 돌며 이상을 찾는 일입니다. 이 프로젝트는 그 반복 순찰과 1차 판단을 로봇 시스템에 맡깁니다.

- **운용 모드 분리**: 순찰마다 **경비 모드**(침입자 확인·인증·경보)와 **공장 모드**(쓰러짐·넘어진 물건·막힌 통로 판독) 중 하나로 움직이며, 한 순찰에서 두 모드의 판단을 섞지 않습니다([ADR-33](docs/DECISIONS.md#adr-33)).
- **공장 모드 시연 시나리오**: 구역 4곳을 고정 순서로 돌며 이동 중 막힘 우회, 화기 위험구역의 위험물 경고, 쓰러진 사람과 보호구 판정을 한 바퀴에 묶은 시나리오입니다([시연 시나리오](docs/features/factory-demo-scenario.md)). 시연 기체 `mechdog-02` 는 저장 동선 `S0→A→B→C→D→S0` 을 따르며 위험구역은 A(작업실), 위험물은 라이터, 보호구 필수 구역은 C 입니다([ADR-47](docs/DECISIONS.md#adr-47)). 실제 확인 범위는 실기 동선 완주·쓰러짐 확정·보호구 위반 경고까지이며, 막힘 우회는 가상 장애물(목업) 1회 성공, 위험물(`hazard-synth-v2`)은 실물 라이터 사진 오프라인 평가까지만 확인했습니다([10-06 현장 실측](docs/measurements/2026-10-06-field-patrol.md)).
- **사람의 개입 지점**: 사람은 관제 화면에서 경보를 확인·해제하거나, 연결된 비읽기전용 관제 화면에서 비상정지를 요청할 때 개입합니다(실제 정지는 본체에서 직접 확인해야 합니다). 래치된 최고 단계 경보(`L3`)와 페일세이프는 관리자 확인 없이 풀리지 않으며, 화면에 `L3` 로 표시되는 보호구(PPE) 위반 경고는 비래치로 일정 시간이 지나면 자동으로 내려갑니다.

## 시스템 구성과 역할 분담

Hiwonder MechDog(ESP32) 위에 Seeed XIAO ESP32S3 Sense 카메라와 Host PC 를 결합하고, 제조사 모션 라이브러리를 HAL 로 삼아 그 위에 인지 → 판단 → 행동 스택을 새로 얹은 3인 팀 프로젝트입니다.

### 팀 역할 분담

| 역할 | 담당 범위 |
| :--- | :--- |
| **시스템·통합** | 요구사항·통신 프로토콜·설계 문서, 호스트 인지·판단 로직, 관제 서버, 테스트·CI |
| **임베디드·하드웨어** | 모션 펌웨어, 온보드 안전 로직, LiDAR 중계 노드, 하드웨어 연결·검증 |
| **인지·AI** | PPE(보호구) 검출 모델 개발·검증 |

- WBS 항목별 담당 기록은 [담당자별 작업 목록](docs/internal/ASSIGNMENTS.md)에 있습니다. 이 목록은 WBS 항목을 두 묶음으로 기록하며, `L1·L2` 는 임베디드·하드웨어 항목, `S` 는 시스템·통합 항목입니다. WBS 의 PPE 항목(`3.7.x`)도 `S` 묶음에 잡혀 있습니다.
- **본인 기여**: 저장소에 개설된 전체 PR 501건 중 127건을 작성했습니다(2026-10-09 기준 병합 PR은 479건). 저장된 지도 위의 LiDAR 위치 추정과 순찰 경로 추종(지도 작성과 위치 추정의 첫 버전은 팀원이 작성), LD19 중계 펌웨어, 장착 각도 보정, ROS 2 위치 브리지, LiDAR 지도의 Isaac Sim USD 변환, FastAPI/WebSocket 관제 대시보드 통합, 한국어 음성 어시스턴트 파이프라인을 담당했습니다.
- **AI 도구**: 코드 작성에 AI 코딩 도구의 도움을 받았고, LiDAR 설계와 통합, 실제 로봇 시험은 본인이 맡았습니다.
- **수상**: 청년 Physical AI 일경험 프로그램 최종 발표회 우수상(2026년 12월).

### 하드웨어 구성

| 노드 | 장비 | 역할 |
| :--- | :--- | :--- |
| 구동 | Hiwonder MechDog: ESP32, 코어리스 서보 8개, IMU, 초음파 | 보행, 온보드 안전 판정 |
| 카메라 | Seeed XIAO ESP32S3 Sense: OV3660, 8MB PSRAM | VGA MJPEG 송출 |
| 호스트 | Windows 11 PC: RTX 3080 10GB, i7-10700K, RAM 32GB | 추론, 판단, 관제 서버 |
| 측위 | FHL-LD19 2D LiDAR + ESP32 DevKit 중계 | 지도 작성과 구역 순찰용 스캔 |

## 시스템 아키텍처

노드끼리는 선으로 잇지 않고 Host PC 를 허브로 두는 스타 구조입니다. 로봇 위의 노드는 각자 전원을 가지며 Host 와만 무선으로 통신합니다.

![Host PC를 중심으로 XIAO 카메라, MechDog, LiDAR 중계 노드와 관제 브라우저가 연결된 시스템 구성도](docs/img/system-architecture.svg)

### 온보드 안전(Tier 1)과 Host 판단(Tier 2)을 나눈 이유

- **로봇 펌웨어(Tier 1)**: 링크 두절·저전압·초음파 근거리 정지처럼 늦으면 사고가 나는 자체 안전 정지는 로봇 펌웨어가 처리합니다. Host 가 꺼져도 로봇은 스스로 멈춥니다.
- **호스트 PC(Tier 2)**: 사람 확인·인증·경보처럼 AI 모델과 문맥이 필요한 판단과 LiDAR 정면 정지·비상정지 조건 판정은 GPU 가 있는 Host PC 가 처리합니다. 로봇에서는 AI 추론을 하지 않습니다([ADR-3](docs/DECISIONS.md#adr-3)).
- **래치 우선 원칙**: Host 는 로봇이 보고한 래치를 따라갈 뿐 로봇의 안전 판정을 덮어쓰지 않습니다. 결정의 근거는 [대표 설계 결정](docs/design-decisions.md)에 정리했습니다.

### 대표 판단 흐름: 경비 모드에서 사람을 만났을 때

```mermaid
flowchart TD
  P["순찰"] --> G{"300ms 창 안에 사람 검출 3회?"}
  G -->|"아니요"| P
  G -->|"예"| T["사람 확정, 접근·조준 뒤 고개 들기, L1 관찰"]
  T --> L{"미인증 L1 이 10초 지속?"}
  L -->|"대상 5초 미검출"| P
  L -->|"예"| W["L2 인증 요구, 인증 창 30초"]
  W --> V{"암구호 판정은?"}
  V -->|"불일치 1회째, 다시 말하기"| V
  V -->|"일치"| B{"새로 제시한 사원증이 등록 마커?"}
  B -->|"예"| OK["인증 성공, 6초 정지 뒤 순찰 복귀"]
  OK --> P
  V -->|"불일치 2회 또는 시간 초과"| A["L3 경보, 빨간 눈 2Hz 점멸"]
  B -->|"미등록 마커 2장 또는 시간 초과"| A
  W -->|"대상 5초 미검출"| A
  A --> M{"관리자가 경보 확인을 눌렀나?"}
  M -->|"아니요"| A
  M -->|"예"| P
```

분기와 수치는 [`config/config.yaml`](config/config.yaml)의 `detect_window_ms`·`detect_hits_required`·`l1_to_l2_hold_s`·`auth` 절과 같습니다. 판정이 늦게 도착하는 경우의 인증 창 연장 같은 세부 분기는 [사람 확인·추적](docs/features/person-tracking.md), [경비 모드 인증](docs/features/guard-auth.md), [대응 에스컬레이션](docs/features/escalation.md)에 있습니다.

## 핵심 기술

### 1. 실시간 제어와 안전

- **10Hz 고정 주기 통신**: Host 는 변화가 없어도 명령을 10Hz 로 송신하고, 로봇은 텔레메트리를 10Hz 로 보고합니다([PROTOCOL.md](docs/PROTOCOL.md)).
- **600ms 페일세이프 래치**: 로봇은 마지막 유효 명령 뒤 600ms 동안 다음 명령이 없으면 스스로 페일세이프로 래치합니다. 300ms 로는 무선 구간 지연 때문에 래치가 반복되는 것을 실측으로 확인해 정한 값입니다([ADR-39](docs/DECISIONS.md#adr-39), [사례 1](docs/case-studies/01-command-timeout.md)).
- **안전 해제 조건**: 사람이 해제를 누르고 로봇이 `safety_latched=false` 를 보고해야만 끝납니다. Host 가 보낸 값을 되돌려 받는 `state` 는 판단에 쓰지 않습니다([ADR-21](docs/DECISIONS.md#adr-21), [사례 3](docs/case-studies/03-echoed-state-self-lock.md)).
- **E-Stop 최우선**: E-Stop 명령은 다른 모든 조건보다 우선해 로봇을 래치합니다([제어 링크와 페일세이프](docs/features/failsafe.md)).
- **이중 장애물 정지**: 주행 중 정지는 호스트의 LiDAR 정면 정지(센서 중심 0.25m)가 먼저 맡고, 초음파가 7cm 미만의 새 표본을 연속 2회 읽으면 로봇이 전진을 멈추며 10cm 이상의 새 표본을 연속 5회 읽으면 스스로 풉니다. 초음파는 LiDAR 높이 아래의 낮은 물체를 막는 마지막 안전장치입니다([순찰 중 장애물 대응](docs/features/patrol-obstacle.md), [ADR-47](docs/DECISIONS.md#adr-47)).

### 2. 비전·ML 파이프라인

- **사람 검출**: YOLOX-S(Apache-2.0)를 ONNX Runtime DirectML 로 호스트 PC에서 돌립니다. 검출기 계열은 배포 라이선스를 기준으로 골랐습니다([ADR-24](docs/DECISIONS.md#adr-24), [models/README.md](models/README.md)).
- **시간 창 기반 사람 확정**: 연속 프레임 수가 아니라 300ms 고정 시간 창 안의 검출 횟수로 셉니다. 프레임 수로 정하면 추론률이 바뀔 때 오검출 억제 강도와 확인 지연이 함께 바뀌기 때문입니다([ADR-25](docs/DECISIONS.md#adr-25), [사례 2](docs/case-studies/02-person-gate-time-window.md)).
- **추적과 정지선**: IoU 로 ID 를 잇고, 박스 높이와 초음파 거리로 정지선을 정한 뒤 가로 편차로 정면을 맞춥니다([사람 확인·추적](docs/features/person-tracking.md)).
- **비동기 스트림 분리**: 스트림 수신과 추론은 제어 루프와 분리되어 있고, 추론이 밀리면 오래된 프레임을 버립니다([비전 스트림](docs/features/vision-stream.md)).
- **로컬 VLM 교차 확인**: 검출기가 말할 수 없는 장면(쓰러진 사람, 막힌 통로)은 로컬 VLM(Qwen2-VL-2B-Instruct)에 닫힌 질문으로 한 장씩 묻습니다. VLM 이 늦거나 실패해도 주행은 막히지 않습니다([VLM 단일 장면 판독](docs/features/vlm-reading.md)).
- **PPE(안전모·조끼) 검출**: 사람 크롭마다 직접 학습한 YOLOX-S(`ppe-v5`)를 돌리고, 로봇 카메라 직립 4구간 실측에서 합격 기준을 통과했습니다. 웅크림·머리 잘림, 그리고 로봇이 자세를 바꾼 뒤(`pitch-up`·`sit`)의 판정은 검증 범위 밖입니다([PPE 실기 검수](docs/PPE_ACCEPTANCE.md), [PPE 데이터 카드](docs/ppe-data-card.md)).

### 3. 백엔드와 관측성

- **FastAPI 관제 서버**: WebSocket 으로 여러 화면에 10Hz 상태를 보내고, 수동 조작과 비상정지를 받습니다([DASHBOARD.md](docs/DASHBOARD.md)).
- **사건 블랙박스**: 사건 당시의 JPEG, 판단 근거, 텔레메트리를 로그와 따로 보관합니다. 완성된 메타데이터가 없는 기록은 피드에 보이지 않습니다([`host/common/blackbox.py`](host/common/blackbox.py)).
- **SQLite 사건 이력**: 관제 화면 «기록 · 설정» 메뉴의 «사건 이력» 에서 검색·필터·순찰 판 목록·검토 저장을 수행합니다([ADR-46](docs/DECISIONS.md#adr-46), [DATA_MODEL.md](docs/DATA_MODEL.md)).
- **구조화 로그**: JSON Lines 형식이며, 샘플 로그를 테스트가 대조합니다([ENGINEERING_GUIDE.md](docs/ENGINEERING_GUIDE.md)).
- **가상 로봇**: [`tools/mock/mock_mechdog.py`](tools/mock/mock_mechdog.py)는 명령을 받고 텔레메트리를 응답하며 장애를 주입할 수 있어, 하드웨어 없이 런타임과 관제 화면을 재현합니다([tools/README.md](tools/README.md)).

## 성능 수치와 측정 조건

표에는 저장소 안에 원문 기록이 있는 수치만 넣었습니다. 기준 PC 는 RTX 3080·i7-10700K 이고, 9월 실기는 `mechdog-01`, 10-06 현장 실기는 시연 기체 `mechdog-02` 이며 둘 다 XIAO ESP32S3 Sense(OV3660, VGA) 카메라를 씁니다.

| 항목 | 수치 | 조건 | 원문 |
| :--- | :--- | :--- | :--- |
| 검출기 처리 시간 | 평균 8.2ms, p95 8.6ms | 2026-09-10, 기준 PC·DirectML, 전처리부터 후처리까지, n=50, 잡음 프레임(속도만 측정) | [design-decisions §4](docs/design-decisions.md), [ADR-24](docs/DECISIONS.md#adr-24) |
| 사람 검출 신뢰도 | 2\~3m 0.89\~0.92, 근거리 0.72\~0.79 / 확정 시점 0.546\~0.866 | 2026-09-10 실기 기준선(정면·밝은 조건, 임계 0.5) / 2026-09-15 `mechdog-01` 재측정 8건(대상이 프레임을 거의 채운 근거리) | [design-decisions §4](docs/design-decisions.md#4-범용-검출기는-라이선스로-골라-yolox-s-로-정한다), [WBS 3.3.3 실기 검증](docs/internal/WBS.md), [09-15 재측정](field_tests/results/20260915_4.4.3-event-feed/summary.md#관찰--48초에-게이트가-8번-열렸다-닫혔다) |
| 프레임 도착 → 검출 완료 | 평균 49.9ms → 24.4ms | 2026-09-10 실기, 같은 스트림에서 추론률 10fps 와 25fps 비교 | [ARCHITECTURE.md NFR-1.1](docs/ARCHITECTURE.md#nfr-11-을-어떻게-재는가-2026-09-09-확정) |
| PC ↔ 로봇 UDP 왕복 | 평균 3.2ms, 최대 15.4ms, 손실 0% | 2026-09-09 실기, XIAO VGA 25fps 200프레임을 수신하는 동안 | [ADR-23](docs/DECISIONS.md#adr-23) |
| 텔레메트리 수신률 | 10.00Hz (30초에 새 `seq` 300건) | 2026-09-17, `mechdog-01`, 반복된 값이 아니라 새 `seq` 로 계수 | [G1 검수 기록](field_tests/results/20260917_6.4.1-g1/summary.md) |
| 카메라 → 판단 → 정지 명령 | 최소 81ms, 최대 121ms (예산 250ms) | 2026-09-15, `mechdog-01`, 사슬을 끝까지 확정한 프레임 4장 | [E2E 측정](docs/measurements/2026-09-15-e2e-chain.md) |
| 관제 화면 FPV | 22.62fps (272장 / 11.982초) | 2026-09-15, 검출 박스 포함 브라우저 WebSocket, 순서 역전·JPEG 오류 0건 | [ADR-32](docs/DECISIONS.md#adr-32) |
| 초음파 반사 정지 | 9/9 통과, 상태 떨림 29회 → 0회 | 2026-09-17, `mechdog-01` 받침대 시험, 21cm 장애물, 해제 조건 수정 전후 비교. 당시 정지 거리는 25cm 였고 10-06 현장에서 7cm 로 개정했으며, 7cm 기준 받침대 시험은 하지 않았습니다(한계) | [반사 정지 실측](field_tests/results/20260917_3.2.6-obstacle-stop/summary.md), [ADR-47](docs/DECISIONS.md#adr-47) |
| 공장 시연 동선 한 바퀴 | 약 6분 완주(16:40\~16:46), 측위 일치율 0.74\~0.92, 완주한 판의 `LINK_LOST` 0회 | 2026-10-06, `mechdog-02`, 실내 4구역 시연 동선 `S0→A→B→C→D→S0`, LiDAR 동선 점 추종. 17:41 리허설에서도 완주했고, 이 세션 전체에서도 `LINK_LOST` 는 0회였습니다. 그날 기록된 세션 30행 전체의 `LINK_LOST` 는 12회(10세션)이며, 600초 연속 시험은 따로 하지 않았습니다(한계) | [10-06 현장 실측](docs/measurements/2026-10-06-field-patrol.md) |
| 쓰러짐 확정(규칙 + VLM 교차검증) | 3회 확정, VLM 판독 306ms(첫 회) | 2026-10-06, `mechdog-02`, 누움 규칙이 정지 3초를 채운 프레임을 VLM 에 한 번 더 물음 | [10-06 현장 실측](docs/measurements/2026-10-06-field-patrol.md) |

## 실제 시연

- **현장 완주 (2026-10-06)**: 시연 기체 `mechdog-02` 가 시연 동선 한 바퀴를 완주했습니다. 같은 날 리허설과 촬영에서 쓰러짐 확정, PPE 위반 경고, 관제 화면의 경보 확인 뒤 순찰 재개까지 이어서 확인했습니다.
- **화기 위험물 검출 상태**: 시연 기체가 쓰는 로봇 시점 합성 후보(`hazard-synth-v2`)가 실물 라이터 사진 오프라인 평가에서 0.87·0.88 로 검출한 것까지 확인했고, 로봇 실시간 재검증은 하지 않았습니다. 같은 날 이전 모델 `hazard-v1` 은 실물 라이터·보조배터리를 검출하지 못했으며, 보조배터리는 시연에서 뺐습니다([위험물 검출 기록](docs/measurements/2026-10-06-field-patrol.md#4-위험물-검출과-합성-학습-후보), [시연 시나리오](docs/features/factory-demo-scenario.md)).
- **시연 영상 및 집계**: 세션별 집계와 한계는 [10-06 현장 실측](docs/measurements/2026-10-06-field-patrol.md)에 있습니다. 공장 모드 한 바퀴와 경비 모드 인증·경보를 담은 시연 영상(3분 9초, 얼굴 모자이크)은 [demo-final 릴리스](https://github.com/PJW-1/mechadog/releases/tag/demo-final)에 있습니다.

## 한계와 미검증 범위

- **3D 관제 화면**: 앱에 내장된 예시 공장 장면(`factory-layout.json`)이며, 관제 서버(`/health`)가 응답하지 않을 때 표시되는 샘플 데이터입니다. 가상 카메라 창도 «예시 화면 · 실시간 아님» 으로 표기됩니다.
- **PPE 검증 범위**: `ppe-v5` 는 직립 4구간 XIAO 실측에서 합격했으나, 웅크림·머리 잘림과 로봇 자세 변경(`pitch-up`·`sit`) 뒤 판정은 검증 범위 밖입니다.
- **위험물 실시간 미검증**: `hazard-synth-v2` 는 실물 라이터 사진 오프라인 평가까지만 확인했고, 로봇 실시간 재검증은 하지 않았습니다.
- **초음파 7cm 및 장시간 연속 주행**: 초음파 정지 거리를 25cm 에서 7cm 로 개정한 뒤 받침대 시험을 다시 하지 않았습니다. 600초 연속 주행 시험도 따로 수행하지 않았습니다.
- **VLM 및 세션 재생 제약**: 로컬 2B VLM 은 두 장 비교에 실패해 한 장 판독으로만 한정했습니다. 세션 재생은 실기 기록 세션이 없어 합성 세션으로만 확인했습니다.

## 실행 방법 (로봇 없이 5분 안에 보기)

Python 3.12 이상이 필요합니다([`pyproject.toml`](pyproject.toml)).

### 기본 목업 실행

```sh
pip install -r requirements.txt
python tools/mock/mock_mechdog.py --device mechdog-01
python -m host.runtime --device mechdog-01 --robot-ip 127.0.0.1 --no-vision --dashboard-port 8000
```

첫째 줄은 의존성을 설치하고, 둘째 줄은 가상 로봇을 띄우고, 셋째 줄은 카메라 없이 런타임과 관제 서버를 띄웁니다. 둘째·셋째 명령은 서로 다른 터미널에서 실행한 뒤 [http://127.0.0.1:8000/](http://127.0.0.1:8000/) 을 엽니다(관제 화면 `/glass-preview/` 로 연결됩니다). 가상 로봇은 실제 로봇처럼 안전 잠금(`FAILSAFE`)이 걸린 채 켜지므로, 움직이려면 먼저 관제 화면의 «안전 해제 (RESET_SAFE)» 를 누릅니다. 실제 로봇에 연결한 상태에서는 관제 화면의 수동 조작이 로봇을 움직입니다.

### 저장된 LiDAR 지도·시연 동선 보기

위 기본 목업 실행의 두 프로세스를 종료한 뒤, 대신 아래 `mechdog-02` 명령 두 개를 서로 다른 터미널에서 실행합니다. LiDAR 장비는 필요 없고, 지도는 `maps/` 에서 읽습니다. 가상 로봇은 스캔을 보내지 않으므로 로봇 표시는 시작 자세 `S0` 에 머뭅니다.

```sh
python tools/mock/mock_mechdog.py --device mechdog-02
python -m host.runtime --device mechdog-02 --robot-ip 127.0.0.1 --no-vision --dashboard-port 8000 --lidar-device lidar-mock --pose-seed=-0.02,-0.694,-4.5 --reset-on-start
```

### 테스트 실행

하드웨어 없이 `pip install -r requirements-dev.txt` 뒤 `python -m pytest -q` 로 돌립니다(린트·커버리지 검사까지 포함한 명령은 [CONTRIBUTING 8절](CONTRIBUTING.md#8-로컬-검증-pr-전)). 외부 3D 장면 연결과 제어 화면의 미니맵은 [DASHBOARD.md](docs/DASHBOARD.md#외부-3d-장면과-제어-미니맵)에 정리했습니다.

## 해결한 어려운 문제

- [명령 타임아웃 300ms → 600ms](docs/case-studies/01-command-timeout.md): Host 는 제때 보냈지만 무선 구간 지연으로 로봇이 스스로 래치한 원인을 시리얼 로그로 확정했습니다.
- [10fps 추론이 진짜 검출의 절반 이상을 놓친 문제](docs/case-studies/02-person-gate-time-window.md): 실기 343프레임을 분석해 추론률과 판정 방식을 함께 바꿨습니다.
- [반향된 상태값 때문에 Host 가 스스로를 잠글 수 있었던 문제](docs/case-studies/03-echoed-state-self-lock.md): 반향되지 않는 플래그만 판단에 쓰도록 바꿨습니다.
- [로봇 I²C 경유 음성 파형 중계가 불가능했던 사례](docs/case-studies/04-i2c-voice-relay.md): 브리지를 직접 읽고 써서 한계를 확인하고 듣기와 말하기 경로를 나눴습니다.
- [공개 PPE 데이터 성능이 XIAO 에서 재현되지 않은 사례](docs/case-studies/05-ppe-domain-gap.md): 공개 test AP50 96.0 이던 후보가 15cm 로봇 카메라에서 정상 착용자에게 위반 경고를 4회 내 기각됐고, 채택 기준을 공개 점수에서 XIAO 실측으로 옮겼습니다. 이 기준으로 고른 `ppe-v5` 는 직립 4구간 실측에서 착용자 위반 확정 0회·판정 가능률 82.5% 로 합격했고, 합격 범위를 직립 4구간으로 줄인 한계는 사례 문서에 적었습니다.
- [부분 라벨이 맨머리를 «배경» 으로 가르친 사례](docs/case-studies/06-partial-label-background.md): 3,219장 중 544장에 머리 라벨이 없었고, 라벨이 빠진 사람을 학습에서 빼는 검사를 도구와 시험에 넣었습니다. 같은 조건 재평가는 없습니다.
- [TRACK 좌우 비대칭을 회전율 곡선으로 고친 사례](docs/case-studies/07-track-turn-asymmetry.md): 두 점으로 세운 데드밴드 값이 틀렸음을 IMU 회전율 곡선으로 확인하고, 보정을 −5.0° 로 내려 드리프트를 거스르는 쪽에만 더했습니다.
- [VLM 두 장 비교 실패와 한 장 판독 한정](docs/case-studies/08-vlm-two-image-compare.md): 로컬 2B VLM 이 같은 사진 두 장을 «다르다» 고 답해, VLM 사용을 한 장 판독으로 한정했습니다. 이후 구역 변화 감지는 폐기했고([ADR-44](docs/DECISIONS.md#adr-44)), 쓰러짐 확정은 규칙 확정 프레임 한 장을 VLM 에 교차 확인하는 방식으로 바꿨습니다([ADR-47](docs/DECISIONS.md#adr-47)).
- [bbox 높이 정지선이 화면 밖이었던 사례](docs/case-studies/09-bbox-height-stop-line.md): 기존 정지선 490px 이 VGA 높이 480px 을 넘어, 정지선을 화면 안으로 옮기고 초음파 40cm 를 더했습니다.
- [추론 환경 차이로 «빈 결과» 가 나온 사례](docs/case-studies/10-model-provider-mismatch.md): DirectML·패키지 충돌·전처리 규약 어긋남이 오류 없이 빈 결과나 느린 CPU 로 나타나, 전처리 계약과 EP 선택 기록을 두었습니다.

## 개발 방식

- **테스트**: 하드웨어 없이 도는 pytest 5,000여 건(166개 파일, 2026-10-09 기준)이 FSM 전이, 패킷 파싱, 안전 판정을 검사합니다. 관제 화면은 node 테스트(jsdom)로 따로 검사합니다.
- **CI 게이트**: [`ci.yml`](.github/workflows/ci.yml)이 ruff 린트·포맷, mypy 타입 검사, pytest(`host`·`tools` 커버리지 80% 미만이면 실패), 펌웨어 3종 arduino-cli 빌드와 펌웨어 정적 분석을 PR 마다 돌리고, [`web.yml`](.github/workflows/web.yml)이 관제 화면 테스트와 정적 검사를 돌립니다.
- **문서·코드 일치 검사**: [ARCHITECTURE.md](docs/ARCHITECTURE.md)의 상태 전이표와 코드의 전이표가 같은지를 테스트가 대조하고([`tests/test_fsm.py`](tests/test_fsm.py)), 작업 목록 생성 결과가 원본과 같은지(`wbs_assignments.py --check`)와 문서 상대 링크가 실제 파일을 가리키는지(`check_doc_links.py`)를 CI 가 확인합니다.
- **커밋과 병합**: 커밋은 Conventional Commits 규약을 따릅니다. `main`·`dev` 는 보호 브랜치라 모든 변경이 PR 로 들어오며, 필수 검사 네 가지(Python Quality, Firmware Quality, MechDog-Motion 빌드, XIAO-Vision 빌드)를 통과해야 병합됩니다([CONTRIBUTING](CONTRIBUTING.md)). 병합된 PR 은 479건입니다(2026-10-09 기준).
- **라이선스**: 저장소 코드는 [Apache-2.0](LICENSE)입니다. 검출 모델 가중치는 저장소에 넣지 않고 `python tools/fetch_models.py` 로 받으며, 출처와 라이선스는 [models/README.md](models/README.md)에 있습니다. 제조사 모션 라이브러리는 라이선스 표기가 없어 저장소에 넣지 않습니다([ADR-20](docs/DECISIONS.md#adr-20)).

## 더 읽기

- [코드 읽는 순서](docs/code-tour.md): 처음 코드를 열 때 어느 파일부터 볼지와 5분 안에 목업으로 돌려 보는 방법입니다.
- [문서 색인](docs/README.md)
- [기능별 판단 흐름도 9건](docs/features/)
- [대표 설계 결정](docs/design-decisions.md)
- [설계 결정 기록(ADR 47건)](docs/DECISIONS.md)
- [실기 시험 기록](field_tests/README.md)
- [PPE 데이터 카드](docs/ppe-data-card.md): 배포 모델 `ppe-v5` 의 구조·전처리·클래스 규칙·평가 근거를 한곳에 모았고, 원문에서 확인하지 못한 값은 «확인 못 함» 으로 적었습니다.
- [PPE 전처리·후처리 ablation](field_tests/results/20261006_ppe-xiao/ablation.md): 기록된 판정으로는 XIAO 기준을 재현했지만, 저장된 프레임이 판정을 덧그린 이미지라 재추론이 필요한 변형은 무효이고 누적 규칙 축만 유효합니다.
- [세션 재생 결과](field_tests/results/20261006_session-replay/summary.md): 기록 세션을 Runtime 에 다시 넣어 명령·FSM 전이·경보 단계를 맞춰 본 기록으로, 재생할 실기 세션이 없어 합성 세션으로만 확인했습니다.

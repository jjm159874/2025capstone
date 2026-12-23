# 🧗 Climbing Beta
### Computer Vision-Based Climbing Hold Detection & Laser Guidance System

**초보 클라이머를 위한 AI 기반 클라이밍 홀드 인식 및 실시간 경로 안내 시스템**

## 프로젝트 요약
YOLO 기반 홀드 검출, depth camera 기반 3D 좌표 추정, MediaPipe 기반 인체 관절 추적 기술을 결합하여 사용자의 클라이밍 동작을 분석하고, 서보모터와 레이저 포인터를 통해 다음 목표 홀드를 안내하는 시스템입니다.

<!-- 대표 시연 이미지 또는 GIF 삽입 -->
<!-- 예시: ![Climbing Beta Demo](docs/images/demo.gif) -->

---

## 🎯 Key Features

| Feature | Description |
|---|---|
| **Hold Detection** | YOLO Segmentation 기반 클라이밍 홀드 검출 및 위치·색상 인식 |
| **3D Position Estimation** | Stereo Vision을 이용한 홀드의 3차원 좌표 계산 |
| **Human Pose Tracking** | MediaPipe 기반 실시간 인체 관절 위치 추적 |
| **Laser Guidance** | 서보모터 제어를 통한 목표 홀드 방향 레이저 안내 |
| **Climbing Progress Monitoring** | 관절 위치와 홀드 영역의 상호작용을 분석하여 목표 도달 여부 판단 |
| **Route Management** | CSV 기반 클라이밍 경로 관리 및 다음 목표 홀드 자동 전환 |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Stereo Camera Input"] --> B["YOLO Hold Detection"]
    B --> C["Hold Matching & ID Assignment"]
    C --> D["Stereo Vision 3D Reconstruction"]
    D --> E["Target Hold Position"]

    F["Camera Image"] --> G["MediaPipe Pose Tracking"]
    G --> H["Joint Position Analysis"]

    E --> I["Target & Contact Monitoring"]
    H --> I

    I --> J["Route Progress Management"]
    J --> K["Servo Angle Calculation"]
    K --> L["Arduino Servo Control"]
    L --> M["Laser Pointer Guidance"]
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Computer Vision | OpenCV, YOLO, MediaPipe |
| 3D Vision | Stereo Vision, Camera Calibration, Triangulation |
| Hardware | Stereo Cameras, Arduino, Servo Motors |
| Data Processing | NumPy, CSV |
| Model | YOLO Segmentation |

## 📊 Project Results

- **3,700+** 클라이밍 홀드 이미지 데이터 확보
- **98%** 홀드 인식 정확도
- **200+** 데이터 기반 테스트 수행
- 실제 클라이밍 환경에서 시스템 통합 및 검증

---


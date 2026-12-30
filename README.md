# 🧗 Climbing Beta
### AI-Based Climbing Hold Detection & Laser Guidance System

**초보 클라이머를 위한 AI 기반 클라이밍 홀드 인식 및 실시간 경로 안내 시스템**

***요약***
Intel RealSense Depth Camera와 Computer Vision 기술을 활용하여 클라이밍 홀드를 인식하고, 사용자의 관절 움직임을 통해 성공/실패 판단을 통해 클라이밍을 보조하는 시스템이다.
Depth Camera/YOLO-홀드 검출, Depth Camera/Mediapipe-3D기반으로 인체 관절 추적을 통하여 사용자가 목표 홀드에 도달했는지 판단, 서보모터+레이저 포인터 : 목표 홀드를 포인팅해준다.

<!-- 프로젝트 대표 시연 GIF -->

<!-- Project Demo GIFs -->

## 🎥 Project Demonstration

<table>
  <tr>
    <td align="center" width="50%">
      <b>System Implementation</b>
      <br/>
      <img src="image/b_block_demo.gif" width="100%"/>
      <sub>AI 기반 홀드 인식 및 시스템 동작 테스트</sub>
    </td>
    <td align="center" width="50%">
      <b>Real-world Demonstration</b>
      <br/>
      <img src="image/inu_demo.gif" width="100%"/>
      <sub>실제 클라이밍장에서의 경로 안내 시연</sub>
    </td>
  </tr>
</table>

---

---

## 🎯 Key Skills

| Skill | Description |
|---|---|
| **AI Hold Detection** | YOLO 기반 클라이밍 홀드 검출 및 위치·색상 인식 |
| **Depth-based 3D Localization** | Intel RealSense의 Depth 정보를 활용한 홀드의 3차원 위치 추정 |
| **Human Pose Estimation** | MediaPipe 기반 실시간 인체 관절 위치 추적 |
| **Grip & Block Detection** | 손·발과 홀드의 상호작용 및 신체에 의한 홀드 가림 판별 |
| **Real-Time Monitoring** | 사용자 동작을 분석하여 목표 홀드 도달 여부 판단 |
| **Laser Guide** | Arduino와 서보모터를 이용한 목표 홀드 레이저 가이드 |
| **Voice Feedback** | 음성 안내를 통한 클라이밍 성공/실패 안내 |

## 🏗️ System Architecture(수정필요!!)

```mermaid
flowchart TD
    A["Intel RealSense Depth Camera"]
    A --> B["RGB Image"]
    A --> C["Depth Image"]

    B --> D["YOLO Hold Detection"]
    B --> E["MediaPipe Pose Estimation"]

    C --> F["Depth Extraction"]
    D --> G["Hold Pixel Coordinates"]
    G --> F

    F --> H["3D Hold Position"]
    E --> I["Joint Coordinates"]

    H --> J["Grip & Occlusion Analysis"]
    I --> J

    J --> K["Climbing Progress Monitoring"]
    K --> L["Target Route Management"]

    L --> M["Servo Angle Calculation"]
    M --> N["Arduino Servo Control"]
    N --> O["Laser Guidance"]

    K --> P["Voice Feedback"]
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python, C/C++ |
| Computer Vision | OpenCV, YOLO |
| Pose Estimation | MediaPipe |
| Depth Sensing | Intel RealSense |
| 3D Position Estimation | Depth-based 3D Localization |
| Embedded System | Arduino |
| Actuator Control | MG996R Servo Motor |
| Voice Feedback | gTTS |
| Data Processing | NumPy, CSV |

## 📊 Project Results

- **3,700+** 클라이밍 홀드 이미지 데이터 확보
- **98%** 홀드 인식 정확도
- **200+** 테스트 데이터 기반 검증
- 실제 클라이밍 환경에서 Depth Camera 및 서보모터 통합 시스템 구현

---


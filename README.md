<div align="center">

### [🇺🇸 English](#-english) &nbsp;·&nbsp; [🇰🇷 한국어](#-한국어)

</div>

<br/>

<a id="-english"></a>
## 🇺🇸 English

<div align="center">
  <img width="600" alt="app preview" src="https://github.com/user-attachments/assets/3a571d68-dc94-4919-b9d8-1d1e53443e08" />
</div>

<br/>

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

</div>

<br/>

# Retouch Your Photo

### 1. Overview

**Retouch Your Photo** is a **Flutter-based real-time shooting guide app** for people who want to take better photos.

Instead of judging a photo against a generic "well-taken photo" standard, it provides guidance based on a **custom AI model trained on a specific photographer's unique style** within a given category (e.g. food, portrait). Users can follow the composition and mood of the photographer they choose, in real time, while shooting.

**Key Features**

| Feature | Description |
|---|---|
| 📸 Real-time shooting guide | Live composition feedback directly on the camera screen |
| 🎨 Photographer style model | Custom AI model trained on a specific photographer's photo characteristics |
| 🍽️ Category support | Separate models for Food and Portrait categories |
| 🧭 6-axis guidance | Left/Right · Up/Down · Forward/Backward · Tilt · Rotation · Good |

<br/>

**Guidance Details**

```
← →  Move left / right     ↑ ↓  Move up / down     ↕  Move forward / backward
↺    Adjust tilt            ↻    Adjust rotation     ✅  Optimal composition (Good)
```

<br/>

### 2. Model Architecture

<div align="center">
  <img width="650" alt="model architecture" src="https://github.com/user-attachments/assets/d1f15672-478c-446e-9797-1da83d3ff691" />
</div>

**Overview**

The AI model behind this service isn't a simple reuse of an existing open-source model. It's a **custom model built from scratch by combining existing architectures and redesigning parts of their structure**.

- Collected a specific photographer's photos and trained the model per category
- Extracted style features such as composition, lighting, and color tone
- Applied a lightweight structure optimized for real-time inference

<br/>

**Model Details**

- **YOLO** – detects object position, followed by custom post-processing
- **Depth Estimator** – extracts the 3D perspective of the frame, followed by post-processing
- **MobileNet** – extracts a base feature map from the frame
- **Embedding** – extracts the style features of a specific photographer
- **Regression Layer** – a fully-connected layer that concatenates the feature maps above and outputs a `(○, 6)` statistical value

<br/>

### 3. Demo

<div align="center">
  <img src="demo.gif" width="300" alt="Retouch Your Photo Demo" />
</div>

<br/>

### 4. Tech Stack

| Category | Stack |
|---|---|
| Framework | Flutter, Dart |
| On-device inference | PyTorch Lite (`flutter_pytorch_lite`) |
| Camera / Image | `camera`, `image` |
| State management | `provider` |
| Native interop | `ffi` |
| Platform / Storage | `permission_handler`, `path_provider` |
| Model training | Python, Jupyter Notebook (`train_model.ipynb`) |

<br/>

### 5. Directory Structure

```
Retouch_Your_Photo/
├── android/                          # Android platform project
├── ios/                              # iOS platform project
├── assets/
│   ├── imgs/                         # Sample images used in the app
│   └── models/                       # Trained AI models (TorchScript .ptl)
│       ├── detection_model.ptl       # YOLO-based object detection model
│       ├── depth_estimator.ptl       # Depth / perspective estimation model
│       ├── food_model.ptl            # Food-category style guidance model
│       └── person_model.ptl          # Portrait-category style guidance model
├── lib/
│   ├── main.dart                     # App entry point
│   ├── models/
│   │   └── guidance_result.dart      # Data model for 6-axis guidance results
│   ├── screens/
│   │   ├── home_screen.dart              # Home / landing screen
│   │   ├── photographer_selection_screen.dart  # Category & photographer style selection
│   │   └── camera_screen.dart            # Real-time camera guidance screen
│   └── services/
│       └── ai_model_service.dart     # Loads models and runs on-device inference
├── test/
│   └── widget_test.dart              # Flutter widget tests
├── train_model.ipynb                 # Model training notebook
├── demo.gif                          # Demo animation used in this README
├── pubspec.yaml                      # Flutter project & dependency configuration
└── README.md                         # Project documentation (this file)
```

<br/>

### 6. References

- [Retouch Your Photo – Velog write-up](https://velog.io/@chiyeon01/Project-Retouching-Your-Photo)
- [Retouch Your Photo – Presentation slides](https://www.canva.com/design/DAHAiN_OG68/3itKJNmlflSALfVwwKLIfw/edit?utm_content=DAHAiN_OG68&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

<br/>

<div align="right">

[⬆ Back to top](#-english--한국어)

</div>

<br/>

---

<br/>

<a id="-한국어"></a>
## 🇰🇷 한국어

<div align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/3a571d68-dc94-4919-b9d8-1d1e53443e08" />
</div>

<br/>

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

</div>

<br/>

# Retouch Your Photo

### 1. 서비스 개요

**Retouch Your Photo**는 사진을 더 잘 찍고 싶은 사람들을 위한 **Flutter 기반 실시간 촬영 가이드 앱**입니다.

단순히 "잘 찍힌 사진"을 기준으로 피드백을 주는 것이 아니라, **음식·인물 등 특정 카테고리**에서 **특정 작가의 고유한 스타일**로 학습된 커스텀 AI 모델을 기반으로 가이드라인을 제공합니다. 사용자는 원하는 작가의 감성과 구도를 실시간으로 따라가며 촬영할 수 있습니다.

**주요 기능**

| 기능 | 설명 |
|---|---|
| 📸 실시간 촬영 가이드 | 카메라 화면에서 실시간으로 구도 피드백 제공 |
| 🎨 작가 스타일 학습 모델 | 특정 작가의 사진 특징을 학습한 커스텀 AI 모델 적용 |
| 🍽️ 카테고리 지원 | 음식(Food), 인물(Portrait) 카테고리별 모델 제공 |
| 🧭 6축 가이드라인 | 좌우 / 위아래 / 앞뒤 / 기울기 / 회전 / 좋음 |

<br/>

**촬영 가이드라인 상세**

```
← →  좌우 이동    ↑ ↓  위아래 이동    ↕  앞뒤 이동
↺    기울기 조정   ↻    회전 조정      ✅  최적 구도 (좋음)
```

<br/>

### 2. 모델 아키텍처

<div align="center">
  <img width="650" alt="image" src="https://github.com/user-attachments/assets/d1f15672-478c-446e-9797-1da83d3ff691" />
</div>

**모델 개요**

본 서비스의 AI 모델은 기존의 공개된 모델을 단순 활용하는 것이 아니라, **기존 모델들을 결합하고 일부 구조를 새롭게 설계하여 세상에 없는 커스텀 모델**을 직접 구축하였습니다.

- 특정 작가의 사진 데이터를 수집하여 카테고리별로 학습
- 작가의 구도·조명·색감 등 스타일 특성을 추출
- 실시간 추론에 최적화된 경량화 구조 적용

<br/>

**모델 세부내용**

- **YOLO:** 객체 위치를 탐지한 후 자체적인 processing
- **Depth Estimator:** 프레임의 3D 원근감 추출 후 processing
- **MobileNet:** 프레임의 기본적인 feature map 추출
- **Embedding:** 특정 작가의 특징 추출
- **Regression Layer:** concate된 feature map을 토대로 (○, 6) 형태의 통계적 값을 반환하는 fully-connected-layer

<br/>

### 3. 데모 영상

<div align="center">
  <img src="demo.gif" width="300" alt="Retouch Your Photo Demo" />
</div>

<br/>

### 4. 기술 스택

| 분류 | 스택 |
|---|---|
| 프레임워크 | Flutter, Dart |
| 온디바이스 추론 | PyTorch Lite (`flutter_pytorch_lite`) |
| 카메라 / 이미지 | `camera`, `image` |
| 상태 관리 | `provider` |
| 네이티브 연동 | `ffi` |
| 플랫폼 / 저장소 | `permission_handler`, `path_provider` |
| 모델 학습 | Python, Jupyter Notebook (`train_model.ipynb`) |

<br/>

### 5. 디렉터리 구조

```
Retouch_Your_Photo/
├── android/                          # Android 플랫폼 프로젝트
├── ios/                               # iOS 플랫폼 프로젝트
├── assets/
│   ├── imgs/                          # 앱에서 사용하는 샘플 이미지
│   └── models/                        # 학습된 AI 모델 (TorchScript .ptl)
│       ├── detection_model.ptl        # YOLO 기반 객체 탐지 모델
│       ├── depth_estimator.ptl        # 원근감(Depth) 추정 모델
│       ├── food_model.ptl             # 음식 카테고리 스타일 가이드 모델
│       └── person_model.ptl           # 인물 카테고리 스타일 가이드 모델
├── lib/
│   ├── main.dart                      # 앱 진입점
│   ├── models/
│   │   └── guidance_result.dart       # 6축 가이드 결과 데이터 모델
│   ├── screens/
│   │   ├── home_screen.dart               # 홈 화면
│   │   ├── photographer_selection_screen.dart  # 카테고리·작가 스타일 선택 화면
│   │   └── camera_screen.dart             # 실시간 카메라 가이드 화면
│   └── services/
│       └── ai_model_service.dart      # 모델 로드 및 온디바이스 추론 처리
├── test/
│   └── widget_test.dart               # Flutter 위젯 테스트
├── train_model.ipynb                  # 모델 학습 노트북
├── demo.gif                           # README에 사용된 데모 애니메이션
├── pubspec.yaml                       # Flutter 프로젝트 및 의존성 설정
└── README.md                          # 프로젝트 문서 (본 파일)
```

<br/>

### 6. 추가 레퍼런스

- [Retouch Your Photo VELOG](https://velog.io/@chiyeon01/Project-Retouching-Your-Photo)
- [Retouch Your Photo PPT](https://www.canva.com/design/DAHAiN_OG68/3itKJNmlflSALfVwwKLIfw/edit?utm_content=DAHAiN_OG68&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

<br/>

<div align="right">

[⬆ Back to top](#-english--한국어)

</div>

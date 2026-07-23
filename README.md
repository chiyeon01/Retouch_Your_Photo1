<div align="right">

**🇺🇸 English** | [🇰🇷 한국어](README.ko.md)

</div>

# 📸 Retouch Your Photo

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

## 1. Overview

**Retouch Your Photo** is a **Flutter-based real-time shooting guide app** for people who want to take better photos.

Instead of judging a photo against a generic "well-taken photo" standard, it provides guidance based on a **custom AI model trained on a specific photographer's unique style** within a given category (e.g. food, portrait). Users can follow the composition and mood of the photographer they choose, in real time, while shooting.

### Key Features

| Feature | Description |
|---|---|
| 📸 Real-time shooting guide | Live composition feedback directly on the camera screen |
| 🎨 Photographer style model | Custom AI model trained on a specific photographer's photo characteristics |
| 🍽️ Category support | Separate models for Food and Portrait categories |
| 🧭 6-axis guidance | Left/Right · Up/Down · Forward/Backward · Tilt · Rotation · Good |

<br/>

### Guidance Details

```
← →  Move left / right     ↑ ↓  Move up / down     ↕  Move forward / backward
↺    Adjust tilt            ↻    Adjust rotation     ✅  Optimal composition (Good)
```

<br/>

## 2. Model Architecture

<div align="center">
  <img width="650" alt="model architecture" src="https://github.com/user-attachments/assets/d1f15672-478c-446e-9797-1da83d3ff691" />
</div>

### Overview

The AI model behind this service isn't a simple reuse of an existing open-source model. It's a **custom model built from scratch by combining existing architectures and redesigning parts of their structure**.

- Collected a specific photographer's photos and trained the model per category
- Extracted style features such as composition, lighting, and color tone
- Applied a lightweight structure optimized for real-time inference

<br/>

### Model Details

- **YOLO** – detects object position, followed by custom post-processing
- **Depth Estimator** – extracts the 3D perspective of the frame, followed by post-processing
- **MobileNet** – extracts a base feature map from the frame
- **Embedding** – extracts the style features of a specific photographer
- **Regression Layer** – a fully-connected layer that concatenates the feature maps above and outputs a `(○, 6)` statistical value

<br/>

## 3. Demo

<div align="center">
  <img src="demo.gif" width="300" alt="Retouch Your Photo Demo" />
</div>

<br/>

## 4. Tech Stack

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

## 5. Directory Structure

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
├── README.md                         # Project documentation (English)
└── README.ko.md                      # Project documentation (Korean)
```

<br/>

## 6. References

- [Retouch Your Photo – Velog write-up](https://velog.io/@chiyeon01/Project-Retouching-Your-Photo)
- [Retouch Your Photo – Presentation slides](https://www.canva.com/design/DAHAiN_OG68/3itKJNmlflSALfVwwKLIfw/edit?utm_content=DAHAiN_OG68&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

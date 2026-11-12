# 🧠 GestureForge Med 3D
### A Real-Time Gesture-Controlled 3D Anatomical Visualization & Medical Learning Platform

GestureForge Med 3D is an interactive, browser-based anatomical visualization platform that combines **Computer Vision, Artificial Intelligence, 3D Graphics and Human-Computer Interaction** to transform the way users explore human anatomy.

Using a standard webcam and MediaPipe hand tracking, the application enables users to interact with realistic 3D anatomical models through natural hand gestures, eliminating the need for continuous mouse and keyboard interaction.

The platform brings together interactive anatomical exploration, gesture-based manipulation, simulated physiological monitoring, and educational medical resources in one environment.

---

## 📌 Table of Contents

1. Project Overview
2. Problem Statement
3. Key Features
4. Supported Anatomical Models
5. Gesture Recognition System
6. System Architecture
7. Technology Stack
8. Project Structure
9. Installation and Setup
10. Application Workflow
11. Core Algorithms
12. Educational Applications
13. Future Enhancements
14. Limitations and Disclaimer
15. Author

---

## 🎯 1. Project Overview

Traditional anatomical education often relies on textbooks, static illustrations, physical anatomical models and conventional digital visualization tools.

These approaches can make it difficult to understand the spatial relationships between anatomical structures and explore internal organ components interactively.

GestureForge Med 3D addresses this challenge through an immersive, touchless 3D visualization environment.

The system captures hand movements through a webcam, processes hand landmarks using MediaPipe, recognizes gestures and translates them into corresponding interactions within a Three.js 3D environment.

### Core Objectives

- Develop an interactive 3D anatomical visualization environment.
- Implement real-time hand tracking using computer vision.
- Enable touchless interaction with anatomical models.
- Support anatomical exploration and exploded-view dissection.
- Integrate educational physiological visualization.
- Provide contextual anatomical information and clinical learning resources.

---

## 🚨 2. Problem Statement

Conventional anatomical learning methods have several limitations:

- Static diagrams cannot adequately demonstrate three-dimensional anatomical relationships.
- Physical anatomical models offer limited flexibility for internal exploration.
- Traditional computer interfaces require continuous mouse and keyboard interaction.
- Understanding complex internal structures can be challenging for beginners.
- Medical learning resources are often distributed across multiple platforms.

GestureForge Med 3D aims to provide a unified interactive environment where users can explore anatomical structures through natural gestures and supporting educational visualizations.

---

## ✨ 3. Key Features

### 🖐️ A. Real-Time Hand Tracking

- Webcam-based hand tracking.
- MediaPipe Tasks Vision integration.
- Detection of 21 hand landmarks.
- Real-time gesture recognition.
- Mapping of hand coordinates to 3D viewport coordinates.

### 🫀 B. Interactive 3D Anatomical Visualization

Explore multiple human anatomical structures:

- Heart
- Brain
- Lungs
- Kidneys
- Eyes

The application uses Three.js to render and manipulate 3D anatomical models within a browser-based environment.

### 🔬 C. Exploded-View Anatomical Dissection

The exploded-view mechanism allows users to separate selected anatomical sections from their original positions.

This helps visualize internal structures and understand the spatial arrangement of different components.

### 🎯 D. Component Selection and Inspection

The component inspection system supports:

- Interactive 3D object selection.
- Raycasting-based object detection.
- Anatomical component highlighting.
- Coordinate and component information.
- Contextual inspection of selected structures.

### 📈 E. Physiological Visualization

The platform includes educational physiological visualization modules:

- Simulated Lead II ECG waveform.
- P, Q, R, S and T waveform representation.
- Synthesized S1 and S2 heart sounds.
- Interactive physiological monitoring interface.

### 📚 F. Medical Knowledge Integration

- Anatomical information retrieval.
- Wikipedia REST API integration.
- Contextual educational information.
- Clinical case studies.
- Student self-assessment and quiz functionality.

---

## ✋ 4. Gesture Recognition System

The application uses MediaPipe hand landmarks to identify hand configurations and translate them into application commands.

| Hand Gesture | Interaction |
|---|---|
| Pinch | Select or interact with anatomical components |
| Open Palm | Pause or freeze gesture-driven interaction |
| Closed Fist | Control camera orbit |
| Two-Finger Gesture | Zoom interaction |
| Thumbs-Up | Trigger the documented dissection interaction |

### How Gesture Recognition Works

1. The webcam captures the user's hand movements.
2. MediaPipe detects 21 hand landmarks.
3. The gesture recognition module evaluates landmark positions.
4. Mathematical conditions determine the recognized gesture.
5. Gesture controls translate the recognized gesture into an application action.
6. Three.js updates the 3D scene accordingly.

### Pinch Detection

The pinch gesture is detected by calculating the Euclidean distance between the thumb tip and index fingertip.

The distance is calculated using:

d = √((x₁ − x₂)² + (y₁ − y₂)²)

When the distance falls below the configured threshold, the system identifies a pinch gesture.

### Coordinate Transformation

Hand coordinates are converted into Three.js Normalized Device Coordinates (NDC).

This allows the system to map webcam positions to the 3D viewport for interactive selection.

---

## 🏗️ 5. System Architecture

GestureForge Med 3D follows a modular architecture consisting of four major processing layers.

### Layer 1: Input Layer
- Webcam video stream.
- User hand movements.
- Browser camera permissions.

### Layer 2: Computer Vision Layer
- MediaPipe Tasks Vision.
- Hand landmark detection.
- Gesture classification.
- Coordinate processing.

### Layer 3: 3D Visualization Layer
- Three.js scene management.
- Camera and lighting configuration.
- Anatomical model loading.
- Raycasting and object selection.
- Exploded-view transformations.

### Layer 4: Educational and Telemetry Layer
- ECG waveform visualization.
- Heart sound synthesis.
- Anatomical information retrieval.
- Clinical case studies.

### Overall Data Flow

```text
        USER HAND MOVEMENTS
                |
                v
          WEBCAM INPUT
                |
                v
      MEDIAPIPE HAND TRACKING
                |
                v
       21 HAND LANDMARKS
                |
                v
       GESTURE RECOGNITION
                |
                v
       COORDINATE MAPPING
                |
                v
       GESTURE CONTROLS
                |
                v
         THREE.JS ENGINE
                |
       +--------+--------+
       |        |        |
       v        v        v
    MODEL    SELECTION  CAMERA
    LOADING  & INSPECT  CONTROL
       |        |        |
       +--------+--------+
                |
                v
      ANATOMICAL VISUALIZATION
                |
                v
       EDUCATIONAL MODULES
       ECG / HEART SOUNDS /
       MEDICAL INFORMATION
```

---

## 🛠️ 6. Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript (ES Modules) | Application logic |
| Three.js | 3D rendering and scene management |
| WebGL | Hardware-accelerated graphics |
| MediaPipe Tasks Vision | Hand tracking and landmark detection |
| Vite | Development server and build tooling |
| HTML5 | Application structure |
| CSS3 | User interface styling |
| Web Audio API | Heart sound synthesis |
| HTML5 Canvas | ECG waveform visualization |
| REST API | External educational information retrieval |

### Core Dependencies

- `three`
- `@mediapipe/tasks-vision`
- `vite`

---

## 📂 7. Project Structure

```text
gestureforge-3d/
│
├── public/
│   └── models/
│       ├── heart/
│       ├── brain/
│       ├── lungs/
│       ├── kidneys/
│       └── eyes/
│
├── src/
│   ├── gestures/
│   │   ├── handTracker.js
│   │   ├── gestureRecognition.js
│   │   └── gestureControls.js
│   │
│   ├── scene/
│   │   ├── sceneManager.js
│   │   ├── heartLoader.js
│   │   └── organBuilder.js
│   │
│   ├── features/
│   │   ├── explodedView.js
│   │   ├── selection.js
│   │   └── componentInspector.js
│   │
│   ├── ui/
│   │   ├── ecgMonitor.js
│   │   ├── wikipediaModal.js
│   │   ├── caseStudyPanel.js
│   │   └── anatomyPanel.js
│   │
│   └── audio/
│       └── heartAudio.js
│
├── index.html
├── package.json
├── package-lock.json
├── PROJECT_REPORT.md
├── PROJECT_DOCUMENTATION.html
└── README.md
```

*Note: This is a logical overview of the documented modules. Verify individual filenames and model assets against the latest source tree before using it as an exact directory inventory.*

---

## 🚀 8. Installation and Setup

### Prerequisites

- Node.js
- npm
- Visual Studio Code (recommended)
- A webcam
- A modern browser supporting WebGL

### Step 1: Clone the Repository

```bash
git clone https://github.com/kirti52297772/gestureforge-3d.git
```

### Step 2: Navigate to the Project

```bash
cd gestureforge-3d
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

### Step 5: Open the Application

Open the local development URL displayed by Vite, usually:

```text
http://localhost:5173
```

### Step 6: Enable Webcam Access

- Open the application.
- Enable the camera functionality.
- Allow browser camera permissions.
- Position your hand within the webcam's field of view.
- Begin interacting with the 3D environment.

### Production Build

To generate an optimized production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

---

## ⚙️ 9. Application Workflow

The application operates through the following sequence:

**Step 1 — Camera Initialization**

The browser requests webcam access and initializes the video stream.

**Step 2 — Hand Landmark Detection**

MediaPipe identifies the hand and extracts its 21 landmarks.

**Step 3 — Gesture Classification**

The gesture recognition module evaluates the relative positions of fingertips and joints.

**Step 4 — Interaction Processing**

The gesture control module converts detected gestures into application commands.

**Step 5 — 3D Scene Updates**

Three.js processes camera transformations, object selection and anatomical model interactions.

**Step 6 — Educational Visualization**

The application presents relevant anatomical information, physiological visualizations and learning resources.

---

## 🧮 10. Core Algorithms and Technical Concepts

### A. Euclidean Distance

Used to measure the distance between the thumb and index fingertips for pinch recognition.

### B. Landmark-Based Gesture Recognition

Uses relative landmark positions and finger-extension conditions to distinguish different gestures.

### C. Normalized Device Coordinates

Converts webcam coordinates into the coordinate system used by the Three.js viewport.

### D. Raycasting

Projects a ray into the 3D scene to identify which mesh or anatomical hotspot intersects the user's selection position.

### E. Vector Interpolation

Exploded-view transformations use vector-based displacement to move anatomical sections away from their original positions.

The general interpolation model is:

P(t) = P₀ + tV

Where:

- P₀ represents the original position.
- V represents the displacement vector.
- t represents the transformation progress.

### F. Physiological Signal Visualization

The ECG module generates an educational Lead II waveform with recognizable P-Q-R-S-T components.

The audio module uses browser-based oscillators and filters to synthesize heart sounds.

---

## 🎓 11. Educational Applications

GestureForge Med 3D can support:

- Interactive human anatomy learning.
- Visualization of internal organ structures.
- Understanding spatial anatomical relationships.
- Touchless educational demonstrations.
- Introduction to physiological signal visualization.
- Computer vision and human-computer interaction research.

---

## 🔮 12. Future Enhancements

Potential future improvements include:

- More anatomically detailed 3D organ models.
- Improved multi-hand gesture interaction.
- More advanced anatomical dissection controls.
- Additional physiological visualization modules.
- More detailed medical knowledge integration.
- Enhanced accessibility and responsive interfaces.
- WebXR-based immersive anatomical exploration.
- Improved gesture calibration and interaction stability.

---

## ⚠️ 13. Limitations and Disclaimer

GestureForge Med 3D is an educational and visualization project.

Its simulated ECG waveforms and synthesized heart sounds are not obtained from real patient monitoring systems.

The platform is not a medical diagnostic device and must not be used for clinical decision-making, patient treatment or surgical guidance.

Actual gesture accuracy and performance may vary depending on lighting, webcam quality, hardware and environmental conditions.

---

## 👩‍💻 14. Author

**Kirti Sharma**

B.E. Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

GitHub: [@kirti52297772](https://github.com/kirti52297772)

Project Repository: [GestureForge Med 3D](https://github.com/kirti52297772/gestureforge-3d)

---

## ⭐ Acknowledgements

- Three.js for 3D graphics and visualization.
- Google MediaPipe for hand landmark detection.
- NIH 3D Print Exchange for anatomical model resources.
- Wikipedia and other educational resources for anatomical information.

---

**GestureForge Med 3D — Making Anatomy Interactive Through Computer Vision and 3D Visualization.**

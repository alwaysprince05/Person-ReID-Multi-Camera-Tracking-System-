# Person ReID & Multi-Camera Tracking System

**Author:** Prince Maurya (@alwaysprince05)

---

## Overview

This project implements a **Person Re-Identification (ReID) and Multi-Camera Tracking System**. It is designed to track individuals across multiple video feeds, assigning consistent global IDs as they move between different camera views. By leveraging advanced deep learning techniques, the system ensures robust and accurate tracking suitable for surveillance, retail analytics, and smart environments.

### Core Technologies
- **Person Detection:** YOLOv8
- **Feature Extraction:** ResNet18
- **Identity Matching:** Cross-camera global ID assignment

### Key Features
- **Multi-Video Processing:** Detects and tracks individuals in multiple video files simultaneously.
- **Global ID Assignment:** Maintains consistent identification across different camera perspectives.
- **Visual Analytics:** Generates heatmaps and trajectory visualizations to analyze movement patterns.
- **Metrics Tracking:** Performs entry/exit counting and estimates dwell time.
- **Annotated Output:** Generates processed video files with bounding boxes and IDs for each camera.

---

## Getting Started

### Prerequisites
- Python 3.8+
- Required dependencies (PyTorch, OpenCV, Ultralytics, etc.)

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alwaysprince05/Person-ReID-Multi-Camera-Tracking-System.git
   cd Person-ReID-Multi-Camera-Tracking-System
   ```

2. **Prepare Video Files:**
   Place your camera video files (e.g., `cam1.mp4`, `cam2.mp4`) in the project root directory.

3. **Run the Tracking System:**
   ```bash
   python "Reid multicam.py" --cams cam1.mp4 cam2.mp4
   ```

4. **Advanced Usage:**
   You can adjust parameters such as the processing width or the ReID threshold to optimize performance for your specific environment:
   ```bash
   python "Reid multicam.py" --cams cam1.mp4 cam2.mp4 --width 640 --threshold 0.65
   ```

---

## References & Further Reading
- [Person re-identification](https://en.wikipedia.org/wiki/Person_re-identification)
- [Object tracking](https://en.wikipedia.org/wiki/Object_tracking)
- [YOLO (You Only Look Once)](https://en.wikipedia.org/wiki/You_Only_Look_Once)
- [ResNet (Residual Neural Network)](https://en.wikipedia.org/wiki/Residual_neural_network)
- [Multi-camera tracking](https://en.wikipedia.org/wiki/Multiple_camera_tracking)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

For any questions, issues, or contributions, please feel free to open an issue or contact Prince Maurya.

# 🤖 AisleFlow — Congestion-Aware Warehouse Robotics System

**End-to-end perception + navigation system for intelligent warehouse automation using YOLOv8 and behavior-aware planning.**

> MAHE × ARTPARK — Centre of Excellence, Autonomous Mobility

---

## 🎯 Overview

A YOLOv8 nano model trained to detect **7 classes** of warehouse objects for robotic navigation and safety:

| ID | Class | Description |
|----|-------|-------------|
| 0 | **box** | Cardboard boxes / packages |
| 1 | **cart** | Transport carts |
| 2 | **forklift** | Forklifts / material handlers |
| 3 | **pallets** | Wooden / plastic pallets |
| 4 | **person** | Warehouse personnel |
| 5 | **robot** | Autonomous robots |
| 6 | **white_roll** | White rolled materials |

---

## 🧠 System Overview

| Module | Role |
|--------|------|
| **Perception (YOLOv8n)** | Real-time multi-object detection across 7 warehouse classes |
| **AisleFlow** | Congestion-aware aisle routing and traffic-based path selection |
| **LayoutFlex** | Dynamic replanning under changing warehouse layouts |
| **Alias Breaker** | Localization recovery in visually repetitive environments |
| **Safety Layer** | Human-aware motion planning with real-time collision avoidance |

> *"Moves from path-following to decision-aware autonomy in dynamic warehouse environments."*

---

## 🚀 Key Contributions

- **mAP@0.5: 90.4%** real-time object detection at ~4.7ms per frame
- **Congestion-aware navigation** (AisleFlow) — routes around bottlenecks, not just obstacles
- **Dynamic replanning** under changing layouts (LayoutFlex)
- **Localization recovery** in repetitive warehouse aisles (Alias Breaker)
- **End-to-end integration** of perception + navigation + human safety

---

## 📊 Dataset

| Split | Images | Labels |
|-------|--------|--------|
| Train | 16,560 | 16,560 |
| Valid | 1,577 | 1,577 |
| Test | 789 | 789 |
| **Total** | **18,926** | **18,926** |

- Source: [Roboflow](https://universe.roboflow.com/shiva-kssw9/warehouse-nfyz0-iopyi/dataset/2)
- 588 empty labels in train (background images)
- Strong class imbalance (box: 66.1%, pallets: 31.2%)

---

## 🏋️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Model | YOLOv8n (nano) |
| Image Size | 640×640 |
| Epochs | 30 (early stopping, patience=5) |
| Batch Size | 32 (16 per GPU) |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| GPU | 2× Tesla T4 |
| Imbalance Handling | Boosted cls loss (1.5×) |

---

## 📈 Results

### Overall Metrics

| Metric | Validation | Test |
|--------|-----------|------|
| **mAP@0.5** | 90.5% | 90.4% |
| **mAP@0.5:0.95** | 69.7% | 66.6% |
| **Precision** | 91.5% | 92.6% |
| **Recall** | 85.7% | 83.2% |

### Per-Class Performance (Test Set)

| Class | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|-------|-----------|--------|---------|---------------|
| box | 93.9% | 79.0% | 87.7% | 70.7% |
| cart | 96.7% | 100% | 99.5% | 81.6% |
| forklift | 94.5% | 94.4% | 96.6% | 83.8% |
| pallets | 96.3% | 86.8% | 93.8% | 77.1% |
| person | 91.2% | 75.3% | 86.5% | 56.8% |
| robot | 91.4% | 80.6% | 86.7% | 49.1% |
| white_roll | 84.1% | 66.5% | 82.1% | 47.3% |

### Inference Speed
- **~4.7ms per image** on Tesla T4 — suitable for real-time robotics

---

## 🖼️ Sample Results

![Predictions on Test Images](outputs/prediction_grid.png)

![Training Curves](outputs/training_curves.png)

---

## 📂 Project Structure

```
mahemobility_robotics/
├── models/
│   └── best.pt              # Trained YOLOv8n weights
├── outputs/
│   ├── prediction_grid.png  # Sample detections on test images
│   ├── training_curves.png  # Loss & mAP over epochs
│   └── precision_recall_curves.png
├── eval/
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│   ├── val_PR_curve.png
│   ├── test_PR_curve.png
│   └── F1_curve.png
└── README.md
```

---

## 🚀 Quick Start

```python
from ultralytics import YOLO

model = YOLO("models/best.pt")
results = model.predict("path/to/image.jpg", conf=0.25)
results[0].show()
```

### Run on Webcam
```python
model = YOLO("models/best.pt")
results = model.predict(source=0, show=True, conf=0.25)
```

---

## 📜 License

This project was developed as part of **MAHE × ARTPARK** (Centre of Excellence in Autonomous Mobility).
Usage is restricted to academic and demonstration purposes.

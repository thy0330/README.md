# README.md
# Hi, I'm Hui-Yuan Tan (譚惠元) 👋

Electronic Engineering student at **National Taiwan University of Science and Technology (NTUST)**.
I work on **sensor fusion, intelligent perception, computer vision, and embedded AI systems**.

- 🔭 Research: multimodal 3D perception (LiDAR + camera) under adverse weather
- 🛠 Hands-on with embedded hardware: ESP32 / nRF52840, BLE, KiCad PCB design
- 🌍 Exchange student at FH Kufstein Tirol, Austria (2026)
- 📫 Contact: helen.hui.yuan@gmail.com<!-- 填入你想公開的 email 或 LinkedIn -->

---

## 🔬 Projects

### BEVFusion under Fog — Training-free Dynamic Fusion Reweighting
*Undergraduate research · Advisor: Prof. Yung-Yao Chen (NTUST) · Accepted for oral presentation at **TANET 2026***

- Analyzed how BEVFusion's camera branch degrades as fog density increases.
- Proposed a camera-feature "health ratio" as a visibility proxy to dynamically adjust camera/LiDAR fusion weights — **no retraining and no external ground truth needed**.
- The proxy strategy outperformed static fusion at all 6 tested visibility levels (**+0.6% to +2.7% mAP**).

`PyTorch` `BEVFusion` `nuScenes` `3D Object Detection` · [Code](<!-- repo 連結 -->)

### Pill Identification Pipeline for the TFDA Drug Database
*Internship · Industrial Technology Research Institute (ITRI)*

- Designed and built the full pipeline independently: multi-angle lighting capture (front/back, 8 shots per pill) → SAM segmentation and front/back pairing → VLM-based imprint/engraving recognition with cross-image voting → CLIP feature matching against the TFDA drug database.
- Ongoing work: capsule imprint recognition and automatic sync with new TFDA entries without retraining.

`SAM` `Qwen-VL` `CLIP` `OCR`

### AI-based Automated Dispensing System
*Internship · AAEON Technology (RISC Product Division, Software Development)*

- Trained a YOLOv8 model (including data labeling) for real-time pass/fail inspection of robotic-arm dispensing.
- Wrote the HMI program; deployed on AAEON's PICO-MTU4SEMI fanless x86 board.

`YOLOv8` `Edge AI` `HMI`

### Battery-powered Wireless Optical Liquid Detector for Tubes
*Patent application in progress*

- LED + photoresistor detection of water inside dialysis tubing, on a Seeed XIAO nRF52840 with BLE and lithium battery.
- Custom KiCad carrier PCB, low-power design, Python monitoring interface; deployed in a real environment.
- Earlier prototype: capacitive sensing with XIAO ESP32C3 and copper-tape electrodes.

`nRF52840` `BLE` `KiCad` `Low-power` `Python`

### Synthetic Wafer Defect Generation
*Project with industry mentor*

- Generating synthetic particle / PR-peeling defect images on normal wafer photos (OpenCV-based simulation), to build training data without photographing real defective wafers.
- Next: generative model trained on real defect samples, and detector training to separate defect classes.

`OpenCV` `Data Synthesis` `Defect Detection`

---

## 🧰 Skills

**Languages:** Python · C/C++
**ML / CV:** PyTorch · YOLOv8 · OpenCV · SAM · CLIP
**Embedded:** Arduino · ESP32 · nRF52 · BLE · KiCad
**Certifications:** 數位電子乙級 · 工業電子丙級

## 🌐 Languages

English (TOEFL iBT 100) · German (A2, learning) · Korean (TOPIK A2) · Mandarin (native)

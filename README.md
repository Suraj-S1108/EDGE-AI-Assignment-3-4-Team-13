# EDGE AI — Assignments 3 & 4
## The Doorbell That Reads Your Hand

**Team 13 — EZ EDGEX**

An Edge AI project that recognises hand gestures using a lightweight neural network deployed on an ESP32-S3 microcontroller. The project explores model quantisation, Quantisation-Aware Training (QAT), memory placement, and optimised ESP-NN inference kernels to achieve efficient on-device gesture recognition.

---

## 1. Project Overview

The objective of this project is to develop and deploy a gesture-recognition system that can identify different hand movements directly on an embedded device.

A Multi-Layer Perceptron (MLP) is trained using motion sensor data. The trained model is then optimised using Post-Training Quantisation (PTQ) and Quantisation-Aware Training (QAT), exported, and deployed on an ESP32-S3.

The project evaluates the trade-offs between:

- Model accuracy
- Model size
- Inference latency
- Memory placement
- Optimised embedded inference kernels

All inference experiments are performed on the ESP32-S3 to compare actual embedded performance.

## 2. Team Information

| Detail | Information |
|---|---|
| Team Number | 13 |
| Team Name | EZ EDGEX |
| Project | The Doorbell That Reads Your Hand |

### Team Members

| Member | Contributions |
|---|---|
| Suraj S | Sensor data collection, PyTorch float model design, PTQ and QAT implementation, ESP32-S3 C-kernel benchmarking, memory hierarchy latency measurements, and report compilation. |
| Sujal Chavan | Quantisation scale and zero-point mathematical analysis, int32 bias derivation, and custom PyTorch autograd STE function design. |
| Nandish K L | ESP32-S3 firmware development, C-kernel integer forward-pass implementation, and UART protocol frame-loss debugging. |
| Monika K N | ESP-NN SIMD vector optimisation, 2-bit weight packing and bitwise kernel implementation, and memory hierarchy benchmarking. |

## 3. Gesture Recognition Dataset

The project uses six gesture classes:

1. Idle
2. Wave
3. Circle
4. Shake
5. Knock
6. Tilt

### Dataset Configuration

| Parameter | Value |
|---|---:|
| Sampling Frequency | 50 Hz |
| Window Size | 100 samples |
| Sensor Channels | 6 |
| Training Samples | 600 |
| Testing Samples | 120 |
| Data Type | int16 |

Each input window contains 100 samples across six sensor channels, resulting in 600 input features.

## 4. Neural Network Architecture

A Multi-Layer Perceptron (MLP) is used for gesture classification.

**Architecture:**

`600 → 64 → 32 → 6`

- Input layer: 600 features
- Hidden layer 1: 64 neurons with ReLU activation
- Hidden layer 2: 32 neurons with ReLU activation
- Output layer: 6 gesture classes
- Dropout: 0.3

The floating-point model contains **40,742 parameters**, occupying **162,968 bytes** using float32 parameters.

The model is trained using PyTorch and evaluated on the held-out test dataset.

## 5. Model Quantisation

Two approaches are explored to reduce model size and improve embedded inference efficiency.

### Post-Training Quantisation (PTQ)

The trained floating-point model is quantised after training. Different weight precisions are evaluated:

- 8-bit
- 6-bit
- 4-bit
- 3-bit
- 2-bit

### Quantisation-Aware Training (QAT)

Fake quantisation and the Straight-Through Estimator (STE) are used during training to help the model adapt to reduced numerical precision.

QAT experiments are performed at multiple bit widths, including 2-bit quantisation.

## 6. Model Accuracy Comparison

The following table shows the laptop-side test accuracy for the floating-point, PTQ, and QAT models.

| Model | Weight Precision | Test Accuracy |
|---|---:|---:|
| Float | 32-bit | 89.2% |
| PTQ | 8-bit | 89.2% |
| PTQ | 6-bit | 89.2% |
| PTQ | 4-bit | 88.3% |
| PTQ | 3-bit | 87.5% |
| PTQ | 2-bit | 60.0% |
| QAT | 2-bit | 75.8% |

The results show that PTQ8 maintains the same accuracy as the floating-point model while reducing the model representation size. QAT2 improves upon PTQ2 accuracy.

## 7. ESP32-S3 Deployment

The models are exported and deployed on an **ESP32-S3-DevKitC-1 (N16R8)**.

The board is configured with:

- CPU frequency: 240 MHz
- Flash: 16 MB
- PSRAM: 8 MB
- Serial communication: 921600 baud

Four models are deployed and evaluated:

1. Float32
2. PTQ8
3. PTQ2
4. QAT2

UART-based communication is used to transmit test input windows and receive inference results from the board.

The board-side predictions are compared with laptop-side predictions to validate the embedded implementation.

### Board C-Kernel Accuracy

| Model | Laptop Accuracy | ESP32-S3 C Accuracy |
|---|---:|---:|
| Float | 89.2% | 89.2% |
| PTQ8 | 89.2% | 89.2% |
| PTQ2 | 60.0% | 60.0% |
| QAT2 | 75.8% | 75.8% |

The C implementation produces identical predictions to the corresponding laptop implementation for all 120 test windows in each model.

## 8. Memory Placement Experiments

The project evaluates inference performance with model weights placed in three memory locations:

- Flash
- Internal SRAM
- External PSRAM

### Warm Inference Latency — C Kernel

| Model | Flash (µs) | SRAM (µs) | PSRAM (µs) |
|---|---:|---:|---:|
| Float | 6457.1 | 2241.7 | 3971.3 |
| PTQ8 | 3889.2 | 3268.3 | 3710.4 |
| PTQ2 | 3887.6 | 3266.4 | 3708.5 |
| QAT2 | 3887.6 | 3266.5 | 3708.6 |

The measurements show that SRAM provides the lowest inference latency, followed by PSRAM and Flash.

The results also demonstrate that memory placement has a significant impact on embedded inference performance.

## 9. ESP-NN Kernel Comparison

The optimised ESP-NN kernels are evaluated against the plain C implementation on the ESP32-S3.

Three kernel implementations are compared:

- C
- ANSI
- SIMD

### Warm Inference Latency — SRAM

| Model | C (µs) | ANSI (µs) | SIMD (µs) |
|---|---:|---:|---:|
| PTQ8 | 3268.3 | 2245.4 | 639.2 |
| PTQ2 | 3266.4 | 2245.4 | 639.1 |
| QAT2 | 3266.5 | 2245.4 | 639.2 |

### Kernel Speed-Up

- ANSI achieves approximately **1.46×** speed-up over C.
- SIMD achieves approximately **5.11×** speed-up over C.

The SIMD implementation provides the lowest inference latency because it uses ESP32-S3-specific optimised operations.

The ESP-NN kernels are used for the int8 quantised models. The floating-point model uses the regular C implementation.

### Prediction Agreement with C

| Model | ANSI Agreement | SIMD Agreement |
|---|---:|---:|
| PTQ8 | 120/120 | 120/120 |
| PTQ2 | 116/120 | 116/120 |
| QAT2 | 110/120 | 110/120 |

These values represent prediction agreement with the C implementation, not classification accuracy.

## 10. Final Model Comparison

| Model | Precision | Stored Model Size | Packed Size | Accuracy |
|---|---:|---:|---:|---:|
| Float | 32-bit | 162,968 B | 162,968 B | 89.2% |
| PTQ8 | 8-bit | 41,048 B | 40,742 B | 89.2% |
| PTQ2 | 2-bit | 41,048 B | 10,185 B | 60.0% |
| QAT2 | 2-bit | 41,048 B | 10,185 B | 75.8% |

**Note:** Stored model size refers to the deployed representation measured in the project. Packed size represents the compact weight representation; it is not the same as the current deployed runtime storage size.

## 11. Final Verdict

The **PTQ8 model with SRAM memory placement and the SIMD kernel** provides the best overall balance in our experiments.

It maintains the same 89.2% classification accuracy as the floating-point model while significantly reducing the model representation size and achieving much faster inference.

The SIMD kernel achieves approximately 5.11× speed-up over the plain C kernel for the evaluated int8 models.

Although 2-bit quantisation offers a smaller packed weight representation, it results in a noticeable reduction in classification accuracy. QAT improves the 2-bit result compared with PTQ, but does not reach the accuracy of PTQ8.

Therefore, PTQ8 with SRAM and SIMD is selected as the preferred configuration based on the measured accuracy, memory and latency trade-offs.

## 12. Repository Structure

```text
EDGE-AI-Assignment-3-4-Team-13/
│
├── doorbell_gesture.ipynb
├── team_motion.py
├── export_model.py
├── board_link.py
├── run_on_board.py
├── TEAMS.csv
│
├── model_float.npz
├── model_ptq8.npz
├── model_ptq2.npz
├── model_qat2.npz
│
├── results_float.json
├── results_ptq8.json
├── results_ptq2.json
├── results_qat2.json
│
├── doorbell_gesture/
│   ├── doorbell_gesture.ino
│   ├── mlp.h
│   └── model.h
│
└── README.md
```

Additional report files and generated plots may also be included in the repository.

## 13. Requirements

The project uses:

- Python 3.12
- NumPy
- PyTorch
- Matplotlib
- Jupyter Notebook
- PySerial
- Arduino IDE
- ESP32 Arduino Core
- ESP-NN library

## 14. Running the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/Suraj-S1108/EDGE-AI-Assignment-3-4-Team-13.git
cd EDGE-AI-Assignment-3-4-Team-13
```

### Step 2: Create and activate a Python virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install Python dependencies

```bash
pip install numpy torch matplotlib pyserial jupyter ipykernel
```

### Step 4: Open the notebook

```bash
jupyter notebook doorbell_gesture.ipynb
```

Run the notebook cells in the required order to reproduce the dataset preparation, model training, quantisation, evaluation and analysis.

### Step 5: Deploy to ESP32-S3

Open the Arduino sketch:

`doorbell_gesture/doorbell_gesture.ino`

Configure the Arduino IDE for the ESP32-S3 board and the required PSRAM settings. Connect the board and upload the firmware.

The Python scripts are used for model export, serial communication and board-side experiments.

---

## 15. Acknowledgement

This project was completed as part of the EDGE AI assignments, combining neural network training, model quantisation, embedded deployment and performance optimisation.

**Team 13 — EZ EDGEX**

*The Doorbell That Reads Your Hand*


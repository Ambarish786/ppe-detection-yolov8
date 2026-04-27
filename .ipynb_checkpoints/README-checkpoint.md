# 🦺 PPE Detection System using YOLOv8

---

## 📌 Overview
This project is a **real-time Personal Protective Equipment (PPE) detection system** built using **YOLOv8** and **OpenCV**.

It detects whether a person is wearing:
- 🪖 Helmet  
- 🦺 Safety Vest  
- 🧤 Gloves  

and provides **live warnings** for missing equipment.

---

## 🚀 Features
✔ Real-time webcam detection  
✔ Per-person PPE analysis  
✔ Detects multiple objects simultaneously  
✔ Visual warnings for safety violations  
✔ Lightweight and fast (CPU compatible)  

---

## 🧠 Tech Stack
- **Python**
- **OpenCV**
- **YOLOv8 (Ultralytics)**

---

## ⚙️ How It Works
1. Capture webcam input  
2. YOLOv8 detects objects (person, helmet, vest, gloves)  
3. Custom logic checks PPE per person  
4. Displays:
   - 🟢 SAFE  
   - 🔴 Missing PPE  

---

## ▶️ Run the Project

```bash
pip install ultralytics opencv-python
python main.py
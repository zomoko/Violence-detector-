# VDetector — Violence & Facial Expression Detector
**AI project using MediaPipe + Scikit-Learn**  
*by Zomoko*

---

## 📋 What this project does

| Notebook | Description |
|---|---|
| `violence_detector.ipynb` | Detects violent vs normal body movements using pose + face landmarks |
| `facial_exp_detector.ipynb` | Detects facial expressions (Happy, Sad, Angry, Neutral, Surprised) |

---

## ⚙️ Setup

### ✅ Python Version
> **Recommended: Python 3.10 or 3.11**  
> mediapipe may not work on Python 3.12+

**Using Anaconda (recommended):**
```bash
conda create -n vdetector python=3.10
conda activate vdetector
pip install -r requirements.txt
jupyter notebook
```

**Or install directly:**
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Violence Detector (`violence_detector.ipynb`)
Run cells in order:
1. **STEP 1** — Installs all libraries automatically
2. **STEP 2** — Creates `body_coords.csv`
3. **STEP 3** — Collect training data:
   - Set `class_name = 'Violent'` → act out violent movements → press **Q**
   - Set `class_name = 'Normal'` → stand normally → press **Q**
4. **STEP 4** — Trains 4 ML models, saves best one
5. **STEP 5** — Run the live violence detector

### Facial Expression Detector (`facial_exp_detector.ipynb`)
Run cells in order:
1. **STEP 1** — Installs all libraries
2. **STEP 2** — Creates `face_coords.csv`
3. **STEP 3** — Collect training data for each emotion:
   - `'Happy'`, `'Sad'`, `'Angry'`, `'Neutral'`, `'Surprised'`
   - Run the cell once per emotion, press **Q** to stop
4. **STEP 4** — Trains the model
5. **STEP 5** — Run the live expression detector

---

## 🧠 Technical Details

- **Landmarks extracted:** 468 face + 33 pose = 501 total keypoints
- **ML algorithms tested:** Logistic Regression, Ridge Classifier, Random Forest, Gradient Boosting
- **Best model saved automatically** based on accuracy

---

## 📦 Dependencies
```
mediapipe==0.10.13
opencv-python>=4.8.0
scikit-learn>=1.3.0
pandas>=2.0.0
numpy>=1.24.0
```

# HRV-Based Stress Detection Using Machine Learning

## Project Overview
This project focuses on detecting psychological stress using Heart Rate Variability (HRV) and wearable physiological signals. It uses machine learning techniques to distinguish stress from rest and differentiate aerobic exercise from anaerobic sprint activity.

The implementation uses data collected from the Empatica E4 wearable device.

## Objectives
- To analyze physiological signals for stress detection.
- To extract meaningful HRV features.
- To preprocess and analyze wearable sensor data.
- To implement and compare different machine learning classifiers.
- To evaluate model performance for stress and exercise classification.

## Technologies Used
- Python
- Jupyter Notebook
- Machine Learning
- Scikit-learn
- XGBoost
- NeuroKit2
- Signal Processing

## Dataset
The project uses the public Wearable Dataset containing physiological recordings from Empatica E4 sensors.

Signals used:
- BVP – Blood Volume Pulse
- EDA – Electrodermal Activity
- HR – Heart Rate
- ACC – Accelerometer

## Methodology
1. Dataset collection
2. Signal preprocessing and filtering
3. Resampling signals to a common 64 Hz sampling rate
4. Segmentation using protocol tags
5. Extraction of 49 features per block
6. Feature selection
7. Machine learning classification
8. Model evaluation

## Machine Learning Algorithms
Six classifiers were evaluated:
1. K-Nearest Neighbors (KNN)
2. Logistic Regression
3. Support Vector Classifier (SVC)
4. Random Forest
5. Gaussian Naive Bayes
6. XGBoost

## Results

| Classification Task | Best Accuracy |
|---|---:|
| Stress vs Rest | 86.2% |
| Aerobic vs Sprint | 88.7% |
| Four-Class Classification | 83.3% |

*These are the best 10-fold cross-validation accuracies reported using the selected feature sets. Participant-wise evaluation gives lower accuracies.*

## Project Files
- `Stress_Detection_Paper_Implementation (6).ipynb` – Python implementation.
- `REPORT (2).pdf` – Detailed project report.

## Applications
- Wearable health monitoring
- Physiological signal analysis
- Stress monitoring research
- Machine learning in healthcare

## Future Scope
- Real-time stress detection
- Integration with wearable devices
- Improved model generalization
- Testing with larger participant datasets

## Authors
Electronics and Telecommunication Engineering Department  
VPKBIET, Baramati, Pune, India

## References
Hongn et al., "Wearable physiological signals under acute stress and exercise conditions," Scientific Data, 2025.

---

**This project is developed for academic and educational purposes.**

---

## Project Images

### 1. Resampled Signal
![Resampled Signal](Images/Resampled%20Signal.png)

### 2. Signal Quality Check
![Signal Quality Check](Images/Signal_quality_check.png)

### 3. Confusion Matrix
![Confusion Matrix](Images/Confusion%20Matrix.png)


## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shitaladamileentc2024-hub/HRV-Based-Stress-Detection-Using-ML.git
```

### 2. Open the Project Folder

```bash
cd HRV-Based-Stress-Detection-Using-ML
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

Open the Jupyter Notebook or Google Colab and run the project cells.

**Note:** Download the dataset separately from the source mentioned in DATASET.md.


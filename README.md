# Tennessee-Eastman-Autoencoder
# Tennessee Eastman Process – Fault Detection using Autoencoder

This project uses a deep learning Autoencoder to detect faults in the Tennessee Eastman Process (TEP), a benchmark chemical process simulation.

## ✅ Features
✔ Detects abnormal process behavior using reconstruction error  
✔ Trained only on normal operation data (unsupervised)  
✔ Achieved **97.6% accuracy** on fault vs non-fault classification  
✔ Threshold optimized using percentile statistics  
✔ Includes cross-validation and baseline comparisons  

## 📂 Project Structure
- `train_autoencoder.ipynb` → model training  
- `evaluate.py` → threshold, ROC, confusion matrix  
- `standard_scaler.pkl` → preprocessing  
- `autoencoder_model.h5` → saved model  
- `sample_data/` → small CSV samples  

## 🧪 Technologies Used
- Python 3.x  
- TensorFlow / Keras  
- pandas, numpy  
- scikit-learn  
- matplotlib & seaborn

## 🔧 How to Run
```bash
pip install -r requirements.txt
python evaluate.py

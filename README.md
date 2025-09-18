# ✈️ Aviation Accident Severity Prediction

This project builds a **deep learning model** to predict whether an aviation accident is **Fatal** or **Non-Fatal**, based on real-world accident data.  
The pipeline includes **data preprocessing, feature engineering, model training, and evaluation** with clear analysis visualizations.  

---

## 📊 Project Workflow

1. **Data Preprocessing**
   - Handle missing values
   - Encode categorical features (`Aircraft.Category`, `Weather.Condition`, `Broad.phase.of.flight`, etc.)
   - Feature engineering (`Fatality Rate`, `Total Occupants`, `Year`)

2. **Model Building**
   - Deep Neural Network with:
     - 3 hidden layers (`64 → 32 → 16 neurons`)
     - ReLU activations, Dropout regularization
   - Optimizer: `Adam`
   - Loss: `Binary Crossentropy`
   - Metric: `Accuracy`

3. **Model Training**
   - Early stopping applied to prevent overfitting
   - Validation split: 20%
   - Batch size: 32, Epochs: 100

4. **Evaluation**
   - Accuracy on Train/Test sets
   - Classification Report & Confusion Matrix
   - Learning curves (loss & accuracy)

---

## 📈 Results

- **Training Accuracy:** ~99.92%  
- **Test Accuracy:** ~99.92%  
- Detailed classification report and confusion matrix available.  

Performance visualization (`Analysis.png`):

![Model Analysis](Analysis.png)

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/robby-516/Aviation_Accident_Prediction.git
   cd aviation-accident-severity-prediction

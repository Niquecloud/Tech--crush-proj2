README.md for Raisin Variety Classification Assignment
# Raisin Variety Classification using Logistic Regression

## Assignment Overview
This project trains an AI model to predict the variety of raisins (Kecimen or Besni) using the **Raisin Variety Classification Dataset**.  

**Assignment Requirements:**
1. Use Logistic Regression.  
2. Split dataset: 80% training, 20% testing.  
3. Use 5-Fold Cross-Validation to check model consistency.  
4. Achieve at least **81% accuracy** on the test set.  
5. Submit the notebook to GitHub.  

---

## Dataset
- Source: [Kaggle Raisin Dataset](https://www.kaggle.com/datasets/muratkokludataset/raisin-dataset)  
- Files included in dataset:
  - `Raisin_Dataset.xlsx` → Excel version used in this notebook  
  - `Raisin_Dataset.arff` → ARFF format (not used)  
  - `Raisin_Dataset_Citation_Request.txt` → citation info (not used)  

---

## Workflow

### Step 1: Upload Dataset
The dataset (`Raisin_Dataset.xlsx`) is uploaded from the local system to Google Colab.  

### Step 2: Load Dataset
- Load Excel file using **pandas** into a DataFrame.  
- Preview the data to check columns and values.  

### Step 3: Split Features and Target
- Features (`X`): all numeric columns (e.g., Area, Perimeter, Shape descriptors).  
- Target (`y`): `Class` column (raisin variety).  

### Step 4: Train-Test Split
- Split data into **80% training** and **20% testing** sets using `train_test_split`.  

### Step 5: Train Logistic Regression Model
- Logistic Regression classifier initialized with `max_iter=1000`.  
- Model trained using the training set.  

### Step 6: 5-Fold Cross-Validation
- Evaluates model consistency across 5 folds.  
- Mean cross-validation accuracy is displayed.  

### Step 7: Test Accuracy Evaluation
- Predictions made on the test set.  
- Final test accuracy calculated with `accuracy_score`.  

### Step 8: Optional – Save Model
- Trained model saved using `joblib` as `raisin_logreg_model.pkl`.  
- Can be saved directly to Google Drive for future use.

---

## Results
- **Cross-validation scores:** `[displayed in notebook]`  
- **Mean cross-validation accuracy:** `[displayed in notebook]`  
- **Final Test Accuracy:** `[displayed in notebook]` (≥ 81%)  

- Sample predictions:
| Actual | Predicted |
|--------|-----------|
| Kecimen | Kecimen |
| Besni   | Besni   |
| ...     | ...     |

---

## How to Run
1. Open `Raisin_Classification.ipynb` in Google Colab.  
2. Upload `Raisin_Dataset.xlsx` when prompted.  
3. Run cells sequentially from top to bottom.  
4. Observe final test accuracy ≥ 81%.  
5. Optional: model saved as `.pkl` for future predictions.  

---

## Libraries Used
- `pandas` → data handling  
- `scikit-learn` (`LogisticRegression`, `train_test_split`, `cross_val_score`, `accuracy_score`) → model training and evaluation  
- `joblib` → save/load trained model  

---

## GitHub Submission
This notebook and the trained model can be pushed to your GitHub repository as part of assignment submission.  

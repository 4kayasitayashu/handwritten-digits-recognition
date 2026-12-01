# Handwritten Digits Recognition

An end-to-end Handwritten Digits Recognition project built on the **MNIST** dataset (`60,000` training images and `10,000` held-out test images of `28x28` grayscale digits `0–9`). All analysis, feature engineering, model benchmarking, reports, and model serialization are organized in a single Jupyter Notebook (`notebooks/handwritten_digits_recognition.ipynb`), paired with a saved model artifact (`model.pkl`) and an interactive Streamlit web application (`app.py`).

## Project Structure

```text
handwritten-digits-recognition/
├── data/                                      # Local dataset directory (ignored in Git)
├── notebooks/
│   └── handwritten_digits_recognition.ipynb   # Single notebook covering all tasks & reports
├── app.py                                     # Interactive Streamlit web application
├── model.pkl                                  # Saved production 2D CNN bundle & metadata
├── requirements.txt                           # Python package dependencies
├── .gitignore                                 # Git ignore rules
└── README.md                                  # Project documentation & setup instructions
```

## Summary of Results (Held-Out Test Set: 10,000 Images)

| Model | Val Accuracy | Held-Out Test Acc | Test Macro F1 | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **2D CNN (Keras)** | `0.9880` | **`0.9899`** (`0.9908` in Step 7) | **`0.9898`** | Selected production model (preserves 2D spatial strokes + softmax probabilities) |
| **SVM (PCA-80 + RBF)** | `0.9774` | `0.9754` | `0.9752` | Strongest classical kernel model with dimensionality reduction |
| **Random Forest** | `0.9664` | `0.9689` | `0.9687` | Non-linear tree ensemble; useful for feature importance inspection |
| **KNN (k=3)** | `0.9470` | `0.9434` | `0.9429` | Fast fit, slower prediction over large test batches |
| **Logistic Regression** | `0.9213` | `0.9269` | `0.9260` | Fast linear baseline |

---

## How to Clone and Run on Any Local Machine

### 1. Clone the Repository
```bash
git clone [https://github.com/4kayasitayashu/handwritten-digits-recognition.git](https://github.com/4kayasitayashu/handwritten-digits-recognition.git)
cd handwritten-digits-recognition
```

### 2. Create and Activate a Virtual Environment

**Windows (Command Prompt):**
```cmd
python -m venv .venv
.venv\Scripts\activate
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook (All Tasks & Reports)
```bash
python -m ipykernel install --user --name=digits-venv --display-name "Python (Digits Recognition)"
jupyter notebook notebooks/handwritten_digits_recognition.ipynb
```
*(Or open `notebooks/handwritten_digits_recognition.ipynb` in VS Code and select the **Python (Digits Recognition)** kernel.)*

### 5. Run the Streamlit Web App
If `model.pkl` is already present in the repository root, launch the app directly:
```bash
streamlit run app.py
```
*(If `model.pkl` is not present locally yet, run the self-contained **Step 7** cell inside `notebooks/handwritten_digits_recognition.ipynb` first to generate `model.pkl`, then run `streamlit run app.py`.)*
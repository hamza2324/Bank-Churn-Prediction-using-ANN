# Bank Churn Prediction (ANN)

An academic ML project that trains an **artificial neural network** on the Kaggle-style `Churn_Modelling.csv` dataset to predict whether a bank customer will churn. Experiments live in Jupyter notebooks; inference is exposed with a small **Streamlit** app and saved artefacts (`model.h5`, encoders, scaler).

## Technology stack

- TensorFlow / Keras
- scikit-learn, pandas, numpy
- Streamlit

## Installation

```bash
git clone https://github.com/hamza2324/Bank-Churn-Prediction-using-ANN.git
cd Bank-Churn-Prediction-using-ANN
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

- Notebooks: `experiments.ipynb`, `hyperparametertuningann.ipynb`, `prediction.ipynb`, `salaryregression.ipynb`
- App: `streamlit run app.py`

## Limitations

- Results are educational, not a production credit model.
- TensorFlow 2.20 in `requirements.txt` may need a matching Python/OS.

## License

See `LICENSE`.

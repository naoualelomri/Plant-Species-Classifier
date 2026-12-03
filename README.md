# Plant Species Classifier

A deep learning application for flower image classification
using TensorFlow, MobileNetV2 and Streamlit.

## Features

- Classification of five flower species
- Data augmentation and preprocessing
- Baseline CNN trained from scratch
- Transfer learning and selective fine-tuning
- Model evaluation and error analysis
- Interactive top-3 predictions

## Architecture

Dataset → Preprocessing → CNN Training → Evaluation
→ Best Model Selection → Streamlit Application

## Final Results

| Model | Test Accuracy | Training Time |
|---|---:|---:|
| Baseline CNN | 26.48% | 323.6 s |
| MobileNetV2 | 91.43% | 195.0 s |

MobileNetV2 was selected for deployment.

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Technologies

Python, TensorFlow, Keras, NumPy, Scikit-learn,
MobileNetV2, Streamlit.

## Limitations

The model supports five flower classes and may produce
incorrect predictions for out-of-distribution images.

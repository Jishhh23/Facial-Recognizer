# Expression Recognizer

A simple facial expression recognition demo using TensorFlow/Keras.

## Getting Started

### 1) Install dependencies

```bash
pip install -r requirements.txt
```

### 2) Prepare your dataset

This notebook expects a dataset structured like:

```
train/<class>/...
val/<class>/...
```

The current `model.ipynb` was written for Google Colab and expects the dataset to be mounted under `/content/dataset`.

### 3) Run training

Open `model.ipynb` in Jupyter/Colab and run the cells.

### 4) Output

The trained model is saved as `emotion_model.h5` (in the notebook it is written to Google Drive).

---

## Notes

- The model uses a small CNN and trains for 70 epochs with a simple learning rate schedule.
- Update `model.ipynb` paths if you run locally.

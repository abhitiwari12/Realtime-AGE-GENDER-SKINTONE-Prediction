# Real-Time Age, Gender & Skin Tone Prediction

An experimental computer-vision project that uses OpenCV, TensorFlow/Keras and Streamlit to detect faces in a camera image and run separate age, gender and skin-tone classification models.

> **Note:** Predictions are estimates from trained models and may be inaccurate. Gender and skin-tone labels are model outputs, not definitive statements about a person. Use this project only with informed consent and avoid consequential decisions based on its predictions.

> **Repository status:** This personal repository currently contains project documentation and setup metadata only. The upstream Python implementation has not been copied here because the upstream repository has no license file establishing redistribution terms. Add the source only after receiving permission from the original author, or use GitHub's Fork feature to preserve upstream attribution and history. Dataset files and trained model artifacts are also not included.

## Features

- Face detection with OpenCV's Haar cascade.
- Separate Keras models for age, gender and skin-tone prediction.
- Streamlit camera interface.
- Confidence values for gender and skin-tone outputs.
- Session-based prediction caching for detected faces.

## Repository contents

| File | Purpose |
|---|---|
| `app.py` | Streamlit camera application |
| `predict.py` | Prediction for a still image |
| `realtime_predict.py` | OpenCV webcam application |
| `train.py` | Age model training |
| `train_gender.py` | Gender model training |
| `train_skin.py` | Skin-tone model training |
| `train_multi.py` | Multi-output model training experiment |
| `generate_labels.py` | Creates dataset labels using DeepFace |
| `model.py` | Age model architecture |

## Setup

Recommended: Python 3.10 or 3.11.

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Model and dataset files

The application expects these files in the project root:

- `age_model.h5`
- `gender_model.h5`
- `skin_model.h5`
- `skin_classes.npy`

For `predict.py`, it also expects `gender_classes.npy`.

These generated model and label files are not committed in this repository. Train the models using the relevant scripts and your permitted dataset, or provide compatible model artifacts locally before launching the app.

Training data is expected under `part1/dataset/`; the label-generation and training scripts use `labels.csv`. Check dataset licensing and consent requirements before use. The original training scripts assume the dataset directory and CSV are present.

## Run the Streamlit app

```bash
streamlit run app.py
```

## Other entry points

Still-image prediction:
```bash
python predict.py
```

Webcam prediction:
```bash
python realtime_predict.py
```

Training:
```bash
python train.py
python train_gender.py
python train_skin.py
```

The training scripts are independent. Review their expected dataset columns and output filenames before running.

## Limitations

- Results depend on the training data, preprocessing, lighting, camera quality and face detection.
- The repository does not include pretrained model weights, so the application will not start until compatible model files are supplied.
- The face tracking logic is a simple center-distance match and is not a robust identity tracker.
- Skin-tone and gender classification raise significant fairness, privacy and reliability concerns. Do not use the outputs for surveillance, profiling, eligibility, employment, or other high-impact decisions.

## Credits

Original project: [Tirthp1507/Realtime-AGE-GENDER-SKINTONE-Prediction](https://github.com/Tirthp1507/Realtime-AGE-GENDER-SKINTONE-Prediction).

Repository preparation and personal GitHub copy maintained by **Abhi Tiwari**: [abhitiwari12](https://github.com/abhitiwari12).

This attribution does not claim that Abhi Tiwari authored the original implementation. Refer to the original repository for upstream history and any applicable license terms.

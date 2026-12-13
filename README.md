# Handwritten Digit Recognizer

**Draw a digit from 0 to 9 in the browser, and a machine-learning model recognizes it, shows how confident it is, and
learns from your corrections.**

![Screenshot of the app recognizing a handwritten 4 with 97% confidence](docs/screenshot.png)

## Features

- **Drawing pad** that works with a mouse or a finger (touch screens).
- **Prediction with confidence** plus the top alternative digits, so you can see what the model was unsure about.
- **"What the model sees" preview:** the cropped, centered, downscaled image the classifier actually reads.
- **Learns from mistakes:** if a guess is wrong, enter the correct digit. The example is saved and the model retrains
  with it, and the app shows how it scored your digit and what the drawing's shape was.
- **Desktop version** (Tkinter) in addition to the web app.

## How it works

1. The stroke is cropped, centered by its centre of mass and scaled to 8 × 8 pixels, the format of scikit-learn's
   built-in handwritten-digits dataset (1,797 images).
2. Because mouse drawings look different from scanned handwriting, the training set is **augmented**: small
   rotations, shifts and resizes of the original digits, browser-style preprocessed copies and extra examples for
   digit styles that were often confused.
3. A **Support Vector Machine** (RBF kernel) with probability calibration (`CalibratedClassifierCV`) produces the
   confidence scores.
4. User corrections are stored in `user_corrections.json` and added to the training data with extra weight.

## Run it

```bash
python -m pip install -r requirements.txt
python web_app.py
```

Then open <http://localhost:5000>. In GitHub Codespaces, open port **5000** from the **Ports** tab.

Desktop version (needs Tkinter, included with most Python installs on Windows and macOS):

```bash
python digit_recognizer.py
```

## Tests

19 unit tests cover preprocessing, augmentation, prediction and the web API:

```bash
python -m unittest -v test_digit_recognizer test_web_app
```

## Project structure

| File | What it is |
|---|---|
| `web_app.py` | Flask server: `/recognize` and `/feedback` endpoints |
| `index.html` | The browser drawing pad (vanilla JavaScript, canvas) |
| `digit_recognizer.py` | Preprocessing, data augmentation, the SVM model and the desktop app |
| `test_*.py` | Unit tests |
| `user_corrections.json` | Digits taught by users through the app |

**Tech:** Python, scikit-learn, NumPy, SciPy, Flask, HTML/CSS/JavaScript

---

*Built during a data science workshop. Author: Márton Csepregi, International Business Economics, ELTE GTK, Budapest.*

# RxDecay AI

### Smart Medicine Expiry & Degradation Analyzer

> **Subtitle:** AI-powered expiry detection and environmental degradation risk analysis

---

## 1. Project Overview

**RxDecay AI** is a student-level Data Science and Artificial Intelligence project designed to address pharmaceutical safety through two practical AI features:

1. **Medicine Expiry Date Detector**: Extracts printed expiry dates from packaging images using OpenCV image enhancement and Optical Character Recognition (OCR).
2. **Post-Opening Degradation Risk Predictor**: Estimates post-opening degradation risk (Low, Moderate, High) based on user-entered storage conditions (temperature, humidity, light exposure, opening frequency, and duration).

---

## 2. Features

- **Multi-page Streamlit Web Interface**: Sidebar navigation across Home, Expiry Date Detector, Degradation Risk Predictor, and About Project.
- **OpenCV Image Enhancement**: Grayscale conversion, resizing, noise reduction (FastNlMeans), CLAHE contrast enhancement, sharpening filter, and adaptive thresholding.
- **OCR Expiry Extraction & Validation**: Extracts text via EasyOCR / PyTesseract, parses date patterns with regular expressions, and compares against current calendar dates to highlight `NOT EXPIRED`, `EXPIRED`, or `DATE COULD NOT BE RELIABLY DETECTED`.
- **Machine Learning Predictor**: Trained `RandomForestClassifier` on `pharmaceutical_stability_data.csv`.
- **Feature Importance Visualization**: Interactive bar charts highlighting key environmental factors affecting degradation.
- **Demo Mode & Sample Images**: Pre-loaded medicine label images for quick demonstration during viva presentations.

---

## 3. Technologies Used

- **Language**: Python 3.11
- **Interface**: Streamlit
- **Computer Vision**: OpenCV (`opencv-python`)
- **OCR Engine**: EasyOCR & PyTesseract
- **Data Manipulation**: Pandas, NumPy
- **Machine Learning**: Scikit-Learn (`RandomForestClassifier`)
- **Visualization**: Plotly Express

---

## 4. How to Install Dependencies

1. Clone or open the project folder in terminal:
   ```bash
   cd rxdecay_ai
   ```
2. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Linux/macOS:
   source venv/bin/activate
   ```
3. Install required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

---

## 5. How to Run Application

Run the application with Streamlit:

```bash
streamlit run app.py
```

The web app will open automatically in your browser at `http://localhost:8501`.

---

## 6. How the Expiry Detector Works

1. **Image Upload / Sample Selection**: The user uploads an image or selects a pre-loaded sample.
2. **OpenCV Preprocessing Pipeline**:
   - `Original Image` -> `Grayscale` -> `Resize` -> `Denoise` -> `Contrast Enhancement (CLAHE)` -> `Sharpen` -> `Adaptive Threshold`
3. **Text Recognition (OCR)**: Passes preprocessed frames to OCR to convert pixels into text streams.
4. **Regex Pattern Parsing**: Matches formats like `EXP 08/2027`, `EXP: 12-2025`, `08/2028`, `USE BEFORE 05/2027`.
5. **Status Verification**: Compares the parsed target date against current date to flag expiration status.

---

## 7. How the Degradation Model Works

1. **Dataset**: Trained on `pharmaceutical_stability_data.csv` containing environmental stability parameters.
2. **Preprocessing**: OneHotEncoder for categorical features (`medicine_type`, `light_exposure`, `storage_condition`).
3. **Classifier**: `RandomForestClassifier` trained on an 80/20 train/test split.
4. **Prediction**: Takes user inputs for temperature, humidity, light exposure, days opened, opening frequency, and storage condition to predict `LOW RISK`, `MODERATE RISK`, or `HIGH RISK`.
5. **Feature Importance**: Calculates relative impact of each environmental variable to help users understand key degradation drivers.

---

## 8. Limitations

- **Image Quality**: Extremely blurry, dark, heavily crumpled, or cut-off text labels may fail pattern extraction.
- **Date Format Variations**: Non-standard or non-English expiry labels might require custom regex rules.
- **Sample Dataset**: The degradation predictor utilizes a demo dataset for academic presentation and pattern demonstration.

---

## 9. Academic Disclaimer

> **Disclaimer**: RxDecay AI is an academic prototype developed for educational and demonstration purposes. The expiry detector reads the printed expiry date on packaging and does not establish a new pharmaceutical expiry date. Degradation predictions are model-based estimates and should not replace manufacturer instructions, pharmacist advice, or validated pharmaceutical stability testing.

# 🩺 AroShield OCR Module
A lightweight OCR + drug-matching service built using **FastAPI**, **EasyOCR**, and **RapidFuzz**. This module extracts text from medicine labels and matches it against a cleaned drug database.

---

## 📁 Folder Structure
```
AROSHIELD_OCR/
│── scraped_images/        # Auto-downloaded images (from scraping scripts)
│── __pycache__/           # Python cache files
│── index.html             # Frontend UI for uploading OCR images
│── text_extract.py        # Main FastAPI backend (OCR + fuzzy drug matching)
│── download.py            # Script for downloading drug images (optional)
│── extract.py             # Older/experimental OCR extraction script
│── reduce_drugs.py        # Script for cleaning raw medicine dataset
│── new_data.csv           # Final cleaned drug database used by OCR API
│── shortlist.csv          # Temporary/filtered dataset (not used by API)
│── README.md              # This file
```

---

## 🚀 Features
- Upload an image of a medicine label
- Extract text using **EasyOCR**
- Clean & normalize extracted text
- Fuzzy-match against drug database using **RapidFuzz**
- Returns:
  - Product name
  - Salt composition
  - Description
  - Side effects

---

## 🔧 Installation
Install dependencies:
```bash
pip install fastapi uvicorn easyocr opencv-python numpy pandas rapidfuzz
```
For deployment environments without GUI:
```bash
pip install opencv-python-headless
```

---

## ▶️ Running the OCR Server
Inside the `AROSHIELD_OCR` folder:
```bash
python text_extract.py
```
Or start using Uvicorn:
```bash
uvicorn text_extract:app --reload
```

Backend runs at:
```
http://127.0.0.1:8000
```
API docs:
```
http://127.0.0.1:8000/docs
```

---

## 📤 API Endpoint
### **POST /ocr/**
Upload a medicine label image.

#### Request (multipart/form-data)
```
file: <image>
```

#### Example cURL
```bash
curl -X POST http://127.0.0.1:8000/ocr/ \
  -F "file=@label.jpg"
```

#### Sample Response
```json
{
  "matched_drug": {
    "product_name": "Paracetamol",
    "salt_composition": "Acetaminophen",
    "description": "Used for pain relief...",
    "side_effects": "Nausea, dizziness..."
  }
}
```

If no match is found:
```json
{
  "matched_drug": "No match found"
}
```

---

## 📌 Notes
- Backend **uses `new_data.csv`** — ensure it includes:
  - `product_name`
  - `salt_composition`
  - `medicine_desc`
  - `side_effects`
- `download.py`, `extract.py`, and `reduce_drugs.py` are optional utilities.
- Best OCR accuracy comes from clear, well-lit images.

---

## 📎 License
Part of the **AroShield Project**. Free for academic and research use.

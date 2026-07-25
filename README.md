# Document Information Extraction using LayoutLMv3

## Overview
This project automatically extracts important information from identity documents using OCR and LayoutLMv3. It identifies fields such as Name, ID Number, Date of Birth, and Address from document images.

## Features
- Document Image Preprocessing
- OCR Text Extraction
- Information Extraction
- Field Detection
- Model Evaluation

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- LayoutLMv3
- OpenCV
- EasyOCR
- Pandas
- NumPy

## Project Structure
```
doc_extraction/
├── sample_images/
├── output/
├── preprocess.py
├── ocr.py
├── extractor.py
├── main.py
├── requirements.txt
└── README.md
```

## How to Run

Install dependencies:

```
pip install -r requirements.txt
```

Run the project:

```
python main.py
```

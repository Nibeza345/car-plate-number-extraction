# ANPR System (Automatic Number Plate Recognition)

## Pipeline
Detection → Alignment → OCR → Validation → Temporal → Save

## Description
This project extracts car number plates using a CPU-based OpenCV pipeline.

## Features
- Plate detection using contours
- Perspective alignment
- OCR using Tesseract
- Regex validation
- Temporal confirmation
- CSV logging

## Installation
pip install -r requirements.txt

Install Tesseract separately.

## Run
python src/temporal.py

## Screenshots

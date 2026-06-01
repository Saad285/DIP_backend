# DocRes AI Hub - Backend

This repository contains the Google Colab Notebooks that power the backend for the **Digital Image Processing (DIP) Project**. 
It utilizes a powerful GPU-accelerated pipeline to clean document images, extract text using OCR, and translate it to Urdu.

## Files
- `DocRes_Project.ipynb`: The main notebook containing the full DocRes pipeline, EasyOCR, deep-translator, and the FastAPI server that exposes the pipeline to the Next.js frontend via Ngrok.
- `Colab_SSH_Setup.ipynb`: Helper notebook for setting up SSH access to Google Colab.

## Features
- **DocRes Framework Integration**: Mathematically cleans messy, shadowed, or warped document images.
- **EasyOCR Integration**: Extracts text from the cleaned documents.
- **Deep Translator**: Translates the extracted English text into Urdu.
- **FastAPI + Ngrok**: Exposes the Colab GPU processing power as a REST API endpoint so the Next.js frontend can send images and receive the cleaned outputs dynamically.

## How to use
1. Open `DocRes_Project.ipynb` in Google Colab.
2. Change the Runtime type to **T4 GPU**.
3. Run all cells sequentially.
4. The final cell will start a FastAPI server and print an `ngrok` URL.
5. Copy the `ngrok` URL and paste it into the Next.js Frontend UI to connect the application.

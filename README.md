# History Text Extraction and Model Adaptation (Kazakhstan History)

This project demonstrates an experimental pipeline for extracting historical text from a history book of Kazakhstan (in Russian) and adapting a language model using the extracted data.

The workflow combines:
- Optical Character Recognition (OCR) or vision-language techniques for text extraction
- Dataset preparation from raw historical text
- Further model adaptation / fine-tuning
- Usage of the OpenAI API for language model interaction

---

## Project Structure

```
.
├── history_project.ipynb
├── history_sft_dataset-2.json
├── history_text.txt
├── requirements.txt
└── README.md
```

### File Description

- **`history_project.ipynb`**  
  Main Jupyter Notebook containing the full pipeline: text extraction, preprocessing, dataset preparation, and model interaction.

- **`history_text.txt`**  
  Raw text extracted from a history book of Kazakhstan (Russian language).

- **`history_sft_dataset-2.json`**  
  Prepared dataset used for supervised fine-tuning or structured model adaptation.

- **`requirements.txt`**  
  List of Python dependencies required to run the notebook.

---

## Technologies Used

- Python
- Jupyter Notebook
- OCR / Vision-based text extraction
- PyTorch
- Hugging Face Transformers
- OpenAI API

---

## Setup and Installation

1. **Create a virtual environment** (optional but recommended):

```bash
python -m venv venv
source venv/bin/activate  # on Windows: venv\Scripts\activate
```

2. **Install dependencies**:

```bash
pip install -r requirements.txt
```

---

## Notes

- The project focuses on experimentation and learning rather than production deployment.
- Some components (OCR backend, model versions) may require additional system-level dependencies.
- The notebook is designed to be read top-down to understand the full workflow.

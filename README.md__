# Medical Analysis Reader

Windows desktop app for reading common medical-report files aloud. The app chooses Arabic for Arabic Windows and English otherwise; it does not offer a language switch or provide diagnoses.

## Source setup

Use Python 3.11, then install `desktop/requirements.txt`. Speech voices and Tesseract OCR data are downloaded by the Windows build workflow and are not included in this source package.

From the repository root in PowerShell:

```powershell
python -m pip install -r desktop/requirements.txt
$env:PYTHONPATH = "desktop"
python -m medical_analysis_reader

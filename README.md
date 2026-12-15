# WhatsApp Invite Sender

Turns an event poster into a personalized invitation using OCR and a local LLM (Ollama),
then sends it to a contact list through WhatsApp Web with a dry run, test send, send log and daily cap.

Use only with people who have opted in. WhatsApp restricts automated bulk messaging,
so keep volumes small and honor opt-outs. Never commit contact lists, posters or logs.

Setup: pip install pandas openpyxl pillow pytesseract requests pywhatkit
Install Tesseract (brew install tesseract) and run: ollama pull mistral
Open the notebook. With no files configured it runs in demo mode.

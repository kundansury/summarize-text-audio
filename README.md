# summarize-text-audio
Summarizes Text from Images Using AI and send back an audio file that you can listen to.

## Technologies used:
- [GCP Cloud Vision API](https://cloud.google.com/vision)
- [Open AI](https://openai.com/)
- [GCP text-to-speech API](https://cloud.google.com/text-to-speech)
- [Twilio](https://twilio.com)

## Run locally (Windows PowerShell)

1. Create and activate a virtual environment, then install dependencies:

```powershell
cd 'C:\Users\ASUS\Downloads\summarize-text-audio-main\summarize-text-audio-main'
python -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m pip install "Werkzeug==2.2.3" google-cloud-vision google-cloud-texttospeech
```

2. Copy `.env.example` to `.env` and fill values (or set environment variables):

```text
OPENAI_API_KEY=sk-...
GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\service-account.json
```

3. Run the app:

```powershell
.\venv\Scripts\python.exe app.py
```

4. Test the HTTP endpoint (GET):

Open http://localhost:8080/summary in your browser — a GET will return a message asking you to send a picture. Twilio webhook requests expect form data with `NumMedia` and `MediaUrl0`.

Notes:
- The project uses Google Cloud Vision and Text-to-Speech which require Google credentials (set `GOOGLE_APPLICATION_CREDENTIALS`).
- The OpenAI key should be provided in `OPENAI_API_KEY`.


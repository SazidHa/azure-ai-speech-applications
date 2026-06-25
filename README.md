# Azure AI Speech Applications

A collection of speech AI applications built with **Azure AI Speech Services**, **Azure AI Foundry**, and **Azure OpenAI**. This repository demonstrates practical implementations of text-to-speech, speech-to-text, speech translation, GPT-powered speech generation, audio transcription, and real-time conversational voice agents using Python.

---

## Features

* Text-to-Speech (TTS) using Azure Neural Voices
* Speech-to-Text (STT) using Azure Speech Recognition
* Voice-based Customer Service Bot
* AI-powered Doctor Consultation Note Generation
* Real-time Speech Translation
* GPT-powered Text-to-Speech with Tone Control
* GPT Audio Transcription
* Real-time Voice Agent using Azure Voice Live SDK

---

## Technology Stack

| Category      | Technologies                                             |
| ------------- | -------------------------------------------------------- |
| Language      | Python                                                   |
| AI Services   | Azure AI Speech Services, Azure AI Foundry, Azure OpenAI |
| Speech SDK    | Azure Cognitive Services Speech SDK                      |
| Voice Agent   | Azure AI Voice Live SDK                                  |
| Audio         | PyAudio, playsound3                                      |
| Configuration | python-dotenv                                            |

---

# Repository Structure

```text
.
├── audio/
│   └── consultation.wav
├── messages/
├── README.md
├── requirements.txt
├── .env.example
├── create_demo_audio.py
├── FOUNDRY_PORTAL_GUIDE.md
├── 1_SpeechSynthesis.py
├── 2_SpeechSynthesis_Foundry.py
├── 3_CustomerServiceBot.py
├── 4_DoctorConsultationNotes.py
├── 5_PocketTranslator.py
├── 6_GenerateSpeech_GPT.py
├── 7_TranscribeAudio_GPT.py
└── 8_VoiceLiveAgent.py
```

---

# Getting Started

## 1. Clone the repository

```bash
git clone https://github.com/<your-username>/azure-ai-speech-applications.git

cd azure-ai-speech-applications
```

---

## 2. Create a virtual environment

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### macOS / Linux

```bash
source .venv/bin/activate
```

---

## 3. Install dependencies

Using the requirements file:

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install azure-cognitiveservices-speech azure-ai-inference python-dotenv playsound3 openai "azure-ai-voicelive[aiohttp]" pyaudio
```

---

## 4. Configure Environment Variables

Create your environment file.

```bash
cp .env.example .env
```

Populate the following values from your Azure resources.

| Variable                       | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| `FOUNDRY_KEY`                  | Azure AI Foundry API Key                          |
| `FOUNDRY_ENDPOINT`             | Azure AI Foundry Endpoint                         |
| `SPEECH_REGION`                | Azure Speech region (for example `australiaeast`) |
| `FOUNDRY_MODEL`                | Deployed Foundry model name                       |
| `AZURE_OPENAI_SPEECH_ENDPOINT` | Azure OpenAI Speech endpoint                      |
| `AZURE_OPENAI_SPEECH_KEY`      | Azure OpenAI Speech API key                       |
| `VOICELIVE_ENDPOINT`           | Azure Voice Live endpoint                         |
| `VOICELIVE_KEY`                | Azure Voice Live API key                          |
| `VOICELIVE_MODEL`              | Voice Live model name                             |

> **Note:** `1_SpeechSynthesis.py` does not use the `.env` file. Enter the Speech Service key and region directly in the script as instructed.

---

# Recommended Run Order

To explore the applications progressively, run them in the following order:

```text
1_SpeechSynthesis.py

↓

2_SpeechSynthesis_Foundry.py

↓

3_CustomerServiceBot.py

↓

create_demo_audio.py

↓

4_DoctorConsultationNotes.py

↓

5_PocketTranslator.py

↓

6_GenerateSpeech_GPT.py

↓

7_TranscribeAudio_GPT.py

↓

8_VoiceLiveAgent.py
```

---

# Applications

## 1. Speech Synthesis

**File**

```text
1_SpeechSynthesis.py
```

Demonstrates Azure Text-to-Speech and Speech-to-Text.

### Features

* Convert text into speech
* Save generated audio as `greeting.wav`
* Transcribe WAV audio files

Run

```bash
python 1_SpeechSynthesis.py
```

---

## 2. Speech Synthesis with Azure AI Foundry

**File**

```text
2_SpeechSynthesis_Foundry.py
```

Performs the same speech synthesis and recognition workflow using Azure AI Foundry credentials loaded from the `.env` file.

Run

```bash
python 2_SpeechSynthesis_Foundry.py
```

---

## 3. Customer Service Voice Bot

**File**

```text
3_CustomerServiceBot.py
```

A simple voice-enabled customer service assistant for a fictional bank.

### Example interactions

* "Hello"
* "What's my balance?"
* "Goodbye"

Run

```bash
python 3_CustomerServiceBot.py
```

---

## Demo Audio Generator

**File**

```text
create_demo_audio.py
```

Generates a sample doctor-patient consultation recording using two Azure Neural Voices.

Generated file:

```text
audio/consultation.wav
```

Run

```bash
python create_demo_audio.py
```

> The generated consultation audio is already included in the repository.

---

## 4. Doctor Consultation Notes

**File**

```text
4_DoctorConsultationNotes.py
```

Transcribes a recorded consultation and uses Azure AI Foundry to generate structured SOAP (Subjective, Objective, Assessment, Plan) consultation notes.

Output

```text
consultation_notes.txt
```

Run

```bash
python 4_DoctorConsultationNotes.py
```

---

## 5. Pocket Translator

**File**

```text
5_PocketTranslator.py
```

A real-time speech translation application that converts spoken English into another language.

Supported languages

* Japanese
* French
* Spanish
* Hindi
* Chinese

Run

```bash
python 5_PocketTranslator.py
```

---

## 6. GPT Text-to-Speech

**File**

```text
6_GenerateSpeech_GPT.py
```

Uses Azure OpenAI's GPT text-to-speech model to synthesize speech with configurable speaking style, tone, and emotion.

Output

```text
speech.mp3
```

Run

```bash
python 6_GenerateSpeech_GPT.py
```

---

## 7. GPT Audio Transcription

**File**

```text
7_TranscribeAudio_GPT.py
```

Transcribes the `speech.mp3` file generated in the previous application.

Run

```bash
python 7_TranscribeAudio_GPT.py
```

> Run `6_GenerateSpeech_GPT.py` first.

---

## Portal Voice Agent Guide

**File**

```text
FOUNDRY_PORTAL_GUIDE.md
```

A step-by-step guide for testing a voice agent directly within the Azure AI Foundry portal before running the real-time Voice Live application.

---

## 8. Real-Time Voice Agent

**File**

```text
8_VoiceLiveAgent.py
```

Builds a real-time conversational AI voice assistant using the Azure AI Voice Live SDK and WebSockets.

Run

```bash
python 8_VoiceLiveAgent.py
```

Press **Ctrl + C** to end the session.

---

# Troubleshooting

| Problem                                            | Solution                                                 |
| -------------------------------------------------- | -------------------------------------------------------- |
| `No module named 'azure.cognitiveservices.speech'` | Install `azure-cognitiveservices-speech`                 |
| `No module named 'pyaudio'`                        | Install `pyaudio`                                        |
| `playsound3` errors                                | Install or reinstall `playsound3`                        |
| Microphone not detected                            | Verify your operating system microphone permissions      |
| `audio/consultation.wav` not found                 | Run `create_demo_audio.py` or verify the file exists     |
| `speech.mp3` not found                             | Run `6_GenerateSpeech_GPT.py` first                      |
| `.env` values not loading                          | Ensure you are running the scripts from the project root |

---

# Key Concepts Demonstrated

| Concept                       | Application |
| ----------------------------- | ----------- |
| Text-to-Speech (TTS)          | 1, 2, 3     |
| Speech-to-Text (STT)          | 1, 2, 4     |
| Continuous Speech Recognition | 4           |
| Neural Voices                 | 1–8         |
| LLM + Speech Pipeline         | 4           |
| Speech Translation            | 5           |
| GPT Text-to-Speech            | 6           |
| GPT Audio Transcription       | 7           |
| Real-time Voice Applications  | 8           |
| WebSocket Communication       | 8           |

---

## Acknowledgements

This project uses the following Microsoft Azure services:

* Azure AI Speech Services
* Azure AI Foundry
* Azure OpenAI
* Azure AI Voice Live SDK

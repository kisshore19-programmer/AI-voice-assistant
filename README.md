# 🎙️ Voice Assistant with Speech Recognition, LLM, and Text-to-Speech

A Python-based voice assistant that:
- Listens to your voice 🎧
- Thinks using an AI model 🧠
- Speaks back the response 🔊

This project integrates **speech recognition**, **Ollama (LLM)**, and **pyttsx3 (TTS)** to create an interactive conversational assistant.

---

## 🚀 Features
- **Speech Recognition**: Captures spoken input using `speech_recognition`.
- **AI Response Generation**: Uses [Ollama](https://ollama.ai) with the `llama3.2:latest` model to process queries.
- **Text-to-Speech**: Converts AI responses into spoken output with `pyttsx3`.
- **Exit Commands**: Say *exit*, *stop*, or *quit* to end the session.

---

## 📦 Requirements
Install dependencies with:

```bash
pip install speechrecognition ollama pyttsx3

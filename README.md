# Voice Medical Chatbot

A professional 3D-themed medical assistant that uses voice interaction to provide healthcare tips, symptom-based advice, and medical information.

## Overview

This project is a real-time voice-activated chatbot designed to assist users with medical queries. It leverages modern AI technologies for speech-to-text, natural language processing, and text-to-speech to provide a seamless hands-free experience.

## Technology Stack

- Frontend: Streamlit
- Language Model: Llama 3 (via Groq and LangChain)
- Speech-to-Text (STT): Deepgram Live Transcription
- Text-to-Speech (TTS): Deepgram Aura
- Orchestration: LangChain
- Audio Processing: Sounddevice and Pydub

## Project Workflow

1. User Input: The application captures audio from the user's microphone using the sounddevice library.
2. Transcription: The audio stream is sent to Deepgram's live transcription service, which converts speech into text in real-time.
3. Medical Domain Filtering: The text is processed by LangChain. A specialized prompt template ensures the assistant only responds to medical-related topics.
4. LLM Processing: Groq's Llama 3 model generates a concise and professional medical response.
5. Speech Synthesis: The generated text is sent to Deepgram's TTS engine to create an audio response.
6. Audio Playback: The response is played back to the user through the Streamlit interface, and the system automatically resumes listening for the next query.

## Core Features

- Voice-First Interaction: Fully hands-free communication.
- Medical Focus: Strict domain-specific responses to ensure professional relevance.
- Contextual Memory: Remembers previous parts of the conversation for better assistance.
- Dynamic 3D Interface: A dark-themed, visually engaging UI with pulse and wave animations.

## Setup and Installation

1. Install System Dependencies:
   On Linux systems, you may need libsndfile1 and ffmpeg.

2. Install Python Packages:
   pip install -r requirements.txt

3. Environment Variables:
   Create a .env file in the root directory and add your API keys:
   GROQ_API_KEY=your_groq_api_key
   DEEPGRAM_API_KEY=your_deepgram_api_key

4. Run the Application:
   streamlit run FinaL_Voice.py

## Usage

Upon launching, the assistant (Sarah) will introduce herself. After the introduction, the system will start listening automatically. Speak your medical query, and the assistant will respond both textually and via voice.

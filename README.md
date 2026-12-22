# Automation AI Dashboard

A Streamlit app that brings many automation tools into one menu. A student learning project.

## Sections

- Python tasks: WhatsApp, email, Instagram, calls, web scraping, Gemini
- HTML/JS mini tools
- Linux and Docker tools over SSH
- Windows automation
- AI-powered file explorer and agents
- Machine learning (Linear Regression, Random Forest)
- AWS, Kubernetes, prompt engineering and computer vision sections

## Tech Stack

Python, Streamlit, Gemini, LangChain, Paramiko, Boto3, Twilio

## Run Locally

```bash
pip install streamlit streamlit-option-menu boto3 paramiko pywhatkit langgraph langchain langchain-google-genai duckduckgo-search instagrapi twilio pyttsx3 SpeechRecognition google-generativeai requests beautifulsoup4
streamlit run menubase.py
```

Some sections may need extra packages.

## Configuration

API keys and account credentials are left blank in the code. Add your own before using those features, and never commit them.

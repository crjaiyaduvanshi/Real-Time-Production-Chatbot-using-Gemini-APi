# Real-Time Gemini Production Chatbot

A production-ready, domain-specific conversational AI chatbot powered by Google Gemini API, built using FastAPI + Streamlit, and deployed on AWS EC2.



# Features

   Gemini 1.5 Pro Integration
   Multi-turn conversational memory
   Advanced prompt engineering
   Real-time response system
   Streamlit interactive UI
   Redis-backed session memory
   Modular production architecture
   AWS EC2 Deployment



# Architecture

User → Streamlit UI → FastAPI → Prompt Layer → Gemini API
↓
Redis Memory



# Project Structure


gemini-chatbot/
│
├── app/
│   ├── main.py
│   ├── chat_engine.py
│   ├── prompt_manager.py
│   ├── memory.py
│   └── config.py
│
├── services/
│   └── gemini_service.py
│
├── ui/
│   └── streamlit_app.py
│
├── requirements.txt
└── .env




# Setup

# 1. Clone Repo


git clone <repo-url>
cd gemini-chatbot


# 2. Install Dependencies


pip install -r requirements.txt


# 3. Add Environment Variables

Create .env


GEMINI_API_KEY=your_key
REDIS_URL=redis://localhost:6379




# Run Backend


uvicorn app. main: app --host 0.0.0.0 --port 8000



# Run UI


streamlit run ui/streamlit_app.py



# Deployment

 AWS EC2
 Gunicorn
 Nginx Reverse Proxy



# Security

API keys stored in .env
Redis for persistent sessions
Reverse proxy isolation



# Future Enhancements

RAG (Retrieval Augmented Generation)
Vector DB Integration
Guardrails
Analytics Dashboard

# 📱 AI Agent–Driven Social Media Content Generator
A fully autonomous AI agent that converts YouTube videos into LinkedIn, Instagram, and Twitter posts.

---

## 🚀 Overview
This project implements a real **AI Agent** using the **OpenAI Agent SDK**.

The agent automatically:
- Retrieves YouTube video transcripts  
- Understands and analyzes video content  
- Generates platform-specific posts  
- Returns structured outputs via Streamlit UI  

This project demonstrates agentic workflows, tool usage, async execution, and structured output formatting.

---

## 🧠 Key Features

### ✔️ Autonomous AI Agent (OpenAI Agent SDK)
- Implements a reasoning loop: **Sense → Think → Act**
- Calls tools like `generate_content`
- Uses GPT-4o and GPT-4o-mini models

### ✔️ YouTube Transcript Extraction
- Fetches transcript using **YouTubeTranscriptAPI**
- Handles missing/disabled transcripts safely

### ✔️ Multi-Platform Post Generation
Generates posts for:
- LinkedIn  
- Instagram  
- Twitter  

### ✔️ Streamlit User Interface
- Input: video ID + query + platforms  
- Display generated content  
- Download results as `.txt`

### ✔️ Performance-Oriented Engineering
- AsyncIO for faster processing  
- Dataclasses for structured results  
- Built-in tracing for debugging  

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| AI Agent | OpenAI Agent SDK, GPT-4o, GPT-4o-mini |
| Backend | Python, AsyncIO |
| Frontend | Streamlit |
| Transcript Fetching | YouTubeTranscriptAPI |
| Tools | function_tool, WebSearchTool |
| Config | python-dotenv |
| Data Structures | Dataclasses, JSON |

---

## 📐 Architecture Diagram (High-Level)

```
User (Streamlit UI)
        │
        ▼
Input: YouTube Video ID + Query + Platforms
        │
        ▼
YouTube Transcript API
        │
        ▼
Content Writer Agent (OpenAI Agent SDK)
 ├─ Reasoning Engine (Sense → Think → Act)
 ├─ Tool: generate_content()
 ├─ Tool: WebSearchTool
 └─ Model: GPT-4o / GPT-4o-mini
        │
        ▼
Structured Output (List[Post])
        │
        ▼
Streamlit Frontend
 ├─ Expanders per platform
 └─ Download buttons
```

---

## 📂 Project Structure

```
📦 social-media-agent/
│
├── app.py                 # Streamlit UI
├── social_media_agent.py  # Agent logic, tools, transcript module
├── requirements.txt       # Dependencies
├── .env                   # API key (ignored in repo)
└── README.md              # Documentation
```

---

## ▶️ Getting Started

### 1️⃣ Clone the Repository
```bash
git clone <your-repo-url>
cd social-media-agent
```

### 2️⃣ Create a Virtual Environment
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Add Your API Key
Create `.env` in the root directory:

```
OPENAI_API_KEY=your_api_key_here
```

### 5️⃣ Run the Streamlit App
```bash
streamlit run app.py
```

### 6️⃣ Open in Browser
```
http://localhost:8501
```

---

## 🧪 Run the Script Version (No UI)

```bash
python social_media_agent.py
```

This will generate posts for default platforms directly in the console.

---

## 📌 Example Output (JSON)

```json
{
  "response": [
    {
      "platform": "LinkedIn",
      "content": "Generated professional LinkedIn post..."
    },
    {
      "platform": "Instagram",
      "content": "Short and catchy Instagram caption..."
    }
  ]
}
```

---

## 🌱 Future Enhancements
- Auto-posting to social platforms  
- Blog/long-form article generation  
- Support for more platforms (Reddit, Quora, Medium)  
- Multi-language output  
- Quality-improver reviewer agent  
- Transcript caching system  

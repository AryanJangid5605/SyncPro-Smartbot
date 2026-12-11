
<!-- ==================== SYNCPRO SMARTBOT ==================== -->

<p align="center">
  <img width="100%" alt="SyncPro SmartBot"
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,40:764BA2,100:667EEA&height=240&section=header&text=SyncPro%20SmartBot&fontSize=50&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Intelligence%20Meets%20Conversation&descSize=18&descAlignY=60"/>
</p>

<p align="center">
  <img alt="Animated introduction"
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=9D8CFF&center=true&vCenter=true&width=600&lines=AI-Powered+Conversational+Assistant;Powered+by+Google+Gemini;Built+with+Python+and+Streamlit"/>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.13%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-1.52%2B-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-2.5_Flash_Lite-764BA2?style=for-the-badge"/>
  <img alt="uv" src="https://img.shields.io/badge/uv-Package_Manager-667EEA?style=for-the-badge"/>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/VERSION-0.1.0-667EEA?style=flat-square"/>
  <img alt="Domain" src="https://img.shields.io/badge/DOMAIN-Generative_AI-764BA2?style=flat-square"/>
  <img alt="Status" src="https://img.shields.io/badge/STATUS-Active_Development-2EA043?style=flat-square"/>
</p>

---

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#application-preview">Preview</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

## Overview

**SyncPro SmartBot** is an AI-powered conversational
application that integrates Google's Gemini language
model with a modern Streamlit interface.

The project demonstrates the practical implementation
of Generative AI, REST API integration, session-state
management and custom frontend styling within a
Python application.

SyncPro aims to make AI-assisted conversations
accessible through a simple, intuitive and visually
engaging user experience.

### Project Objectives

- Integrate a large language model into a Python application.
- Develop an intuitive conversational user interface.
- Manage session-based interaction history.
- Implement environment-based API configuration.
- Explore practical Generative AI engineering.

---

## Application Preview

<p align="center">
  <img src="./assets/chat-demo.webp.png" width="100%" alt="SyncPro SmartBot Application Interface"/>
</p>

<p align="center">
  <i>SyncPro SmartBot featuring custom chat bubbles,
  session statistics and Gemini-generated responses.</i>
</p>

---

## Features

| Feature | Description |
|---|---|
| Generative AI | Text generation using Gemini 2.5 Flash-Lite |
| Interactive Interface | Streamlit-based conversational application |
| Custom Styling | Gradient sidebar, CSS animations and chat bubbles |
| Session History | Displays conversation history during an active session |
| Query Statistics | Tracks the number of submitted queries |
| Clear History | Resets conversation history and query counters |
| API Configuration | Loads credentials using environment variables |
| Welcome Screen | Displays suggested use cases for new users |

---

## Architecture

SyncPro follows a lightweight architecture that
connects the Streamlit frontend with Google's Gemini
API through a Python application.

<p align="center">
  <img src="./assets/architecture.svg.png" width="85%" alt="SyncPro SmartBot System Architecture"/>
</p>

<p align="center">
  <i>System architecture and AI request-processing workflow.</i>
</p>

### Request Lifecycle

1. The user enters a prompt in the Streamlit interface.
2. The Python application receives the submitted query.
3. The application sends the query to the Gemini API.
4. Gemini 2.5 Flash-Lite generates a text response.
5. The interaction is stored in Streamlit session state.
6. The updated conversation is displayed to the user.

> The current implementation maintains visual
> conversation history. Previous messages are not yet
> passed to the language model as conversational context.

---

## Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,git,github,vscode&theme=dark" alt="Development Technologies"/>
</p>

<p align="center">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-0D1117?style=for-the-badge&logo=streamlit&logoColor=FF4B4B"/>
  <img alt="Google Gemini" src="https://img.shields.io/badge/Google_Gemini-0D1117?style=for-the-badge&logoColor=667EEA"/>
  <img alt="CSS" src="https://img.shields.io/badge/CSS-0D1117?style=for-the-badge&logo=css&logoColor=1572B6"/>
  <img alt="uv" src="https://img.shields.io/badge/uv-0D1117?style=for-the-badge&logo=uv&logoColor=C77DFF"/>
</p>

| Technology | Purpose |
|---|---|
| Python 3.13+ | Core application development |
| Google Gemini API | AI-powered text generation |
| Streamlit | Interactive web interface |
| Google Generative AI SDK | Language model integration |
| Python-dotenv | Environment variable management |
| CSS | Custom interface styling |
| uv | Dependency and environment management |
| Git and GitHub | Version control |

---

## Project Structure

```text
SyncPro-Smartbot/
│
├── assets/
│   ├── chat-demo.webp
│   └── architecture.svg
│
├── app.py
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
└── README.md
```

### Core Components

| File | Responsibility |
|---|---|
| `app.py` | Gemini integration, application logic and UI |
| `pyproject.toml` | Project metadata and dependencies |
| `uv.lock` | Reproducible dependency resolution |
| `.env.example` | Environment configuration template |
| `.gitignore` | Excludes private and generated files |
| `assets/` | Application screenshots and architecture diagram |
| `README.md` | Project documentation |

---

## Installation

### Prerequisites

Before running the application, ensure you have:

- Python 3.13 or above
- Git
- uv package manager
- A valid Google Gemini API key

Get your Gemini API key from
[Google AI Studio](https://aistudio.google.com/app/apikey).

### Step 1 - Clone the Repository

```bash
git clone https://github.com/AryanJangid5605/SyncPro-Smartbot.git
cd SyncPro-Smartbot
```

### Step 2 - Install Dependencies

Using uv:

```bash
uv sync
```

### Step 3 - Configure Environment Variables

Create a local `.env` file in the project root
and add your Gemini API key:

```env
GOOGLE_API_KEY=your_api_key_here
```

Ensure that `.env` is excluded through `.gitignore`.

**Never commit or publicly share your actual API key.**

### Step 4 - Launch the Application

```bash
uv run streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

If a different port is assigned, use the URL
displayed in your terminal.

---

## Usage

1. Launch the Streamlit application.
2. Enter a question or prompt.
3. Click the Send button.
4. View the AI-generated response.
5. Monitor query statistics in the sidebar.
6. Click Clear History to reset the conversation.

### Example Prompts

<details>
<summary><b>Educational Assistance</b></summary>

```text
Explain neural networks in simple terms.
```

```text
What is the difference between machine learning
and deep learning?
```

</details>

<details>
<summary><b>Programming Assistance</b></summary>

```text
Write a Python function to implement binary search.
```

```text
Explain the difference between SQL and NoSQL.
```

</details>

<details>
<summary><b>Writing and Problem Solving</b></summary>

```text
Explain gradient descent with a simple example.
```

```text
Help me draft a professional project description.
```

</details>

---

## Core AI Integration

The application communicates with Google's Gemini
model using the Google Generative AI Python SDK.

```python
import os
import google.generativeai as genai

from dotenv import load_dotenv

load_dotenv()

genai.configure(
    api_key=os.getenv("GOOGLE_API_KEY")
)

model = genai.GenerativeModel(
    "gemini-2.5-flash-lite"
)

def my_output(query):
    response = model.generate_content(query)
    return response.text
```

This function acts as the communication layer
between the Python application and the Gemini model.

---

## Session Management

Streamlit session state maintains application data
across reruns during the active user session.

```python
if "messages" not in st.session_state:
    st.session_state.messages = []

if "query_count" not in st.session_state:
    st.session_state.query_count = 0
```

The application uses session state to:

- Display previous user and assistant messages.
- Track submitted queries.
- Maintain the conversation interface across reruns.
- Reset interaction history when requested.

---

## Security

<p>
  <img alt="Security" src="https://img.shields.io/badge/SECURITY-Environment_Based_Configuration-2EA043?style=flat-square"/>
</p>

The project follows environment-based credential
configuration.

Recommended security practices:

- Store API credentials in a private `.env` file.
- Exclude sensitive files through `.gitignore`.
- Use `.env.example` to document required variables.
- Never expose API keys in source code or screenshots.
- Rotate credentials immediately if exposed.

### Planned Security Improvements

- Migrate to native Streamlit chat components.
- Avoid rendering untrusted content as raw HTML.
- Implement safer API exception handling.
- Introduce application usage and rate controls.

---

## Current Limitations

- The application does not currently support web search.
- AI-generated responses may contain inaccurate or outdated information.
- Previous messages are not passed to Gemini as conversational context.
- Conversation history is not stored persistently.
- API exception handling requires further development.

SyncPro is an experimental Generative AI application,
not a verified source of factual information.

---

## Roadmap

<details open>
<summary><b>PHASE 01 // Core Application</b></summary>

- [x] Gemini API integration
- [x] Streamlit application
- [x] Custom CSS interface
- [x] Session-based message history
- [x] Query statistics
- [x] Clear history functionality

</details>

<details>
<summary><b>PHASE 02 // Intelligence Upgrade</b></summary>

- [ ] Migrate to the newer Google Gen AI SDK
- [ ] Multi-turn conversational memory
- [ ] Google Search grounding
- [ ] Streaming AI responses
- [ ] Configurable model selection
- [ ] Improved system instructions

</details>

<details>
<summary><b>PHASE 03 // Engineering Upgrade</b></summary>

- [ ] Modular application architecture
- [ ] Native Streamlit chat components
- [ ] API exception handling
- [ ] Automated unit testing
- [ ] GitHub Actions CI
- [ ] API usage and cost controls
- [ ] Docker configuration

</details>

<details>
<summary><b>PHASE 04 // Advanced AI Capabilities</b></summary>

- [ ] PDF and document interaction
- [ ] Retrieval-Augmented Generation
- [ ] Persistent conversation storage
- [ ] Chat history export
- [ ] Public cloud deployment

</details>

---

## Developer

<p align="center">
  <img width="100" alt="Aryan Jangid"
    src="https://github.com/AryanJangid5605.png"/>
</p>

<h2 align="center">Aryan Jangid</h2>

<p align="center">
  Artificial Intelligence · Machine Learning · Generative AI
</p>

<p align="center">
  <a href="https://github.com/AryanJangid5605">
    <img alt="GitHub" src="https://img.shields.io/badge/GITHUB-0D1117?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/aryan-jangid-131bbb1a8/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:jangidaryan5605@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/EMAIL-764BA2?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <b>SyncPro SmartBot</b>
</p>

<p align="center">
  <i>Connecting human curiosity with artificial intelligence.</i>
</p>

<p align="center">
  <img width="100%" alt="SyncPro Footer"
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,40:764BA2,100:667EEA&height=120&section=footer"/>
</p>

<!-- ==================== END OF README ==================== -->

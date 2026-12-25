# 🎙️ AI-Powered Voice-Based Mock Interview System

An AI-powered mock interview system that conducts personalized technical interviews, accepts voice and text-based responses, evaluates candidate performance, and provides personalized feedback using Large Language Models (LLMs).

The application is built using Python, Streamlit, LangChain, Groq API, and Whisper Speech-to-Text.

---

## 📌 Project Overview

The AI-Powered Voice-Based Mock Interview System helps students, freshers, and job seekers prepare for technical interviews through interactive AI-driven interview sessions.

The system generates questions based on the candidate's job role, skills, experience level, and selected difficulty. It maintains conversation history, evaluates individual answers, and generates a detailed performance report.

---

## 🚀 Key Features

- 🎯 Personalized interview question generation
- 🎙️ Voice-based answer recording
- 📝 Text-based answer submission
- 🧠 Context-aware follow-up questions
- 💬 Conversational memory using MessagesPlaceholder
- 📊 Individual answer evaluation
- 📈 Automated performance scoring
- ✅ Correct answer suggestions
- 💡 Personalized improvement recommendations
- 🔒 Copy and paste restrictions during interviews
- 📥 Downloadable interview performance report
- 🔄 Interview reset functionality
- 🔐 API key management using Streamlit Secrets

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Streamlit | Web application and user interface |
| LangChain | LLM integration and prompt management |
| Groq API | LLM inference and speech transcription |
| GPT-OSS-120B | Interview generation and answer evaluation |
| Whisper Large V3 Turbo | Speech-to-text conversion |
| Pydantic | Structured output validation |
| JavaScript | Clipboard restrictions |
| Streamlit Session State | Conversation management |

---

## 🤖 AI Models Used

### 1. GPT-OSS-120B

**Model ID:** `openai/gpt-oss-120b`

Used for:

- Technical interview question generation
- Context-aware follow-up questions
- Candidate answer evaluation
- Technical knowledge assessment
- Personalized feedback generation

### 2. Whisper Large V3 Turbo

**Model ID:** `whisper-large-v3-turbo`

Used for:

- Voice recognition
- Speech-to-text conversion
- Audio transcription

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Candidate Details] --> B[Streamlit Interface]
    B --> C[LangChain ChatPromptTemplate]
    C --> D[Groq LLM]
    D --> E[Generate Interview Question]
    E --> F{Answer Method}
    F --> G[Voice Input]
    F --> H[Text Input]
    G --> I[Whisper Speech-to-Text]
    I --> J[Candidate Answer]
    H --> J
    J --> K[Conversation History]
    K --> L{Interview Completed?}
    L -->|No| C
    L -->|Yes| M[Individual Answer Evaluation]
    M --> N[Performance Scoring]
    N --> O[Final Feedback Report]
```

---

## 📂 Project Structure

```text
AI-Powered-Voice-Based-Mock-Interview/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
│
└── .streamlit/
    └── secrets.toml  # Local configuration only
```

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/sanjaykumar-21/AI-Powered-Voice-Based-Mock-Interview.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-Powered-Voice-Based-Mock-Interview
```

### Step 3: Create a Virtual Environment

```bash
python -m venv chat_bot
```

### Step 4: Activate the Virtual Environment

**Windows (Command Prompt)**

```cmd
chat_bot\Scripts\activate.bat
```

**Windows (PowerShell)**

```powershell
.\chat_bot\Scripts\Activate.ps1
```

**Mac/Linux**

```bash
source chat_bot/bin/activate
```

### Step 5: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Ensure Streamlit version 1.52 or higher is installed.

```bash
python -m pip install "streamlit>=1.52,<2"
```

### Step 6: Configure Groq API Key

Generate an API key from the [Groq Console](https://console.groq.com/keys).

Create a `.streamlit` folder and add a `secrets.toml` file inside it.

```toml
GROQ_API_KEY = "your_groq_api_key_here"
```

> ⚠️ Never upload your actual API key or secrets.toml file to GitHub.

### Step 7: Run the Application

```bash
python -m streamlit run app.py
```

Open the application in your browser.

```text
http://localhost:8501
```

---

## 🎯 How to Use

1. Enter your desired job role.
2. Enter your technical skills.
3. Select your experience level.
4. Choose the interview difficulty.
5. Select the number of interview questions.
6. Click **Start Interview**.
7. Record your voice or type your answer.
8. Review the transcription.
9. Submit your answer.
10. Complete the interview.
11. Review your performance report.
12. Download your feedback.

---

## 📋 Sample Interview Configuration

| Parameter | Example |
|-----------|---------|
| Job Role | Data Analyst |
| Skills | Python, SQL, Power BI |
| Experience Level | Fresher |
| Difficulty | Medium |
| Number of Questions | 5 |

---

## 📊 Performance Evaluation

Each question-answer pair is evaluated independently to reduce context confusion and improve feedback relevance.

The evaluation considers:

- Technical accuracy
- Communication clarity
- Problem-solving ability
- Answer completeness
- Relevant strengths and weaknesses
- Areas for improvement

### Sample Performance Report

| Evaluation Criteria | Score |
|---------------------|-------|
| Technical Knowledge | 8/10 |
| Communication Skills | 7/10 |
| Problem Solving | 9/10 |
| Overall Performance | 8/10 |

### Question-wise Feedback

Each evaluated question contains:

- Interview question
- Candidate answer
- Individual score
- Detailed feedback
- Example answer

The overall score is calculated by averaging individual question scores. Unassessed skills are excluded from the respective question's score.

AI-generated evaluations are intended for interview practice and may contain inaccuracies.

---

## 🧠 Generative AI Concepts Implemented

- Large Language Models (LLMs)
- Prompt Engineering
- Zero-Shot Prompting
- ChatPromptTemplate
- MessagesPlaceholder
- HumanMessage and AIMessage
- Conversational Memory
- LangChain Expression Language (LCEL)
- Context-Aware Question Generation
- LLM-as-a-Judge
- Structured JSON Output
- Pydantic Validation
- Speech-to-Text Conversion
- Session State Management

This project uses direct LLM inference without requiring Retrieval-Augmented Generation (RAG), vector databases, embeddings, or model fine-tuning.

---

## 🔒 Security and Interview Integrity

- API keys are managed using Streamlit Secrets.
- Sensitive configuration files are excluded using `.gitignore`.
- Copy and paste operations are restricted during interviews.
- Clipboard shortcuts are restricted during active interview sessions.
- Candidate answers are maintained using session state.

Browser-based clipboard restrictions are intended to discourage copying and cannot completely prevent cheating.

Audio recordings submitted for transcription and interview content are processed through the Groq API. Users should avoid sharing sensitive personal information.

---

## ☁️ Deployment

The application can be deployed using Streamlit Community Cloud.

1. Upload the project files to GitHub.
2. Open [Streamlit Community Cloud](https://share.streamlit.io/).
3. Connect your GitHub account.
4. Select the project repository.
5. Select the `main` branch.
6. Set the main file path to `app.py`.
7. Configure the Groq API key under Advanced Settings → Secrets.
8. Click Deploy.

---

## 🔮 Future Enhancements

- [ ] AI interviewer with Text-to-Speech
- [ ] Resume-based interview question generation
- [ ] HR interview preparation
- [ ] Interview timer
- [ ] Multiple language support
- [ ] Coding interview assessment
- [ ] User authentication
- [ ] Interview history dashboard
- [ ] Performance analytics and visualizations
- [ ] PDF performance report generation
- [ ] Personalized learning roadmap

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Integrating Large Language Models using LangChain
- Designing dynamic prompt templates
- Managing multi-turn conversations
- Implementing speech recognition
- Developing AI-powered evaluation systems
- Validating structured LLM responses
- Building interactive applications with Streamlit
- Managing API credentials
- Version control using Git and GitHub

---

## 👨‍💻 Author

**Sanjay Kumar**

- GitHub: [@sanjaykumar-21](https://github.com/sanjaykumar-21)

---

## ⭐ Support

If you find this project useful, consider giving it a star on GitHub!

---

**Built with Python, LangChain, Streamlit, Groq and Generative AI.**

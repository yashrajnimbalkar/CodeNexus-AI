# CodeNexus AI 🚀
### AI-Powered Code Debugging and Automated Error Fixing Platform

CodeNexus AI is an intelligent, AI-powered code debugging platform designed to simplify the software debugging process. It analyzes source code and error logs, identifies potential issues, and generates corrected code with the help of Google's Gemini AI.

Instead of spending hours manually identifying bugs, developers can use CodeNexus AI to understand errors, receive AI-generated fixes, and improve their development workflow.

---

## ✨ Key Features

- **AI-Powered Debugging:** Uses Google Gemini AI to analyze source code and identify programming errors.
- **Automated Code Fixing:** Generates corrected code based on the provided source code and error descriptions.
- **Error Analysis:** Processes error logs to understand the root cause of programming issues.
- **Intelligent Suggestions:** Provides AI-driven recommendations to help developers resolve coding problems.
- **Backend API Integration:** Uses FastAPI to handle code submissions and communicate with the AI model.
- **Interactive Web Interface:** Provides a user-friendly interface for submitting code and viewing debugging results.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| Google Gemini AI | AI-powered code analysis and fixing |
| Uvicorn | ASGI server |
| HTML, CSS, JavaScript | Frontend development |
| REST API | Frontend-backend communication |
| Git & GitHub | Version control |

---

## 🏗️ System Architecture

```text
          USER
            |
            ▼
     CodeNexus AI
      Web Interface
            |
            ▼
       FastAPI Backend
            |
            ▼
    Code & Error Analysis
            |
            ▼
      Google Gemini AI
            |
            ▼
     AI-Generated Fix
            |
            ▼
   Corrected Code & Suggestions
            |
            ▼
       USER INTERFACE
```

---

## ⚙️ How It Works

1. **Submit Code:** The developer enters the source code that needs debugging.
2. **Provide Error Details:** The developer provides the corresponding error message or error log.
3. **Backend Processing:** FastAPI receives the input and prepares it for AI analysis.
4. **AI Analysis:** Google Gemini AI analyzes the code, identifies potential bugs, and determines appropriate corrections.
5. **Generate Fix:** The AI generates corrected code and debugging suggestions.
6. **Display Results:** The results are returned through the API and displayed to the user.

---

## 🚀 Getting Started

Follow these steps to run CodeNexus AI locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or above
- Node.js and npm (if required by the frontend)
- Git
- Google Gemini API Key

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CodeNexus-AI.git
```

```bash
cd CodeNexus-AI
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_google_gemini_api_key
```

**Important:** Never upload your actual API key or `.env` file to GitHub.

### 4. Start the Backend Server

Run the following command:

```bash
uvicorn main:app --reload
```

The backend server will start at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Run the Frontend

Open the frontend directory and follow its setup instructions. If it is a static HTML, CSS, and JavaScript frontend, you can launch it using VS Code Live Server.

---

## 🔌 API Reference

### Process Code Fix

**Endpoint:**

```http
POST /process-fix
```

**Request Body:**

```json
{
  "code": "def add(a, b):\n    return a - b",
  "error_log": "The function should add two numbers but returns their difference."
}
```

**Purpose:**

- Accepts source code and error details.
- Sends the information for AI-powered analysis.
- Generates an appropriate code correction.
- Returns the debugging results to the frontend.

**Note:** The exact response structure depends on the backend implementation.

---

## 🔐 Environment Configuration

| Variable | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API authentication key |

Keep sensitive credentials in environment variables and exclude `.env` files from version control.

---

## 🎯 Project Objectives

- Reduce the time spent on manual debugging.
- Make programming error analysis easier for developers.
- Leverage Generative AI for automated code correction.
- Improve developer productivity through intelligent debugging assistance.
- Build practical experience integrating AI models with RESTful backend services.

---

## 🔮 Future Enhancements

- Support for multiple programming languages.
- Integration with additional AI models.
- Automatic code execution and validation in a secure sandbox.
- GitHub repository integration for automated code review.
- Detailed debugging explanations with line-by-line suggestions.
- Code quality analysis and optimization recommendations.
- User authentication and debugging history.
- One-click code correction and export functionality.

---

## 👨‍💻 Author

**Yashraj Nimbalkar**

B.Tech – Artificial Intelligence and Data Science

GitHub: [Your GitHub Profile](https://github.com/YOUR_USERNAME)

LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/)

---

## ⭐ Support

If you find CodeNexus AI useful, consider giving this repository a ⭐ on GitHub!

**CodeNexus AI – Making Debugging Smarter with Artificial Intelligence.**

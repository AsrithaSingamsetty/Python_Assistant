# 🐍 Python Programming Assistant

An AI-powered Python Programming Assistant built using **Python, Streamlit, and Groq API**. It helps users learn Python programming concepts, understand code examples, debug errors, and improve their programming skills through an interactive chatbot.

## 📌 Problem Statement

Develop an AI-powered Python Programming Assistant that helps users understand and learn Python programming.

## 🎯 Description

Build a chatbot that helps users learn Python programming concepts. It explains Python topics, provides code examples, helps users understand errors, and answers programming-related questions. The assistant is designed to focus exclusively on Python programming queries.

## ✨ Features

- **Concept Explanation:** Explains Python topics in simple and beginner-friendly language.
- **Code Examples:** Provides Python code snippets for better understanding.
- **Error Debugging:** Helps users identify and understand Python errors.
- **Step-by-Step Guidance:** Explains how Python code works.
- **Topic Coverage:** Supports variables, data types, loops, functions, lists, tuples, dictionaries, OOP, and more.
- **Conversation History:** Maintains previous messages during the chat session.
- **Domain Restriction:** Uses prompt engineering to focus only on Python programming-related questions.
- **Clear Chat:** Allows users to reset the conversation.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- GPT-OSS 120B
- Prompt Engineering
- Python Dotenv

## 📂 Project Structure

```text
Python-Programming-Assistant/
│
├── app.py
├── .env
├── requirements.txt
├── README.md
└── venv/
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Python-Programming-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

If you don't have a requirements file yet, install the packages using:

```bash
pip install streamlit python-dotenv groq
```

### 6. Configure API Key

Create a `.env` file in the project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/).

**Note:** Never upload your `.env` file or expose your API key on GitHub.

### 7. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your default web browser.

## 🖥️ Application Workflow

1. The user enters a Python programming question.
2. Streamlit captures the user's input.
3. The conversation history and system prompt are passed to the Groq API.
4. The LLM generates a relevant Python programming response.
5. The chatbot displays the response through the Streamlit interface.

## 🔮 Future Enhancements

- Support interactive Python coding exercises.
- Add a dedicated code execution environment.
- Include quizzes and practice problems.
- Provide more detailed debugging assistance.
- Add learning levels for beginners and advanced users.

## 🚀 Live Demo

Try the Python Programming Assistant here:

🔗 **[Launch Python Programming Assistant](https://pythonassistant-d33famvrpahvf4wqbjsubq.streamlit.app/)**

Explore Python concepts, get code examples, and understand programming errors with your AI-powered assistant!

## ⚠️ Disclaimer

This assistant is designed for educational purposes and focuses on Python programming-related queries. Always test generated code before using it in real-world applications.

## 👩‍💻 Author

**Asritha Singamsetty**

GitHub: [AsrithaSingamsetty](https://github.com/AsrithaSingamsetty)

---

⭐ If you find this project useful, consider giving the repository a star!

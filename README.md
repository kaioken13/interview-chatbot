# interview-chatbot
Interview Chatbot developed with 365 Careers LLM Engineering Course
# 💬 AI Interviewer Chatbot

This project is an AI-based job interview simulator, developed to provide a realistic experience in preparing for selection processes. The chatbot takes on the role of an HR executive, conducting personalized interviews and providing technical and behavioral feedback.

> **Academic Note**: This project was developed as a practical part of the **LLM Engineering** course on the **365 Careers** platform.

## 🚀 Features

* **Profile Customization**: Dynamically collects the candidate's name, experience, and technical skills.

* **Corporate Context**: Simulates interviews for leading companies (Amazon, Meta, Spotify, etc.) at different seniority levels (Junior, Mid-level, Senior).

* **Interactivity via LLM**: Uses the OpenAI `gpt-4o` model to generate dynamic questions based on the user's history.

* **Feedback Loop**: After 5 interactions, the system generates a score from 1 to 10 and a detailed performance analysis.

* **Session Management**: Robust implementation using `st.session_state` to maintain chat and form persistence.

## 🛠️ Technologies Used

* **Python**: Base language of the project.

* **Streamlit**: Main framework for the user interface (UI).

* **OpenAI API (GPT-40)**: Artificial intelligence engine for chat and feedback evaluation.

* **Streamlit JS Eval**: Integration with JavaScript for application restart management.

## 📋 Prerequisites

You will need an OpenAI API key to run this project.

1. Clone this repository:

``bash

git clone [https://github.com/your-username/your-repository.git](https://github.com/your-username/your-repository.git)

Install the necessary dependencies:

Bash
pip install streamlit openai streamlit-js-eval

## ⚙️ Security Configuration

This project uses Streamlit's secrets system to protect the API key. Create a `secrets.toml` file inside a folder called `.streamlit/` in the root of your project:

```toml
# .streamlit/secrets.toml
OPENAI_API_KEY = "your_openai_key_here"

Important: The .streamlit/secrets.toml file must be listed in your .gitignore to prevent credential leaks in public repositories.

🏃 How to Run
To start the chatbot locally, run the following command in the terminal:

Bash: streamlit run app.py

Developed by Thiago

Focus on Data Engineering, MLOps, and Rust Development.

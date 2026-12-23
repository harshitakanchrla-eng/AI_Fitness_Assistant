# 💪 AI-Powered Fitness Assistant

An AI-powered Fitness Assistant chatbot developed using **Python, Streamlit, and Groq API**. This application provides general fitness and workout guidance through an interactive conversational interface.

The chatbot helps users explore workout routines, exercise techniques, fitness tips, and basic physical wellness recommendations. It aims to encourage safe, practical, and healthy fitness habits.

## 🌐 Live Demo

**Try the Fitness Assistant here:** [Add Your Deployed Chatbot URL Here]

## 🎯 Problem Statement

Develop an AI-powered Fitness Assistant that provides general fitness and workout guidance. It should suggest workout routines, exercise tips, and basic fitness recommendations. The assistant should provide safe and practical fitness guidance.

## ✨ Features

- **AI-Powered Fitness Guidance:** Provides fitness-related answers using Groq API.
- **Workout Suggestions:** Suggests general workout routines for different fitness levels.
- **Exercise Guidance:** Explains exercises and proper workout techniques.
- **Fitness Tips:** Provides recommendations for strength training, cardio, flexibility, and endurance.
- **Warm-up and Cool-down Guidance:** Encourages safe workout practices.
- **Topic Restriction:** Responds only to fitness-related questions and rejects unrelated queries.
- **Chat History:** Maintains conversation history during the session.
- **Clear Chat:** Allows users to clear previous conversations.
- **Interactive Interface:** Simple and user-friendly Streamlit interface.
- **Safety Recommendations:** Encourages users to avoid overtraining and seek professional guidance when necessary.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- Groq Python SDK
- Python-dotenv
- Large Language Model (LLM)

## 📂 Project Structure

```text
Fitness-Assistant/
│
├── app.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Fitness-Assistant
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Groq API Key

Create a `.env` file in the project directory.

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your actual Groq API key.

### 5. Run the Application

```bash
streamlit run app.py
```

The Fitness Assistant chatbot will open in your web browser.

## 📦 Requirements

The `requirements.txt` file contains:

```text
streamlit
python-dotenv
groq
```

## 💬 Sample Questions

Users can ask questions such as:

- Suggest a beginner-friendly workout routine.
- Give me a 7-day workout plan.
- How can I improve my stamina?
- What are the benefits of strength training?
- Explain the importance of warm-up exercises.
- Suggest exercises for improving flexibility.
- How can I maintain a consistent fitness routine?

## 🔐 API Key Security

- Store the Groq API key in the `.env` file.
- Never upload your API key to GitHub.
- Add `.env` to `.gitignore` to protect sensitive information.

## 🛡️ Safety Disclaimer

This chatbot provides general fitness and workout information for educational purposes only. It does not replace professional medical advice or individualized fitness assessments. Users with injuries, medical conditions, or physical limitations should consult qualified healthcare or fitness professionals before starting an exercise routine.

## 👩‍💻 Developer

Developed as an AI-based fitness chatbot project to explore Generative AI, Large Language Models, API integration, and interactive web application development.

---

⭐ If you find this project useful, consider giving it a star!

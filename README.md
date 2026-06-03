# 🚀 Educational_AI_platform

Educational_AI_platform is an **AI-powered multilingual educational platform** designed to make learning easier and more accessible using **Artificial Intelligence, Voice Assistance, and Language Translation**.

This platform helps students learn subjects, ask questions through text or voice, and receive intelligent responses in multiple languages.

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge\&logo=python)
![Flask](https://img.shields.io/badge/Flask-Backend-green?style=for-the-badge\&logo=flask)
![AI Powered](https://img.shields.io/badge/AI-Powered-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

### AI-Powered Smart Learning Platform

</div>

---

## 📌 Features

### 🎓 Educational Learning

* Mathematics learning support
* Science explanations
* English grammar and learning
* Social Studies guidance

### 🌍 Multilingual Support

Supports multiple languages:

* Hindi
* Bengali
* Marathi
* Telugu
* Tamil
* Gujarati
* Kannada
* English

### 🎙️ Voice Features

* Speech-to-Text (Voice Input)
* Text-to-Speech (Voice Output)
* Voice-based interaction

### 🤖 AI Features

* AI-generated responses
* Smart educational assistance
* Language translation support
* FAQ assistance

---

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* Flask

### AI / NLP

* NLTK
* Sumy

### Audio Processing

* SpeechRecognition
* gTTS
* PyAudio
* pygame

---

## 📂 Project Structure

```bash
Educational_AI_platform/
│── app.py
│── chatbot_helpers.py
│── content_manager.py
│── translation_service.py
│── requirements.txt
│── README.md
│
├── static/
│   ├── style.css
│   └── script.js
│
├── templates/
│   └── index.html
│
├── content_library/
│   ├── subjects/
│   └── institutional/
│
└── temp_audio/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Educational_AI_platform.git
cd Educational_AI_platform
```

### 2. Create Virtual Environment

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download NLTK Data

Run the following command:

```bash
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

### 5. Run the Project

```bash
python app.py
```

### 6. Open in Browser

```bash
http://localhost:5000
```

---

## 🎯 Usage

1. Open the application in browser
2. Select preferred language
3. Ask questions using text or voice
4. Receive AI-powered responses instantly

---

## 📦 Required Libraries

```txt
Flask
nltk
sumy
gtts
pygame
SpeechRecognition
PyAudio
requests
```

Install manually if required:

```bash
pip install flask nltk sumy gtts pygame SpeechRecognition pyaudio requests
```

---

## 🔍 Example Features

### Text-Based Learning

Students can ask educational questions through text.

Example:

```text
Explain Pythagoras theorem
What is photosynthesis?
Explain parts of speech
```

### Voice-Based Learning

Students can interact using microphone input and receive voice responses.

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 🔧 Troubleshooting

### PyAudio Installation Issue (Windows)

```bash
pip install pipwin
pipwin install pyaudio
```

### NLTK Data Missing

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

### Flask Not Found Error

```bash
pip install flask
```

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Developer

**Mahesh Kumar Sahu**
AI/ML Enthusiast | Python Developer | Full Stack Developer

---

<div align="center">

### ⭐ If you like this project, give it a star on GitHub!

Made with ❤️ for smarter education using AI

</div>

# 🧠 Quizzler App

A GUI-based True/False quiz application built with **Python** and **Tkinter**.  
The app fetches real-time questions from the **Open Trivia Database API** and provides instant feedback with score tracking.

---

## ✨ Features

- ✅ Interactive graphical interface using Tkinter
- ✅ Fetches random quiz questions from Open Trivia DB API
- ✅ True/False answer buttons
- ✅ Score tracking throughout the quiz
- ✅ Visual feedback for correct and incorrect answers
- ✅ Automatically disables buttons when the quiz ends
- ✅ Handles HTML entities in questions

---

## 📂 Project Structure

```
quizzler-app/
│
├── main.py               # Entry point
├── data.py               # Fetches quiz data from API
├── question_model.py     # Question class
├── quiz_brain.py         # Quiz logic and scoring
├── ui.py                 # Tkinter GUI
│
└── images/
    ├── true.png
    └── false.png
```

---

## 🛠 Technologies Used

- Python 3
- Tkinter
- Requests
- Open Trivia Database API

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/shriabhishek251/quizzler-app.git
cd quizzler-app
```

### 2. Install dependencies

```bash
pip install requests
```

### 3. Run the application

```bash
python main.py
```

---

## 🎮 How It Works

1. The application requests 10 True/False questions from the Open Trivia Database API.
2. Questions are converted into `Question` objects.
3. `QuizBrain` manages question flow and scoring.
4. The Tkinter interface displays questions and answer buttons.
5. Correct answers increase the score and provide green feedback.
6. Incorrect answers provide red feedback.
7. When all questions are completed, the quiz ends and buttons are disabled.

---

## 📸 Screenshots

### Quiz Interface

- Question displayed on canvas
- True and False buttons
- Live score tracking

---

## 🔗 API Used

Open Trivia Database

https://opentdb.com/

---

## 🚀 Future Improvements

- Add difficulty levels (Easy, Medium, Hard)
- Add category selection
- Show final score popup
- Add timer for each question
- Save high scores locally
- Support multiple-choice questions
- Add dark mode

---

## 📚 Concepts Practiced

- Object-Oriented Programming (OOP)
- Classes and Objects
- Tkinter GUI Development
- API Requests with `requests`
- JSON Handling
- Event-driven Programming
- Module Separation
- Exception Handling
- Working with Images in Tkinter

---

## Author

Abhishek Kumar

Computer Science Engineering (Data Science)

Python | Data Science | Machine Learning
# 📚 Smart Study Planner

A full-stack web application built with **Flask**, **SQLite3**, **Bootstrap**, and **Vanilla JS** to help students plan their study sessions intelligently.

---

## 🚀 Features

- 🔐 User Authentication (Register / Login / Logout)
- 📘 Subject Management (Add / Delete with Exam Date)
- ✅ Task / Topic Management (Add / Complete / Delete per Subject)
- 🧠 Smart Study Planner (Auto-generate day-wise study schedule)
- 📊 Dashboard (Progress tracking, completion %, today's tasks)

---

## 🗂️ Project Structure

```
project/
│── app.py
│── database.db
│── requirements.txt
│── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   ├── add_subject.html
│   ├── add_task.html
│   └── study_plan.html
├── static/
│   ├── css/style.css
│   └── js/script.js
├── models/
│   └── db_setup.py
└── routes/
    ├── auth.py
    ├── subject.py
    ├── task.py
    └── planner.py
```

---

## ⚙️ Setup & Run

### 1. Create a Virtual Environment (Recommended)
```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application
```bash
python app.py
```

### 4. Open in Browser
```
http://127.0.0.1:5000
```

---

## 🗄️ Database

SQLite3 is used as the local database (`database.db`). Tables are auto-created on first run.

### Tables:
| Table | Description |
|-------|-------------|
| `users` | Stores registered user info |
| `subjects` | Subjects with exam dates per user |
| `tasks` | Topics/tasks linked to subjects |
| `study_plan` | Auto-generated day-wise study plan |

---

## 🖥️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 5 |
| Database | SQLite3 |
| Auth | Flask Sessions + Werkzeug Password Hashing |

---

## 📸 Pages

1. **Landing Page** – Welcome screen with Login/Register buttons
2. **Register** – Create a new account
3. **Login** – Sign into your account
4. **Dashboard** – Stats overview and today's tasks
5. **Add Subject** – Add a subject with exam date
6. **Add Task** – Add topics under a subject
7. **Study Plan** – View auto-generated day-wise plan

---

*Built with ❤️ – Smart Study Planner*

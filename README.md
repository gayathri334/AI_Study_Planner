
# 🎓 AI Study Planner

An intelligent, AI-powered study planning application designed to help students organize their academic activities, manage study schedules, track progress, and improve learning productivity.

## 🚀 Overview

AI Study Planner is a smart web application that generates personalized study schedules based on students' subjects, syllabus, available study hours, and academic goals.

It uses AI to analyze uploaded syllabuses, recommend study plans, and automatically adjust schedules when students miss their planned sessions.

## ✨ Key Features

- **AI-Powered Study Planning:** Generate personalized study schedules.
- **Syllabus Analysis:** Upload PDF syllabuses and extract topics automatically.
- **Smart Scheduling:** Organize subjects based on priorities and deadlines.
- **Automatic Rescheduling:** Replan missed study sessions intelligently.
- **Progress Tracking:** Monitor completed and pending topics.
- **Calendar Integration:** View daily and weekly study schedules.
- **Pomodoro Timer:** Improve concentration using focused study sessions.
- **User Authentication:** Secure registration and login using JWT.
- **Dashboard:** View study statistics and learning progress.

## 🛠️ Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### AI Integration
- OpenAI API / Google Gemini API

### Authentication & Security
- JSON Web Token (JWT)
- bcrypt.js

### Additional Tools
- Git & GitHub
- Postman
- VS Code

## 📂 Project Structure

```text
AI-Study-Planner/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── context/
│       ├── hooks/
│       ├── assets/
│       └── App.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── server.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Study-Planner.git
```

### 2. Navigate to the Project

```bash
cd AI-Study-Planner
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Install Backend Dependencies

```bash
cd ../server
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
AI_API_KEY=your_ai_api_key
```

### 6. Run the Backend

```bash
cd server
npm run dev
```

### 7. Run the Frontend

Open another terminal:

```bash
cd client
npm run dev
```

## 🔄 Application Workflow

1. Students register and log in.
2. Upload their academic syllabus.
3. AI analyzes and extracts subjects and topics.
4. Students enter their available study hours.
5. The system generates a personalized study timetable.
6. Students complete study sessions and track progress.
7. AI automatically adjusts the timetable when sessions are missed.

## 🔐 Security Features

- JWT-based authentication.
- Password hashing using bcrypt.
- Protected API routes.
- Environment-based API key management.
- Input validation and error handling.

## 🎯 Project Objectives

- Simplify academic schedule management.
- Provide personalized learning plans.
- Improve student productivity.
- Reduce manual timetable preparation.
- Encourage consistent study habits.
- Support adaptive learning through AI.

## 🔮 Future Enhancements

- AI-generated quizzes and assessments.
- Smart exam preparation mode.
- Performance-based study recommendations.
- Push notifications and reminders.
- Mobile application integration.
- Voice-based AI study assistant.

## 👩‍💻 Developer

**M. Gayathri**

Final-Year B.E. Computer Science and Engineering

Al-Ameen Engineering College

## 📜 License

This project is developed for academic and educational purposes.

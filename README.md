# StudyMate – Smart Study Planner 📚

StudyMate is a full-stack MERN application designed to help students organise their academic activities, manage tasks, create personalised study plans and track productivity.

## ✨ Features

- **Authentication:** Secure user registration and login using JWT.
- **Task Management:** Create, update, delete and prioritise tasks.
- **Subject Management:** Organise subjects with custom categories and colours.
- **Timetable:** Manage weekly class schedules.
- **Automatic Study Planner:** Generate daily study plans based on priorities, deadlines and available time.
- **Pomodoro Timer:** Manage focus sessions and breaks.
- **Notes:** Create, edit, search and pin study notes.
- **Productivity Reports:** Track completed tasks and study time.
- **Reminders & Settings:** Manage study reminders and personal preferences.

## 🛠️ Tech Stack

| Frontend | Backend | Database |
|---|---|---|
| React.js | Node.js | MongoDB |
| JavaScript | Express.js | Mongoose |
| Vite | REST APIs | |
| Tailwind CSS | JWT Authentication | |

**Additional Tools:** Axios, React Router, bcryptjs, Git and GitHub.

## 📁 Project Structure

```text
StudyMate/
├── client/             # React frontend
│   └── src/
│       ├── api/
│       ├── components/
│       ├── context/
│       └── pages/
│
├── server/             # Node.js backend
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── server.js
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (Local or Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/StudyMate.git
cd StudyMate
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the `server` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=2d
CLIENT_ORIGIN=http://localhost:5173
```

Replace the MongoDB connection string and JWT secret with your own values.

Start the backend:

```bash
npm run dev
```

Backend runs at `http://localhost:5000`.

### 3. Frontend Setup

Open a **new terminal** from the project root:

```bash
cd client
npm install
npm run dev
```

Open the URL displayed in your terminal (usually `http://localhost:5173`).

### 4. Start Using StudyMate

1. Register a new account.
2. Log in to your account.
3. Add subjects and timetable entries.
4. Create tasks and configure study preferences.
5. Generate your daily study plan.
6. Track your productivity using the Pomodoro timer and Reports page.

## 🧪 Available Commands

**Frontend (`client`):**

```bash
npm run dev
npm run build
npm run lint
```

**Backend (`server`):**

```bash
npm run dev
npm start
npm test
```

## 🔐 Security

- JWT-based authentication.
- Password hashing using bcryptjs.
- Protected API routes.
- User-specific data access.
- Input sanitization.
- Helmet, CORS and rate limiting.


## 👩‍💻 Developer

Developed as a MERN Stack Project.

**StudyMate – Plan Smarter. Study Better. Stay Productive.**

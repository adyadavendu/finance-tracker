# 💰 FinTrack

FinTrack is a modern personal finance tracking web application built using the MERN stack with an additional Flask-based AI service.

The platform helps users manage expenses, monitor budgets, analyze spending habits, and visualize financial data through interactive dashboards and smart insights.

---

# 🚀 Features

- User Authentication (JWT)
- Expense & Income Tracking
- Budget Management
- Interactive Charts & Analytics
- OCR Receipt Scanner
- AI-Based Expense Insights
- Smart Category Detection
- Dark / Light Mode
- Responsive Modern UI

---

# 🛠️ Tech Stack

## Frontend
- React.js
- Tailwind CSS
- Chart.js
- Framer Motion

## Backend
- Node.js
- Express.js
- MongoDB
- JWT Authentication

## AI Service
- Python
- Flask
- Scikit-Learn

---

# 📂 Project Structure

```bash
FinTrack/
├── client/
├── server/
├── ml-service/
└── README.md
```

---

# ⚙️ Environment Variables

## Client

```env
VITE_API_URL=http://localhost:5000/api/v1
```

## Server

```env
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
REFRESH_TOKEN_SECRET=your_refresh_secret
ML_SERVICE_URL=http://localhost:5050
```

## ML Service

```env
ML_PORT=5050
MONGO_URI=your_mongodb_uri
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/adyadavendu/finance-tracker.git
```

---

## Backend Setup

```bash
cd server
npm install
npm run dev
```

---

## Frontend Setup

```bash
cd client
npm install
npm run dev
```

---

## ML Service Setup

```bash
cd ml-service

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python app.py
```

---

# 🌐 Local URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |
| ML Service | http://localhost:5050 |

---

# 📈 Future Improvements

- Investment Tracking
- Bank API Integration
- AI Financial Assistant
- Mobile App Support
- Multi-Currency Support

---

# 👨‍💻 Developer

Aditya Yadav

GitHub:
https://github.com/adyadavendu

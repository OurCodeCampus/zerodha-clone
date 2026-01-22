# Zerodha Clone (Kite Inspired Trading Platform)

A full-stack **Zerodha (Kite) inspired trading platform** built for learning and demonstrating real-world trading application workflows.  
This project focuses on **frontend dashboards, backend APIs, and core trading logic**.

---

## Features

### Authentication

- User Signup & Login
- JWT based authentication
- Secure password handling

### Dashboard

- Portfolio overview
- Holdings & positions
- Profit & Loss (P&L) calculation
- Interactive charts

### Orders & Trades

- Buy / Sell order simulation
- Order validation
- Trade history
- Portfolio updates

---

## Tech Stack

### Frontend

- React.js / Next.js
- CSS / Tailwind CSS
- Chart.js / Recharts
- Axios

### Backend

- Node.js
- Express.js
- REST APIs
- JWT Authentication

### Database

- MongoDB
- Mongoose ORM

---

## Project Architecture

```
Frontend (React / Next.js)
        |
Backend API (Node.js / Express)
        |
Services
├── Auth
├── Portfolio
├── Orders
└── Dashboard
        |
Database (MongoDB)
```

---

## Folder Structure

### Backend

```
backend/
├── controllers/
├── routes/
├── models/
├── middleware/
├── utils/
└── server.js
```

### Frontend

```
frontend/
├── components/
├── pages/
├── services/
├── hooks/
└── utils/
```

---

## API Endpoints (Sample)

| Method | Endpoint | Description |
|------|---------|------------|
| POST | /auth/register | Register user |
| POST | /auth/login | Login user |
| GET | /portfolio | Get user portfolio |
| POST | /orders/buy | Buy stock |
| POST | /orders/sell | Sell stock |
| GET | /trades | Trade history |

---

## Core Logic

- Portfolio P&L calculation
- Holdings update after trades
- Order validation
- Secure authentication flow

---

## How to Run Locally

### Clone Repository

```bash
git clone https://github.com/OurCodeCampus/zerodha-clone.git
```

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Future Enhancements

- Live stock price integration
- Real-time updates
- Advanced analytics
- AI-based stock insights

---

## Resume Highlight
>
> **Built a Zerodha-inspired full-stack trading platform with interactive dashboards and secure backend APIs.**

---

## Disclaimer

This project is created **only for educational purposes**.  
It does **not perform real trading** and is **not affiliated with Zerodha**.

---

## Author

**Suraj Kumar**

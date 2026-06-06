# 🚀 Online Advertisement Performance Tracker (MERN Stack)

A full-stack web application to track and analyze online advertisement campaigns using the **MERN stack (MongoDB, Express, React, Node.js)**.

---

## 📌 Features

* 🔐 User Authentication (Register/Login with JWT)
* 📢 Campaign Management (Add/Delete campaigns)
* 📊 Performance Tracking (Clicks, Impressions, Conversions)
* 📈 Auto Calculation of:

  * CTR (Click Through Rate)
  * ROI (Return on Investment)
* 📉 Interactive Charts (Bar Graph)
* 📱 Mobile-first responsive UI
* 💻 Clean and modern dashboard design

---

## 🧱 Tech Stack

### Frontend:

* React.js
* Axios
* Chart.js
* React Router DOM

### Backend:

* Node.js
* Express.js
* MongoDB (Mongoose)
* JWT Authentication
* bcrypt.js

---

## 📂 Project Structure

```
project/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── api/
│   │   └── App.js
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/your-username/ad-tracker.git
cd ad-tracker
```

---

### 2️⃣ Setup Backend

```
cd backend
npm install
```

Create a `.env` file:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/adtracker
JWT_SECRET=your_secret_key
```

Run backend:

```
npm run dev
```

---

### 3️⃣ Setup Frontend

```
cd frontend
npm install
npm start
```

---

## 🌐 API Endpoints

### 🔐 Auth

* POST `/api/auth/register`
* POST `/api/auth/login`

### 📢 Campaign

* GET `/api/campaigns`
* POST `/api/campaigns/add`
* DELETE `/api/campaigns/:id`

---

## 📊 Calculations Used

**CTR (Click Through Rate)**

```
CTR = (Clicks / Impressions) × 100
```

**ROI (Return on Investment)**

```
ROI = ((Revenue - Budget) / Budget) × 100
```

---

## 🚀 Deployment

* Frontend: Vercel
* Backend: Render / Railway
* Database: MongoDB Atlas

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📄 License

This project is for educational purposes.

---

## 👨‍💻 Author

Developed by **Himani Chandrakar**

---

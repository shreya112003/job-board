# 🚀 Career Hub – Job Board Platform (MERN)

Career Hub is a full-stack **Job Board Platform** built using the **MERN stack**.  
It connects **students** looking for opportunities with **recruiters** who want to post and manage job listings.

---

## 📌 Features

### 👨‍🎓 For Students
- Create an account and log in securely
- Explore all available job listings
- Apply to jobs directly
- Manage profile and application status

### 🧑‍💼 For Recruiters
- Register as a recruiter
- Post new job openings
- Manage/edit/delete job posts
- Review applications (optional extension)

### 🔐 Authentication
- Secure login/signup using **JWT Authentication**
- Role-based access: *Student* & *Recruiter*
- Cookies-based session handling

---

## 🛠️ Tech Stack

### **Frontend**
- React (Vite)
- Tailwind CSS / CSS
- Axios
- React Router

### **Backend**
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Cookies & CORS enabled

---

## 📂 Project Structure
---

## ⚙️ Installation & Setup

### 🖥️ Clone Repo
```bash
git clone <your-repo-url>
cd CareerHub

cd server
npm install

PORT=8000
MONGO_URI=your_mongodb_url
JWT_SECRET=your_secret
FRONTEND_URL=http://localhost:5173

npm start

cd client
npm install

VITE_BACKEND_URL=http://localhost:8000/api/v1

npm run dev

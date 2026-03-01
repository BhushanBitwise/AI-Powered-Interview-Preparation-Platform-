# 🚀 AI-Powered Interview Preparation Platform  
### Enterprise-Grade MERN + AI Interview Intelligence System  

An advanced full-stack application that analyzes Job Descriptions and Candidate Profiles to generate structured, AI-powered interview preparation strategies.

---

## 🧠 Project Overview

This platform accepts:

- 📄 Job Description  
- 📄 Resume (PDF Upload) OR Self Description  

And generates:

- 🎯 Match Score  
- 💻 Deep Technical Questions (with interviewer intention + structured answer guidance)  
- 🧠 Behavioral Questions  
- 📉 Skill Gap Analysis  
- 📅 7-Day Personalized Preparation Roadmap  
- 📄 AI-Generated ATS-Friendly Resume PDF  

This project demonstrates production-ready backend architecture, secure authentication, AI integration with schema validation, and scalable database design.

---

## 🏗 High-Level System Architecture

Frontend (React + Vite)  
↓  
Secure API Calls (Axios + HTTP-only Cookies)  
↓  
Node.js + Express Backend  
↓  
JWT Authentication Middleware + Token Blacklist  
↓  
AI Service Layer (Google GenAI)  
↓  
Structured Output Validation (Zod)  
↓  
MongoDB (Mongoose ODM)  
↓  
Puppeteer (Resume PDF Rendering Engine)

---

## 💻 Tech Stack

### 🔹 Backend

- Node.js  
- Express 5  
- MongoDB + Mongoose  
- JSON Web Token (JWT)  
- bcryptjs  
- cookie-parser  
- cors  
- multer  
- pdf-parse  
- puppeteer  
- @google/genai  
- zod  
- zod-to-json-schema  

### 🔹 Frontend

- React 19  
- React Router 7  
- Axios  
- Sass  
- Vite  
- ESLint  

---

## 🔐 Authentication & Security Design

The system uses secure JWT-based authentication with token invalidation.

### Flow:

1. User registers → Password hashed using bcrypt  
2. Login → JWT generated  
3. JWT stored in HTTP-only cookie  
4. Auth middleware verifies token  
5. Logout → Token stored in blacklist collection  
6. Blacklisted tokens rejected  

### Security Features:

- HTTP-only cookies  
- CORS with credentials  
- Protected routes  
- Password hashing  
- Token blacklist  
- Structured validation  

---

## 🧠 AI Engineering Approach

Instead of using raw AI output, the system enforces structured JSON responses.

### Why?

- Prevent malformed responses  
- Ensure schema validation  
- Maintain database integrity  
- Production reliability  

### Implemented Using:

- Zod schemas  
- zod-to-json-schema  
- Structured prompt engineering  

AI generates:

- matchScore  
- technicalQuestions  
- behavioralQuestions  
- skillGaps  
- preparationPlan  

All validated before saving to MongoDB.

---

## 📂 Database Design

### users Collection

- username  
- email  
- hashed password  

### blacklisttokens Collection

- invalidated JWT tokens  

### interviewreports Collection

```json
{
  "jobDescription": "...",
  "resume": "...",
  "selfDescription": "...",
  "matchScore": 95,
  "technicalQuestions": [
    {
      "question": "...",
      "intention": "...",
      "answer": "..."
    }
  ],
  "behavioralQuestions": [],
  "skillGaps": [],
  "preparationPlan": [],
  "user": "ObjectId",
  "title": "Full Stack Developer (MERN & AI Integration)",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

## 📄 Resume Generation Engine

1. Resume uploaded  
2. Text extracted using pdf-parse  
3. AI structures resume content  
4. Backend renders dynamic HTML  
5. Puppeteer converts HTML → Professional PDF  
6. User downloads generated resume  

Demonstrates:

- Server-side rendering  
- Headless browser automation  
- Document generation pipeline  

---

## 📊 Key Features

### Authentication
- Register  
- Login  
- Logout  
- Protected routes  

### Dashboard
- Recent Interview Reports  
- Match Score Preview  
- Skill Gap Overview  

### Interview Detail Page
- Technical Questions  
- Behavioral Questions  
- Preparation Roadmap  
- Resume Download  

---


#  Screenshots

## Page 1

![Page 1](./assets/h1.png)

---

## Page 2

![Page 2](./assets/hh2.png)

---
## Page 3

![Page 3](./assets/h3.png)

---
## Page 4

![Page 4](./assets/h4.png)

---
## Page 5

![Page 5](./assets/h5.png)

---
## Page 6

![Page 6](./assets/h6.png)

---
## Page 7

![Page 7](./assets/h7.png)

---
## Page 8

![Page 8](./assets/h8.png)

---
## Page 9

![Page 9](./assets/h9.png)

---
## Page 10

![Page 10](./assets/foo.png)

---



## 🛡 Production Readiness

✔ Structured AI validation  
✔ Secure JWT auth  
✔ Token invalidation  
✔ Modular architecture  
✔ Clean separation of concerns  
✔ Scalable MongoDB schema  
✔ Resume automation pipeline  

---


## 👨‍💻 Author

Bhushan Gadekar  
Full Stack Developer (MERN + AI Integration)

---

## 🎯 Why This Project Matters

This is not a basic CRUD app.

It demonstrates:

- AI integration in production workflow  
- Secure authentication architecture  
- Schema-driven AI validation  
- Resume automation system  
- Full-stack engineering maturity  

---

⭐ If you found this project useful, consider giving it a star.
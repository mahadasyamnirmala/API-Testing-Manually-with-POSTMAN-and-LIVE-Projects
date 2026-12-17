# 🚀 RESTful Booker API Automation | Portfolio Project

![Postman](https://img.shields.io/badge/Postman-API-orange?style=for-the-badge&logo=postman)
![Newman](https://img.shields.io/badge/Newman-CLI-green?style=for-the-badge)
![Allure](https://img.shields.io/badge/Allure-Reports-blue?style=for-the-badge)
![CI](https://img.shields.io/badge/CI-CD%20Ready-success?style=for-the-badge)

---

## 👩‍💻 About This Project
A **production-ready API automation framework** built using Postman & Newman.

Designed to demonstrate:
- Real-world **API testing skills**
- Strong **automation + reporting**
- **Scalable test design patterns**

---

## 🎥 Demo (Execution Flow)

> 💡 Add a GIF here for best impact

![Demo](images/demo.gif)

---

## 🧠 System Design (High-Level)

```
        ┌──────────────┐
        │  Postman     │
        │ Collection   │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │ JS Test      │
        │ Scripts      │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │ Newman CLI   │
        └──────┬───────┘
        ┌──────┴──────────────┐
        ▼                     ▼
 HTML Report          Allure Report
```

---

## 📸 Screenshots

### 🔹 Postman Collection
![Postman](images/before_execution.png)

### 🔹 CLI Execution
![CLI](images/during_execution.png)

### 🔹 HTML Report
![Report](images/after_execution.png)

---

## ⚙️ Features

### 🔥 Core
- API Automation (CRUD)
- Assertions using JavaScript
- Schema Validation

### 🔗 Advanced
- API Chaining (E2E)
- Dynamic Variables
- Data Driven Testing

### 📊 Reporting
- HTML Reports
- Allure Reports

### 🔐 Security
- OAuth 2.0
- Bearer Token
- Basic Auth

---

## 🚀 Run Locally

```bash
npm install -g newman
newman run collection.json
```

---

## 🔄 CI/CD Pipeline

```yaml
name: API Automation

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install -g newman
      - run: newman run collection.json
```

---

## 📈 Results Snapshot
- ✔ Requests Covered: 19+
- ✔ Assertions: 30+
- ✔ E2E Flow: Covered
- ✔ Automation: 100%

---

## 🎯 Why This Project Matters
This project demonstrates:
- Real-world **QA automation skills**
- Strong understanding of **API testing lifecycle**
- Ability to build **scalable frameworks**

---

## 👩‍💻 Author
**Nirmala M**

---

## ⭐ Support
If this helped you, please ⭐ the repository!


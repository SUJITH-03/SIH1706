# SIH1706
# 🤖 AI Employee Assistant Chatbot

## 📌 Project Overview

The **AI Employee Assistant Chatbot** is a Deep Learning and Natural Language Processing (NLP) based chatbot designed to assist employees of a large public sector organization. The chatbot helps employees quickly access information related to **HR policies, IT support, company events, and other organizational queries**.

The system also supports **document processing**, enabling employees to upload documents and automatically extract useful information such as summaries and keywords.

This project demonstrates the integration of **AI, NLP, document analysis, and secure authentication** in a scalable chatbot architecture.

---

# 🚀 Features

## 1️⃣ Intelligent Chatbot

The chatbot can answer employee queries related to:

* HR Policies
* IT Support
* Company Events
* General organizational information

Example:

**Employee:**
What is the leave policy?

**Chatbot:**
Employees are entitled to 12 casual leaves and 10 sick leaves per year.

---

## 2️⃣ Document Processing

Employees can upload documents (8–10 pages) and the chatbot can:

* Extract text from the document
* Generate a short summary
* Extract important keywords

Example Output:

**Summary:**
This document explains company leave policies, working hours, employee conduct rules, and benefits.

**Keywords:**
Leave Policy, Work Hours, Employee Conduct, Benefits

---

## 3️⃣ Multi-User Support

The chatbot architecture supports **multiple users simultaneously (minimum 5 users)**.

This is achieved using:

* FastAPI backend
* Asynchronous request handling
* Efficient NLP processing

---

## 4️⃣ Secure Login with 2FA

To improve security, the chatbot includes **Two-Factor Authentication (2FA)**.

Authentication process:

1. User enters **Email ID**
2. System sends **OTP to email**
3. User enters OTP
4. Access granted to chatbot

---

## 5️⃣ Fast Response Time

The system is optimized to ensure that **chatbot responses are generated within 5 seconds** for normal queries.

---

# 🧠 Technologies Used

## Frontend

* HTML
* CSS
* JavaScript

## Backend

* Python
* FastAPI / Flask

## Artificial Intelligence & NLP

* HuggingFace Transformers
* spaCy
* NLTK

## Document Processing

* PyPDF2
* Text Summarization Models

## Authentication

* Email OTP (2FA)

---

# 🏗 System Architecture

User
↓
Web Interface
↓
Backend API (FastAPI / Flask)
↓
NLP Chatbot Engine
↓
Knowledge Base (HR / IT Data)

For document processing:

User Upload → Document Processor → Text Extraction → Summary / Keywords

---

# 📂 Project Structure

AI-Employee-Assistant-Chatbot

backend
• app.py
• chatbot.py
• document_processor.py
• auth.py

data
• hr_policy.json
• it_support.json

documents
• sample_hr_policy.pdf

frontend
• index.html

requirements.txt
README.md

---

# ⚙️ Installation

## 1. Clone the Repository

git clone https://github.com/yourusername/AI-Employee-Assistant-Chatbot.git

## 2. Navigate to Project Folder

cd AI-Employee-Assistant-Chatbot

## 3. Install Required Libraries

pip install -r requirements.txt

## 4. Run the Backend Server

python backend/app.py

or

uvicorn backend.app:app --reload

---

# 💬 Example Queries

User:
What is the leave policy?

Chatbot:
Employees get 12 casual leaves and 10 sick leaves per year.

---

User:
How do I reset my password?

Chatbot:
You can reset your password through the IT support portal.

---

User:
When is the annual company event?

Chatbot:
The annual company event is conducted every December.



# 📊 Scalability

The chatbot is designed to support multiple users by using:

* FastAPI asynchronous processing
* Efficient NLP models
* Optimized backend architecture

Minimum supported concurrent users: **5**

---

# 🔐 Security

Security features implemented:

* Email based login
* OTP verification (2FA)
* User authentication system

---

# 🔮 Future Improvements

Possible future enhancements include:

* Voice-enabled chatbot
* Multi-language support
* Integration with company databases
* AI-powered document understanding
* Mobile application

---

# 👨‍💻 Contributor

**Sujith A**

B.Tech – Artificial Intelligence and Data Science
Saveetha Engineering College

Skills:

* Python
* Java
* C
* Full Stack Development

Email: [sujithsundhar8489@gmail.com](mailto:sujithsundhar8489@gmail.com)

---


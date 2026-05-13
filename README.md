# uiuBOT

A trimester project chatbot system built for students of **United International University (UIU)**. uiuBOT is designed to provide academic assistance and campus-related information using a chatbot interface powered by a Retrieval-Augmented Generation (RAG) approach.

---

## Overview

uiuBOT is an AI-assisted chatbot developed as a course/trimester project. The goal of the system is to help UIU students quickly access useful information through natural language queries.

It can be used for:

* Academic and course-related questions
* General university information and FAQs
* Student support queries
* Basic AI-powered conversational assistance

---

## Project Structure

The repository is organized into multiple components:

```bash
uiuBOT/
│
├── client/        # Frontend (user interface)
├── server/        # Backend API service
├── RAG_backend/   # Retrieval-Augmented Generation pipeline
└── README.md
```

---

## Key Idea (RAG System)

The system follows a simple RAG workflow:

1. User asks a question from the chatbot interface
2. Backend receives and processes the query
3. Relevant information is retrieved from a knowledge source
4. The response is generated using an AI language model
5. Final answer is returned to the user

---

## Features

* Chatbot-based user interface
* AI-assisted question answering
* Retrieval-Augmented Generation concept
* Modular architecture (frontend + backend + AI layer)
* Designed for university-specific use cases

---

## Technologies Used (General)

> Note: Exact libraries/frameworks may vary based on implementation.

* JavaScript (Frontend/Backend)
* Python (RAG/AI processing)
* Node.js / Express (API layer)
* LLM-based AI model integration

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/efaz221/uiuBOT.git
cd uiuBOT
```

---

## Running the Project

### Frontend

```bash
cd client
npm install
npm run dev
```

---

### Backend

```bash
cd server
npm install
npm start
```

---

### RAG Backend

```bash
cd RAG_backend
python -m venv venv
```

Activate environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run service:

```bash
python app.py
```

---

## Environment Variables

Create a `.env` file inside required backend directories.

Example:

```env
PORT=5000
API_KEY=your_api_key
```

(Add required variables depending on your implementation.)

---

## Learning Outcome (For Trimester Submission)

This project demonstrates:

* Full-stack application development
* API design and integration
* Basic AI system design using RAG
* Modular software architecture
* Practical implementation of NLP concepts

---

## Future Improvements

* User authentication system
* Chat history storage
* Improved UI/UX design
* Better knowledge base integration
* Mobile-friendly interface
* Fine-tuned AI responses for UIU context

---

## Contributing

This is primarily an academic project, but improvements can be made by:

1. Forking the repository
2. Creating a feature branch
3. Making improvements
4. Submitting a pull request

---

## License

This project is intended for academic use.

---

## Repository

[https://github.com/efaz221/uiuBOT](https://github.com/efaz221/uiuBOT)

---

## Author

Developed as a trimester project by : **Efaz221**

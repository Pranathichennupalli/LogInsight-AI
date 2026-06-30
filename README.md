# LogInsight AI

## Overview

LogInsight AI is an AI-powered web application that analyzes log files and helps developers quickly identify errors, warnings, and important events. Instead of manually reviewing large log files, users can upload logs and receive AI-generated summaries, issue detection, and troubleshooting suggestions.

## Features

- Upload log files for analysis
- AI-generated log summaries
- Detects errors, warnings, and critical issues
- Provides troubleshooting suggestions
- Stores and manages log history
- Simple and user-friendly interface

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- FastAPI

### Database
- Supabase

### AI Integration
- Groq API
- Large Language Model (LLM)

## Project Structure

```
LogInsight-AI/
│── frontend/
│── backend/
│── static/
│── templates/
│── uploads/
│── requirements.txt
│── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/LogInsight-AI.git
```

### 2. Navigate to the project directory

```bash
cd LogInsight-AI
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and add your credentials:

```env
GROQ_API_KEY=your_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
```

### 5. Run the application

```bash
uvicorn main:app --reload
```

or

```bash
python main.py
```

(Use the command that matches your project.)

## How It Works

1. Upload a log file.
2. The backend processes the uploaded file.
3. AI analyzes the log entries.
4. The system detects errors and warnings.
5. A summary and troubleshooting suggestions are generated.
6. Users can view previous analyses from the history.

## Future Enhancements

- Support multiple log formats
- Real-time log monitoring
- Dashboard with analytics
- User authentication
- Export reports as PDF
- Advanced filtering and search

## Screenshots

Add screenshots of:
- Home Page
- Upload Page
- Analysis Results
- Log History

## Author

**Pranathi Chennupalli**

---

If you found this project useful, consider giving it a ⭐ on GitHub.

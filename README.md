# AI Study Assistant

An AI-powered study assistant that converts images into structured notes, generates quizzes, and provides audio explanations.

---

## Live Demo

https://ai-studyassistant.streamlit.app/

---

## Features

- Convert uploaded images into structured academic notes  
- Generate quizzes based on extracted content (Easy, Medium, Hard)  
- Convert notes into audio using text-to-speech  
- Clean and interactive user interface  
- Supports multiple image inputs  

---

## Tech Stack

- Python  
- Streamlit  
- Google Generative AI  
- gTTS (Google Text-to-Speech)  

---

## Project Structure
```
├── app.py
├── api_calling.py
├── requirements.txt
└── README.md
```
---

## How It Works

1. User uploads one or more images  
2. Images are sent to the Gemini API  
3. The system:
   - Generates summarized notes  
   - Creates quiz questions based on difficulty  
   - Converts notes into audio  
4. Results are displayed in the Streamlit interface  

---

## Environment Variables

Create a `.env` file in the root directory and add:


GEMINI_API_KEY=your_api_key_here


---

## Run the App

streamlit run app.py

## Future Improvements

- Optimize API usage with fewer calls  
- Improve handling of low-quality images  
- Add user authentication and history  
- Enhance UI/UX  

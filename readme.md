# 👕 Retail T-shirt Database Q&A Chatbot

> **Conversational Database Search – Powered by Cohere LLM & Streamlit**

This project lets you ask natural language questions about a retail T-shirt database and get instant answers—in plain English! The app translates your questions into SQL, queries the database, and uses GenAI to explain results conversationally.

---

## 🚩 What is this project?
This is a full-stack GenAI solution built from scratch:
- Natural Language to SQL Q&A for a real (sample) database using the latest Cohere API
- AI-powered, human-friendly answers to any retail database query
- Modern, interactive web UI built with Streamlit
- Built with you, step-by-step, as a learning journey!

---

## 💻 Main Features

- **Ask anything** about brands, stock, discounts, or price in the T-shirt database.
- **Cohere LLM Integration:** Converts your questions to SQL and generates clear answers.
- **Live SQLite database:** Pre-populated with 100 unique T-shirts and discounts.
- **Modern UX:** Streamlit-powered web app with code and data previews.
- **100% reproducible:** Use from notebook or browser—no cloud required!

---

## 📦 Project Structure

| File/Folder         | Contents / Purpose                            |
|---------------------|-----------------------------------------------|
| `app.py`            | Streamlit web app – main interface & logic    |
| `AI_Training_Notebook.ipynb` | Jupyter notebook for DB setup/test       |
| `requirements.txt`  | Python dependencies                          |
| `.env`              | API keys & secrets (never pushed!)           |
| `Tshirts.db`        | Sample SQLite database (local, not committed) |

---

## 🚀 Quickstart

1. **Clone the Repo:**
    ```
    git clone https://github.com/Yuvraj-Singh-bot/Database-Q-A-Chatbot.git
    cd Database-Q-A-Chatbot
    ```

2. **Install a Virtual Environment (optional but recommended):**
    ```
    python -m venv venv
    # Windows:
    venv\Scripts\activate
    # Mac/Linux:
    source venv/bin/activate
    ```

3. **Install Requirements:**
    ```
    pip install -r requirements.txt
    ```

4. **Populate the Database:**
    - Run the Jupyter notebook or provided Python DB setup script to seed data.

5. **Add Your Cohere API Key:**
    - Create a file called `.env` and add:
      ```
      COHERE_API_KEY=your_key_here
      ```

6. **Launch the App:**
    ```
    streamlit run app.py
    ```

---

## 🧠 How Does it Work?

1. **User types a question:**  
   e.g., “Which brand has the most stock?”
2. **LLM generates SQL:**  
   Converts question & schema context to SQL via Cohere.
3. **Run the SQL:**  
   Executes query in SQLite, fetches result.
4. **Humanized Answer:**  
   Sends result to LLM for a friendly, plain-English response.

---

---

## 📝 Credits

Developed by [Yuvraj Singh](https://github.com/Yuvraj-Singh-bot)  
Prompt engineering, backend, and LLM pipeline by [Comet Assistant](https://perplexity.ai/)  

Special thanks to [codebasics](https://github.com/codebasics/langchain) for project inspiration!

---

## 🛡️ License

MIT License – free for personal & educational use.

---

## 🙋 FAQ

**Q: What database is used?**  
A: SQLite (fully local, easy to modify or export).

**Q: Can I use another LLM (OpenAI, Google)?**  
A: Yes! Just update the API integration function in `app.py`.

**Q: How to avoid uploading `.db`, `.env`, or `.venv`?**  
A: See the included `.gitignore`.

---

Feel free to fork, extend, or deploy this project for your own organization!

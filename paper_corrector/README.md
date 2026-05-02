# 🎓 GradeAI — Smart Paper Corrector

AI-powered app that reads **handwritten student answer sheets** and grades them against your answer key.

> ✅ **100% FREE** — Powered by Google Gemini (1,500 free requests/day, no credit card needed)

---

## 📁 Project Structure

```
paper_corrector/
├── app.py                  ← Flask backend (Python)
├── requirements.txt        ← Python dependencies
├── .env.example            ← Copy to .env and add your key
├── README.md               ← This file
└── templates/
    └── index.html          ← Frontend UI
```

---

## ⚙️ Setup in VS Code (Recommended)

### Step 1 — Open in VS Code
```
File → Open Folder → select the paper_corrector folder
```

### Step 2 — Create a Virtual Environment
Open the **VS Code Terminal** (`Ctrl + backtick`) and run:

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4 — Get Your FREE Gemini API Key
1. Go to 👉 **https://aistudio.google.com/apikey**
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Copy the key

### Step 5 — Set Your API Key

**Windows (Command Prompt):**
```bash
set GEMINI_API_KEY=paste_your_key_here
```

**Mac / Linux:**
```bash
export GEMINI_API_KEY=paste_your_key_here
```

> ⚠️ Never paste your API key directly in the code or share it with anyone!

### Step 6 — Run the App
```bash
python app.py
```

### Step 7 — Open in Browser
Go to: **http://localhost:5000**

---

## 🚀 How to Use

1. Enter the **subject** (e.g., "Science - Chapter 5 Test")
2. Enter **total marks** (e.g., 20)
3. Write your **answer key** with correct answers per question
4. **Upload a photo** of the student's handwritten paper
5. Click **"Correct This Paper"**
6. Get instant grades, feedback, and corrections!

---

## 📸 Photo Tips for Best Results

- Use good lighting (avoid shadows)
- Keep paper flat on a desk
- Take photo from directly above
- Make sure all text is visible and in focus
- Works with messy handwriting!

---

## ❓ Troubleshooting

**"API key not configured"** → Make sure you set `GEMINI_API_KEY` in your terminal before running

**"Module not found"** → Run `pip install -r requirements.txt` with venv activated

**Slow response** → Normal — AI needs 10–20 seconds to read handwriting

**Port already in use** → Change port in `app.py`: `app.run(port=5001)`

# 🔐 End-to-End Environment Setup Guide for Tathya Fact-Checking System

Welcome to the **Tathya Fact-Checking System** environment setup guide! This document provides complete, step-by-step instructions for creating and configuring your `.env` environment file.

---

## ⚠️ Important Security Notice

> [!CAUTION]
> **NEVER commit your `.env` file or API keys to GitHub or any public repository!**
> The `.env` file contains secret API keys that grant access to paid or rate-limited cloud services. 
> This repository includes a `.gitignore` rule that automatically excludes `.env` files from version control.

---

## 🚀 Quickstart: Creating your `.env` File

Follow these steps to create your `.env` file from the provided template:

### 1. Copy the Template
Run the command corresponding to your operating system in the project root directory:

- **Linux / macOS**:
  ```bash
  cp .env.example .env
  ```
- **Windows (Command Prompt / PowerShell)**:
  ```powershell
  Copy-Item .env.example .env
  ```

### 2. Edit `.env`
Open `.env` in your preferred editor (VS Code, Notepad, Vim, etc.) and replace the placeholder text with your actual API keys.

---

## 📋 Complete Environment Variables Reference

| Variable Name | Required? | Service / Purpose | Default / Recommended Value |
| :--- | :---: | :--- | :--- |
| `GROQ_API_KEY` | **Yes** | Primary LLM Reasoning Engine (Groq) | `gsk_...` |
| `GROQ_MODEL` | **Yes** | Groq Model ID | `llama-3.1-8b-instant` |
| `GROQ_PARSER_MODEL` | **Yes** | Fast parsing model | `llama-3.1-8b-instant` |
| `GEMINI_API_KEY` | **Yes** | Google Search & Grounding Tool | `AIzaSy...` or preview token |
| `GEMINI_MODEL` | **Yes** | Gemini Model ID | `gemini-2.5-flash-preview-04-17` |
| `TAVILY_API_KEY2` / `TAVILY_API_KEY` | **Yes** | Web Search & Evidence Gathering | `tvly-...` |
| `NEWS_API_KEY` | **Yes** | Recent News & Media Query Tool | 32-character key from NewsAPI |
| `HIGH_CONFIDENCE_THRESHOLD` | Optional | Verdict confidence cutoff | `0.8` |
| `MEDIUM_CONFIDENCE_THRESHOLD` | Optional | Verdict confidence cutoff | `0.5` |
| `LOW_CONFIDENCE_THRESHOLD` | Optional | Verdict confidence cutoff | `0.3` |
| `AZURE_OPENAI_API_KEY_O3_mini` | Optional | Azure OpenAI deployment key | *(Optional alternate LLM provider)* |
| `AZURE_OPENAI_ENDPOINT_O3_mini` | Optional | Azure OpenAI resource endpoint | `https://your-resource.openai.azure.com/` |

---

## 🔑 Step-by-Step Guide to Obtaining API Keys

### 1. Groq API Key (`GROQ_API_KEY`)
Groq delivers ultra-fast LLM inference powering Tathya's primary reasoning engine.

1. Navigate to the **Groq Console**: [https://console.groq.com/keys](https://console.groq.com/keys)
2. Sign in or create a free Groq account.
3. Click **Create API Key**.
4. Give your key a descriptive name (e.g., `Tathya-Fact-Checker`).
5. Copy the generated key (it begins with `gsk_`).
6. Paste it into `.env`:
   ```ini
   GROQ_API_KEY=gsk_your_actual_groq_api_key_here
   ```

---

### 2. Google Gemini API Key (`GEMINI_API_KEY`)
Google Gemini powers AI search grounding and general query processing.

1. Open **Google AI Studio**: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account.
3. Click **Get API Key** / **Create API Key in new project**.
4. Copy the generated API key.
5. Paste it into `.env`:
   ```ini
   GEMINI_API_KEY=your_actual_gemini_api_key_here
   ```

---

### 3. Tavily Web Search Key (`TAVILY_API_KEY2` or `TAVILY_API_KEY`)
Tavily is an AI-optimized search engine that returns high-credibility web evidence.

1. Go to **Tavily AI**: [https://tavily.com/](https://tavily.com/)
2. Register for a free developer account.
3. On your account dashboard, locate your **API Key** (starts with `tvly-`).
4. Copy the key and paste it into `.env`:
   ```ini
   TAVILY_API_KEY2=tvly-your_actual_tavily_api_key_here
   ```

---

### 4. NewsAPI Key (`NEWS_API_KEY`)
NewsAPI searches current headlines and news articles across thousands of global publishers.

1. Visit **NewsAPI Registration**: [https://newsapi.org/register](https://newsapi.org/register)
2. Complete the free developer registration form.
3. Check your email or copy your API key directly from your NewsAPI dashboard.
4. Paste it into `.env`:
   ```ini
   NEWS_API_KEY=your_actual_32_character_news_api_key
   ```

---

### 5. Azure OpenAI Keys (Optional Alternative LLM)
If you prefer to run the system with Azure OpenAI models (such as `o3-mini` or `gpt-4o-mini`):

1. Access your **Azure Portal**: [https://portal.azure.com/](https://portal.azure.com/)
2. Navigate to your **Azure OpenAI Service** resource.
3. Under **Keys and Endpoint**, copy your endpoint URL and API Key.
4. Under **Deployments**, copy your deployment names.
5. Populate the Azure OpenAI variables in `.env`:
   ```ini
   AZURE_OPENAI_API_KEY_O3_mini=your_azure_key
   AZURE_OPENAI_ENDPOINT_O3_mini=https://your-resource.openai.azure.com/
   AZURE_OPENAI_API_VERSION_O3_mini=2024-12-01-preview
   AZURE_OPENAI_CHAT_DEPLOYMENT_NAME_O3_mini=o3-mini
   ```

---

## 📁 Where to Place Your `.env` File

Place your `.env` file in the **root directory** of the project:

```text
Tathya-Fact-Checking-System/
├── .env                       <-- Place your configured .env file here
├── .env.example
├── ENV_SETUP_GUIDE.md
├── app.py
├── requirements.txt
└── fact_check_system/
    ├── .env                   <-- (Optional copy if running submodules directly)
    ├── .env.example
    └── config.py
```

---

## 🧪 Verifying Your Environment Setup

To verify that your `.env` file is recognized and loaded correctly by Python:

1. Run the test script or interactive Python shell:
   ```bash
   python -c "from dotenv import load_dotenv; import os; load_dotenv(); print('Groq Key Loaded:', bool(os.getenv('GROQ_API_KEY'))); print('Gemini Key Loaded:', bool(os.getenv('GEMINI_API_KEY')))"
   ```
2. If both print `True`, your environment variables are configured correctly!

---

## ❓ Troubleshooting & FAQs

### Q1: I get an `APIKeyError` or `AuthenticationError` when running `app.py`.
- **Solution**: Ensure your `.env` file is named exactly `.env` (not `.env.txt` or `env.txt`). Verify that there are no quotes or trailing spaces around your API keys.

### Q2: Why is `.env` not appearing in `git status`?
- **Solution**: That is intentional! `.gitignore` prevents `.env` from being committed to protect your secret credentials.

### Q3: Can I run Tathya with only some API keys?
- **Solution**: For full agentic multi-source evidence collection, `GROQ_API_KEY`, `GEMINI_API_KEY`, `TAVILY_API_KEY2`, and `NEWS_API_KEY` are recommended. If a tool key is omitted, fallback search tools (like DuckDuckGo) will attempt to fulfill queries.

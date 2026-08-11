<div align="center">
  <h1>🚀 CiteReady</h1>
  <p><b>Enterprise AI Search Visibility & Semantic Scorer</b></p>
  <p><i>Traditional SEO is dead. Optimize your content for ChatGPT, Perplexity, and Google AI Overviews.</i></p>
  
  <p>
    <a href="https://github.com/kim40404/CiteReady/stargazers"><img src="https://img.shields.io/github/stars/kim40404/CiteReady?style=for-the-badge&color=yellow" alt="Stars"></a>
    <a href="https://github.com/kim40404/CiteReady/network/members"><img src="https://img.shields.io/github/forks/kim40404/CiteReady?style=for-the-badge&color=blue" alt="Forks"></a>
    <a href="https://github.com/kim40404/CiteReady/issues"><img src="https://img.shields.io/github/issues/kim40404/CiteReady?style=for-the-badge&color=red" alt="Issues"></a>
    <img src="https://img.shields.io/badge/FastAPI-Next.js-black?style=for-the-badge&logo=next.js" alt="Tech Stack">
    <img src="https://img.shields.io/badge/Ollama-Llama_3.1-purple?style=for-the-badge" alt="AI Engine">
  </p>
</div>

---

## 🛑 The Problem: Traditional SEO is Losing Ground
Internet users are bypassing traditional search engines. Instead of scrolling through Google links, they ask **ChatGPT, Perplexity, and AI Overviews** for direct answers. If your website isn't cited by these AIs, you lose traffic.

## 🌟 The Solution: CiteReady (GEO Auditor)
**CiteReady** is a B2B SaaS application designed to score **Generative Engine Optimization (GEO)**. It acts as an intelligent auditor that reads your website's content exactly like an AI would. 

Its primary goal is simple: **Tell you exactly what to fix so your content gets cited and used as a primary reference source by AI Search Engines.**

---

## ✨ Why You Need CiteReady
- 🔎 **Technical SEO Scoring:** Analyzes HTML structure (H1, Meta Tags, Schema JSON-LD) to ensure search engines can easily crawl and index the content.
- 🧠 **AI Semantic Analysis:** Utilizes **Llama 3.1 (Local via Ollama)** to read the content and evaluate 3 core pillars:
   - *Authority* (Expert Credibility)
   - *Fact Density* (Richness of Data & Facts)
   - *Clarity* (Directness of the Answer)
- 🎯 **Priority Fixes & AI Insights:** Generates an instant "Report Card" filled with constructive feedback and actionable steps writers must take to improve their GEO score.
- 🎨 **Modern Solid UI:** A highly performant, clean, and accessibility-focused dashboard featuring a High-Contrast Dark Mode.

---

## 🛠️ Technology Stack (Enterprise Two-Tier Architecture)

### ⚙️ Backend (Python)
- **FastAPI**: High-Performance REST API
- **SQLAlchemy + SQLite**: Audit Trail Database
- **LiteLLM + Tenacity**: Resilient LLM connection with timeout safety

### 🖥️ Frontend (TypeScript)
- **Next.js 15**: App Router
- **Tailwind CSS v4 + shadcn/ui**: Modern UI Design System
- **Recharts**: Data Score Visualization

### 🤖 AI Engine (100% Local & Private)
- **Ollama**: Running the **Llama 3.1** model locally without external API costs ($0 Cost).

---

## 🚀 Quick Start: Run Locally

Because this is a Full-Stack system with a Local AI, you need to run 3 components in parallel (each in a separate terminal).

### Phase 1: Run the AI Engine (Ollama)
Ensure you have [Ollama](https://ollama.com/) installed.
1. Run the Ollama server in the background.
2. Download the Llama 3.1 model:
   ```bash
   ollama pull llama3.1
   ```

### Phase 2: Run the Backend API (FastAPI)
1. Open a terminal and navigate to the `citeready` folder.
2. Activate the virtual environment (Windows):
   ```bash
   .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the server:
   ```bash
   python -m uvicorn app.main:app --reload --port 8000
   ```
   *The API will run at `http://localhost:8000`*

### Phase 3: Run the Frontend UI (Next.js)
1. Open a new terminal and navigate to the `citeready/frontend` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   *The Web Dashboard will run at `http://localhost:3000`*

---

## 🌍 Production Deployment

CiteReady is engineered for a decoupled containerized deployment. For production, **it is recommended to use a Cloud AI Provider (like OpenAI or Anthropic)** via the LiteLLM proxy for maximum stability and speed.

<details>
<summary><b>☁️ Deploy Backend to Google Cloud Run</b></summary>
<br>

The backend includes a `Dockerfile` ready for Google Cloud Run.
1. Install the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install).
2. Authenticate and configure your project:
   ```bash
   gcloud auth login
   gcloud config set project YOUR_PROJECT_ID
   ```
3. Deploy the container:
   ```bash
   gcloud run deploy citeready-api --source . --port 8080 --allow-unauthenticated
   ```
4. Set these Environment Variables in the Cloud Run Console:
   ```env
   FRONTEND_CORS_ORIGINS=https://citeready.yourdomain.com
   LLM_PROVIDER=openai
   LLM_MODEL=gpt-4o-mini
   LLM_API_KEY=sk-proj-your-api-key
   LLM_TIMEOUT=15
   ```
*Note: If the AI provider fails, the API will gracefully fall back to returning baseline technical SEO scores to prevent UI crashes.*
</details>

<details>
<summary><b>▲ Deploy Frontend to Vercel</b></summary>
<br>

1. Push this repository to GitHub.
2. Log into [Vercel](https://vercel.com/) and click **Add New -> Project**.
3. Import your GitHub repository.
4. Set the **Framework Preset** to `Next.js` and **Root Directory** to `frontend`.
5. Add the Environment Variable:
   ```env
   NEXT_PUBLIC_API_URL=https://citeready-api-xyz.a.run.app
   ```
6. Click **Deploy**.
</details>

---

## 💡 Workflow Usage
1. Open `http://localhost:3000`.
2. Enter the URL of the website or blog post you want to audit.
3. Click the **Analyze Content** button.
4. Wait for FastAPI to scrape the content and Llama 3.1 to perform semantic dissection.
5. Receive your final **Blended GEO Score** and priority fix recommendation cards!

---

<div align="center">
  <h3>Let's Connect</h3>
  <a href="https://github.com/kim40404"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/kimsang-silalahi-3a8b13308/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://huggingface.co/Kimsang766"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
</div>

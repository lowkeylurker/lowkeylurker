<h1 align="center">👋 Hi, I'm LowkeyLurker</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;pause=1000&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;width=540&amp;lines=Building+LLM+agents;Evaluating+RAG+systems;Full-stack+developer+%E2%86%92+AI+engineering" alt="Building LLM agents, evaluating RAG systems, and moving from full-stack development into AI engineering">
</p>

---

## 👨‍💻 Introduction

🎯 **Career goal**  
I'm moving from Node.js full-stack development into **AI Engineering**, with a focus on building **AI agents** and **Retrieval-Augmented Generation (RAG)** applications.

🚀 **What I'm working on**

- **Retrieval and evaluation** for LLM applications that ground their answers in source material.
- **Agent workflows** that ask for approval before changing data.
- **AI features in full-stack products**, including catalog-based shopping recommendations.
- **Model Context Protocol (MCP)** to connect agents to external tools. I'm also learning to build my own MCP servers.

I use **OpenSpec and Superpowers** for spec-driven development, equip coding agents with reusable skills, and choose different models for planning, implementation, and review.

---

## 🛠 Technologies & Tools

### 🤖 AI Engineering

![Python](https://img.shields.io/badge/Python-282C34?logo=python&logoColor=FFD43B)
![FastAPI](https://img.shields.io/badge/FastAPI-282C34?logo=fastapi&logoColor=00C7B7)
![LangGraph](https://img.shields.io/badge/LangGraph-282C34?logo=langgraph&logoColor=FFFFFF)
![Gemini](https://img.shields.io/badge/Gemini-282C34?logo=googlegemini&logoColor=8AB4F8)

### 🗄️ Databases & Retrieval

![Qdrant](https://img.shields.io/badge/Qdrant-282C34)
![pgvector](https://img.shields.io/badge/pgvector-282C34)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-282C34?logo=postgresql&logoColor=4169E1)

### ⚙️ Full-stack Development

![TypeScript](https://img.shields.io/badge/TypeScript-282C34?logo=typescript&logoColor=3178C6)
![Node.js](https://img.shields.io/badge/Node.js-282C34?logo=nodedotjs&logoColor=00F200)
![NestJS](https://img.shields.io/badge/NestJS-282C34?logo=nestjs&logoColor=E0234E)
![React](https://img.shields.io/badge/React-282C34?logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-282C34?logo=nextdotjs&logoColor=FFFFFF)

---

## 📈 Key Projects & Highlights

#### 🔹 <a href="https://github.com/lowkeylurker/sentinel">Sentinel HR · RAG for internal policy Q&A</a>

- Uses hybrid search in Qdrant and filters policies by user role and validity.
- Cites source passages and uses a **200-case evaluation suite** to measure retrieval and answer quality.

#### 🔹 <a href="https://github.com/lowkeylurker/langgraph-sql-operator">QueryGuard · Text-to-SQL and database action agent</a>

A natural-language interface for querying and updating SQLite, built with Python, FastAPI, and LangGraph.

- **Intent routing** — Uses structured output to distinguish database tasks from general conversation and invokes database tools only for database tasks.
- **Tool calling and schema discovery** — Lets the agent inspect tables and schemas before generating SQL. Read and write tools are separate, and reads run on a read-only connection.
- **Self-correction loop** — Feeds SQL read errors back to the agent so it can revise the query. The default limit is three failed read attempts per turn.
- **Human-in-the-loop** — Pauses before executing a write so the user can approve, reject, or edit and approve the proposed SQL.
- **Checkpointing and streaming** — Saves state by conversation thread so paused workflows can resume and streams workflow progress to the UI via server-sent events.

#### 🔹 <a href="https://github.com/lowkeylurker/nexcart">Nexcart · E-commerce with an AI shopping advisor</a>

- Combines a storefront, an admin portal, and a NestJS backend for inventory and orders.
- Uses **Gemini and pgvector** to recommend catalog products based on shoppers' preferences.

<b>🔹 <a href="https://github.com/lowkeylurker/traffic-ioc">Traffic IOC · Traffic DW & AI congestion forecasting</a> </b><i>(Sofftware Developer - Grade: 9.5/10)</i>

- Focused on **web application development** for a smart traffic management capstone. The app presents live traffic maps, traffic analytics, and congestion forecasts.
- Optimized **Mapbox GL JS** rendering with on-demand vector tiles. The GeoJSON path filters segments by viewport and caps rendering at **12,000 road segments at the default zoom**, rising to **26,000** at higher zoom levels.
- Used a **Web Worker** to merge traffic updates with GeoJSON features off the main thread and **IndexedDB** to cache segment data.
- The backend generates vector tiles on demand with **PostGIS**, simplifies road geometry for GeoJSON responses, and caches traffic status in **Redis** for 30 seconds.
- Contributed to the **Galaxy Schema** design for the Data Warehouse.
- Deployed the Dockerized backend API to **Azure App Service for Containers** using images published to Docker Hub.

---

## 🔥 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=lowkeylurker&amp;hide_title=false&amp;hide_rank=false&amp;show_icons=true&amp;include_all_commits=true&amp;count_private=true&amp;disable_animations=false&amp;theme=transparent&amp;locale=en&amp;hide_border=false&amp;order=1" height="150" alt="LowkeyLurker's GitHub activity stats">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=lowkeylurker&amp;locale=en&amp;hide_title=false&amp;layout=compact&amp;card_width=320&amp;langs_count=5&amp;theme=transparent&amp;hide_border=false&amp;order=2" height="150" alt="LowkeyLurker's top languages on GitHub">
  <img src="https://streak-stats.demolab.com?user=lowkeylurker&amp;locale=en&amp;mode=daily&amp;theme=transparent&amp;hide_border=false&amp;border_radius=5&amp;order=3" height="200" alt="LowkeyLurker's GitHub contribution streak">
</div>

---

## 📫 Connect with me

💬 I'm interested in conversations about RAG evaluation, agent design, and applying AI to real products. Find me on [GitHub @lowkeylurker](https://github.com/lowkeylurker).

---

<p align="center"><em>Build AI systems that users can inspect, evaluate, and control.</em></p>

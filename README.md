<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:7c3aed,100:06b6d4&height=220&section=header&text=DOCPROVE&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=fake%20documents%20hate%20this%20one%20trick&descAlignY=60" alt="DocProve" />

**Fake documents hate this one trick. AI document verification with OCR and face match.**

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />

</div>

---

## 🪪 What is DocProve?

DocProve is an **AI-powered document verification platform** built for Smart India Hackathon.
Upload an ID card, and it reads the document, checks the face, and keeps a record of every verification.

Trust, but verify. Then keep the receipt.

## ✨ Highlights

- 📷 **Document scanning** with camera capture and image enhancement
- 🔤 **OCR extraction** powered by Tesseract OCR on the Python backend
- 🧑 **Face verification** between the document photo and a live selfie
- 🗂️ **Verification records** with IP and device details for every check
- 🔐 **Auth, OTP, rate limiting and API keys** on the backend
- 🐳 **Docker-ready** backend, deployed on Railway

## 🏗️ Architecture

```text
React + TypeScript + Vite  (this repo)
        |
        v  REST API
FastAPI + Tesseract OCR + face verification
        |
        v
PostgreSQL / SQLite + verification records
```

Backend lives here: **[oakawol/backend-docprove](https://github.com/oakawol/backend-docprove)**

## ▶️ Run locally

```bash
git clone https://github.com/oakawol/docprove-sih.git
cd docprove-sih
npm install
npm run dev
```

Set the backend API URL in your `.env` before running. Never commit real keys.

---

<div align="center">

Built by **[Oakawol](https://github.com/oakawol)** 🌙

</div>

<div align="center">

<img src="https://img.shields.io/badge/Coding%20Camp%202026-DBS%20Foundation-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/Team%20ID-CC26--PSU113-orange?style=for-the-badge" />

# 💰 Finsight

### Platform Literasi Keuangan Berbasis AI untuk Generasi Muda Indonesia

*Foto struk belanja kamu → Data keuangan yang bermakna, otomatis.*

</div>

---

## 🎯 Tentang Finsight

Rendahnya literasi keuangan di kalangan generasi muda Indonesia (indeks OJK 2022: **49,68%**) mendorong tim kami membangun **Finsight** — sebuah platform web yang memungkinkan pengguna cukup memotret struk belanja, lalu secara otomatis mendapatkan pencatatan, kategorisasi, dan visualisasi pengeluaran mereka.

> Finsight adalah **painkiller**, bukan sekadar vitamin.
> Kami menyelesaikan masalah nyata yang dihadapi jutaan anak muda setiap hari.

---

## ✨ Fitur Utama

| Fitur | Deskripsi |
|---|---|
| 📸 **Upload Struk** | Upload foto struk JPEG/PNG dari Indomaret, Alfamart, atau invoice |
| 🔍 **OCR Otomatis** | Ekstrak teks dengan pipeline CRNN + CTC + Tesseract fallback |
| 🏷️ **Auto Kategorisasi** | Klasifikasi transaksi otomatis via TensorFlow Classifier |
| 📊 **Dashboard Interaktif** | Visualisasi pola pengeluaran per kategori & waktu |
| ✍️ **Input Manual** | Tambah transaksi tanpa struk |

---

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────┐
│                    USER (Browser)                       │
└────────────────────────┬────────────────────────────────┘
                         │
          ┌──────────────▼──────────────┐
          │     finsight-frontend       │  React + Vite + Tailwind
          │     deploy: Vercel          │
          └──────────────┬──────────────┘
                         │ REST API
          ┌──────────────▼──────────────┐
          │     finsight-backend        │  Node.js + Express.js
          │     deploy: VPS             │
          └────────┬─────────┬──────────┘
                   │         │
       ┌───────────▼──┐  ┌───▼────────────────┐
       │  PostgreSQL  │  │  finsight-ml-service│  FastAPI + TensorFlow
       │  (Database)  │  │  deploy: VPS        │  + OpenCV + CRNN
       └──────────────┘  └────────────────────┘

          ┌──────────────────────────────┐
          │   finsight-analytics         │  Streamlit
          │   deploy: Streamlit Cloud    │
          └──────────────────────────────┘
```

---

## 📦 Repositories

| Repo | Deskripsi | Tech | Deploy |
|---|---|---|---|
| [`finsight-frontend`](../../finsight-frontend) | Antarmuka pengguna web | React, Vite, Tailwind CSS | Vercel |
| [`finsight-backend`](../../finsight-backend) | REST API & manajemen data | Node.js, Express.js, PostgreSQL | VPS |
| [`finsight-ml-service`](../../finsight-ml-service) | Pipeline OCR & AI Classifier | FastAPI, TensorFlow, OpenCV | VPS |
| [`finsight-analytics`](../../finsight-analytics) | EDA & dashboard analitik | Streamlit, Pandas, Plotly | Streamlit Cloud |

---

## 🧠 AI Pipeline

```
Foto Struk (JPEG/PNG)
        │
        ▼
  Image Preprocessing      ← OpenCV: grayscale, threshold, crop ROI, deskew
        │
        ▼
  OCR (CRNN + CTC)         ← Text detection & recognition
  Tesseract fallback        ← Jika confidence CRNN rendah
        │
        ▼
  NER Parser (Rule-based)  ← Ekstrak: tanggal, merchant, total, item
        │
        ▼
  TF Transaction Classifier ← Kategorisasi: makanan, transportasi, hiburan, dst
        │
        ▼
  Structured JSON → Backend → Dashboard
```

Target akurasi model: **≥ 85%**

---

## 👥 Tim

| Nama | Role | Tanggung Jawab |
|---|---|---|
| **Aidil Baihaqi** | Project Manager & AI Engineer | Koordinasi tim, integrasi OCR, TF Classifier, deployment ML |
| **Hidayat Lossen** | Backend Developer | Database, REST API, JWT auth, integrasi ML Service |
| **Nisa Nur Rahmadani** | Frontend Developer | UI/UX, komponen React, integrasi API, deployment Vercel |
| **Muhammad Thesar** | AI Engineer | Image preprocessing OpenCV, eksperimen CRNN |
| **Widya** | Data Scientist | EDA, business questions, feature engineering, model evaluation |
| **Salma Perbiana** | Data Scientist | Dataset collection, data wrangling, NER rule-based parser |

---

## 🛠️ Tech Stack

<div align="center">

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3-38BDF8?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-latest-009688?logo=fastapi&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-latest-FF4B4B?logo=streamlit&logoColor=white)

</div>

---

## 📅 Timeline Pengembangan

```
Minggu 1–2  │ Setup repo, arsitektur, wireframe, riset OCR, dataset collection
Minggu 3–4  │ Auth API, CRUD transaksi, halaman upload & dashboard, training CRNN
Minggu 5    │ TF Transaction Classifier selesai, endpoint OCR, Streamlit v1
Minggu 6    │ Full integration & end-to-end testing
Minggu 7    │ Deployment semua service, validasi performa model
Minggu 8    │ Finalisasi, laporan teknis, video demo, submit
```

Deadline submit: **5 Juni 2026**

---

## 🌐 Links

- 🖥️ **Aplikasi**: *(link Vercel setelah deploy)*
- 📊 **Dashboard Analitik**: *(link Streamlit Cloud)*
- 📄 **Project Plan**: [CC26-PSU113 Project Plan](../../)
- 🎨 **Figma Wireframe**: *(link Figma)*

---

<div align="center">

Dibuat dengan ❤️ oleh **Tim CC26-PSU113**
**Coding Camp 2026 powered by DBS Foundation**

</div>

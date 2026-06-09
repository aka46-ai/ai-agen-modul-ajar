# PRD V2 — AI GURU ASSISTANT

## Architecture: Template Kurikulum + AI Generator

### MVP Version

---

# 1. CORE PRODUCT PRINCIPLE

## Jangan Gunakan:

❌ Pure Chatbot AI

Masalah:

* hasil tidak konsisten
* format berubah-ubah
* sering tidak sesuai kurikulum
* biaya token tinggi

Contoh buruk:
Guru prompt bebas →
AI hasil beda-beda

---

## Gunakan:

✅ Curriculum Template + AI Generator

Konsep:

User Input
↓
Template Kurikulum
↓
AI Generator
↓
Structured Output
↓
Document Builder

AI hanya mengisi bagian tertentu.

Hasil:
✔ format selalu sama
✔ supervisi friendly
✔ siap cetak
✔ lebih murah API cost

---

# 2. SYSTEM ARCHITECTURE

## Layer 1 — Curriculum Engine (RULE-BASED)

Berisi database kurikulum.

### Database:

#### CP (Capaian Pembelajaran)

Disimpan per:

* Fase
* Mata pelajaran
* Kelas

Contoh:

Bahasa Inggris
→ Fase E
→ CP otomatis dipanggil

---

#### Template Modul

Sistem punya template baku.

Misalnya:

Template Bahasa Inggris Kelas X

Sections:

1. Informasi Umum
2. Kompetensi Awal
3. 8 Dimensi Profil Lulusan
4. TP
5. Pemahaman Bermakna
6. Pertanyaan Pemantik
7. Materi
8. Diferensiasi
9. Langkah Pembelajaran
10. Asesmen
11. Remedial
12. Pengayaan
13. Refleksi

AI tidak boleh mengubah struktur.

---

#### Template Pedagogik

Contoh mapping:

IF:
Materi = Narrative Text

THEN:
Recommended Model =
Genre Based Learning

IF:
Speaking

THEN:
Communicative Language Teaching

---

# 3. AI RESPONSIBILITY

AI hanya generate:

### Dynamic Sections

AI menulis:

✅ tujuan pembelajaran
✅ pemahaman bermakna
✅ pertanyaan pemantik
✅ langkah pembelajaran
✅ diferensiasi
✅ asesmen
✅ remedial
✅ pengayaan
✅ refleksi

---

### Static Sections

Tidak perlu AI:

❌ identitas modul
❌ format tabel
❌ cover
❌ struktur dokumen
❌ CP

Ini dari database/template.

---

# 4. USER INPUT DESIGN

## Form Simpel

Guru hanya isi:

### Mandatory

1. Mata pelajaran
2. Fase/Kelas
3. Semester
4. Topik/Materi
5. Alokasi waktu

### Optional

6. Model pembelajaran
7. Karakteristik kelas

Dropdown:

* Rendah
* Sedang
* Tinggi
* Heterogen

8. Fokus dimensi profil lulusan

Checkbox:
□ Komunikasi
□ Penalaran Kritis
□ Kreativitas

---

# 5. AI PROMPT ENGINE

## Jangan biarkan user prompt sendiri.

Gunakan Hidden Prompt Builder.

### Contoh Internal Prompt

System Prompt:

“Kamu adalah guru profesional Kurikulum Merdeka Indonesia tahun 2026.

Buat modul ajar Bahasa Inggris Fase E berdasarkan template baku.

Wajib:

* sesuai Kurikulum Merdeka 2026
* integrasi 8 dimensi profil lulusan
* diferensiasi konten proses produk
* asesmen diagnostik formatif sumatif
* profesional dan implementatif

DILARANG:

* mengubah struktur
* menghilangkan section.”

---

## JSON OUTPUT MODE

Jangan hasil plain text.

Gunakan JSON.

Contoh:

{
"tujuan_pembelajaran": [],
"pemahaman_bermakna": "",
"pertanyaan_pemantik": [],
"langkah_pembelajaran": {
"pendahuluan": [],
"inti": [],
"penutup": []
},
"asesmen": {}
}

Kenapa?

Karena:

* lebih stabil
* mudah render ke Word
* mudah edit

---

# 6. GENERATION FLOW

STEP 1

User isi form

↓

STEP 2

System ambil template

↓

STEP 3

System ambil CP

↓

STEP 4

Prompt builder otomatis

↓

STEP 5

AI generate JSON

↓

STEP 6

Validator Engine cek:

* ada TP?
* ada diferensiasi?
* ada asesmen?
* ada 8 dimensi?

↓

STEP 7

Render HTML

↓

STEP 8

Preview

↓

STEP 9

Export DOCX/PDF

---

# 7. MODULE GENERATOR ENGINE

Gunakan modular generation.

Jangan sekali generate.

Generate per bagian.

### Example:

API Call 1
Generate TP

API Call 2
Generate langkah pembelajaran

API Call 3
Generate asesmen

Kenapa?

✔ lebih murah
✔ lebih stabil
✔ error kecil
✔ regenerate mudah

Contoh:
“Regenerate asesmen saja”

---

# 8. DATABASE STRUCTURE

## Table Curriculum_CP

* id
* subject
* phase
* cp_text

---

## Table Module_Template

* id
* subject
* template_json

---

## Table Generated_Module

* id
* user_id
* form_input
* ai_output_json
* final_document
* created_at

---

# 9. DOCUMENT ENGINE

### DOCX Generator

Template:

{{judul}}

{{tujuan}}

{{asesmen}}

Auto render.

Output:
100% format rapi.

---

# 10. MVP FEATURES FINAL

### Included

✅ Generate Modul Ajar
✅ Template Kurikulum 2026
✅ AI Generator
✅ Hidden Prompt
✅ JSON Engine
✅ Edit Before Export
✅ DOCX Export
✅ PDF Export
✅ History

### Excluded

❌ Soal HOTS
❌ ATP Generator
❌ LKPD Generator
❌ Voice Assistant

---

# 11. BEST TECH STACK

## Frontend

Next.js

## Backend

Node.js

## Database

PostgreSQL

## AI

OpenAI API

Model:
GPT-5 mini

Kenapa:

* murah
* cepat
* cukup bagus

## Document

docx.js

## Auth

Firebase

## Hosting

Vercel

---

# 12. ESTIMASI BIAYA MVP

Jika programmer freelance:

UI/UX
Rp3–5 juta

Frontend
Rp5–10 juta

Backend
Rp5–12 juta

AI Integration
Rp3–8 juta

Total MVP:

Rp15–35 juta

Jika Anda sendiri pakai AI coding:
≈ Rp3–8 juta

---

# DEFINISI PRODUK YANG BERHASIL

Guru buka aplikasi

Isi form 2 menit

Klik Generate

5 menit kemudian:

Modul ajar siap supervisi.

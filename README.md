# Web Application Security Assessment

## Project Overview
Proyek ini merupakan tugas akhir Program Studi Teknik Informatika yang berfokus pada pengujian keamanan aplikasi web menggunakan metodologi NIST SP 800-115. Tujuan penelitian adalah mengidentifikasi kerentanan keamanan, mengevaluasi dampaknya, serta memberikan rekomendasi perbaikan sesuai dengan praktik keamanan yang etis.

> **Catatan:** Seluruh kerentanan yang dibahas telah diperbaiki sebelum repository ini dipublikasikan.
---

## Objectives
- Mengidentifikasi kerentanan keamanan pada aplikasi web melalui penetration testing.
- Menganalisis tingkat risiko dan potensi dampak dari setiap kerentanan yang ditemukan.
- Memberikan rekomendasi mitigasi untuk meningkatkan keamanan aplikasi.
---

## Tools
Burp Suite, SQLMap, Kali Linux, Mozilla Firefox

---

## Methodology

Metodologi pengujian menggunakan NIST SP 800-11 yang meliputi: Planning, Discovery, Attack dan Reporting

---

## Findings
### 1. SQL Injection
**Risk Level:** High

**Description:** Kerentanan SQL Injection ditemukan pada parameter input yang tidak divalidasi dengan baik. Kondisi ini memungkinkan manipulasi query SQL, sehingga berpotensi mengungkap struktur basis data maupun informasi sensitif yang tersimpan di dalamnya.

**Impact**
- Information disclosure
- Database enumeration
- Potential privilege escalation

**Recommendation**
- Prepared Statements
- Parameterized Query
- Input Validation
- Least Privilege Database Account
---

### 2. Broken Access Control
**Risk Level:** Medium

**Description:** Sistem belum menerapkan validasi otorisasi secara memadai di sisi server. Akibatnya, fungsi tertentu masih dapat diakses melalui manipulasi HTTP request tanpa mengikuti alur yang disediakan oleh antarmuka pengguna.

**Impact**
- Unauthorized action
- Data integrity issue

**Recommendation**
- Server-side authorization
- Permission validation
- Secure endpoint verification
---

### 3. Insecure Direct Object Reference (IDOR)
**Risk Level:** Medium

**Description:** Sistem tidak melakukan validasi kepemilikan objek secara memadai saat memproses permintaan pengguna. Hal ini memungkinkan pengguna mengakses data atau sumber daya yang seharusnya hanya dapat diakses oleh pengguna yang berhak.

**Impact**
- Unauthorized data access
- Privacy issue

**Recommendation**
- Authorization validation
- Access control checking
- Server-side ownership verification
---

## Demonstration
Video Demonstration:
> (https://youtu.be/2BnHzGaxxjM)
---

## ⚠️ Disclaimer

Repository ini dibuat untuk tujuan edukasi dan portofolio berdasarkan penelitian akademik. Seluruh kerentanan yang dibahas telah diperbaiki sebelum dipublikasikan. Repository ini tidak dimaksudkan sebagai panduan untuk melakukan aktivitas yang melanggar hukum.

---

## Author
Mikha Juan Setiawan - Cybersecurity Enthusiast

Bachelor of Computer Science

LinkedIn: https://www.linkedin.com/in/mijuset/

Email: mikhajuansetiawan@gmail.com

GitHub: https://github.com/mj18s

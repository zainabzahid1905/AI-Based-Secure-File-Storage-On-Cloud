# AI-Based-Secure-File-Storage-On-Cloud
AI-Based Secure Cloud Storage | ML-powered sensitivity detection + adaptive hybrid encryption (AES/DES/RC6/Blowfish) + key steganography | Flask, Scikit-learn, PyCryptodome

## 📌 Project Overview
An **intelligent secure cloud storage system** that uses **Machine Learning** to automatically detect file sensitivity and apply **adaptive hybrid encryption**. Keys are hidden inside images using **steganography**, and files are split into multiple encrypted parts for maximum security.

Built as a combined **AI + Information Security** project in 4th semester.


## 🎯 Problem Statement
Most cloud storage services apply **uniform encryption** — wasting resources on non-sensitive files and under-protecting critical data. Our solution fixes this.

## 💡 Proposed Solution
- 🧠 **AI detects** file sensitivity (Normal / Medium / Highly Sensitive)
- 🔐 **Encryption strength** adjusts automatically
- 🖼️ **Keys hidden inside images** (LSB Steganography)
- ✂️ **Files split** into 3 encrypted parts
- 📊 **User-friendly dashboard** with analytics

---

## 🛠️ System Architecture (5 Layers)

| Layer | Module | Function |
|-------|--------|----------|
| 1 | **Authentication** | Login/Registration with secure password hashing |
| 2 | **AI Classifier** | Detects sensitivity level (85% accuracy) |
| 3 | **File Splitter** | Splits file into 3 encrypted parts |
| 4 | **Hybrid Encryption** | AES, DES, RC6, Blowfish (adaptive) |
| 5 | **Steganography** | Hides encryption keys inside images |

---

## 🤖 AI Model: Sensitivity Classification

- **Algorithm:** Random Forest (100 trees)
- **Feature Extraction:** TF-IDF Vectorization (1,000 features)
- **Accuracy:** **85%** | Precision: 83% | Recall: 87% | F1-Score: 85%

| Sensitivity Level | Algorithms Applied |
|-------------------|---------------------|
| Normal | AES-128 |
| Medium | AES-128 + DES + Blowfish |
| Highly Sensitive | AES-256 + DES + RC6 + Blowfish |

---

## 🔐 Security Features

| Threat | Protection |
|--------|------------|
| SQL Injection | SQLAlchemy ORM |
| XSS | Jinja2 Escaping |
| Session Hijacking | Flask-Login Secure Cookies |
| Password Security | PBKDF2 Hashing + Salt |
| Data at Rest | Encrypted file parts (never plaintext) |
| Key Security | Hidden inside images (LSB Steganography) |

---

## 📊 Performance Results (1 MB File)

| Operation | Time |
|-----------|------|
| AI Analysis | 0.5 sec |
| Encryption (4 algorithms) | 0.8 sec |
| Decryption | 0.7 sec |
| Upload | 2.3 sec |
| Download | 1.8 sec |
| Steganography Encode | 0.3 sec |
| Steganography Decode | 0.2 sec |

✅ **13/13 functional tests passed** (100% pass rate)

---

## 🧰 Technologies Used

| Category | Technology |
|----------|------------|
| **Backend** | Flask (Python) |
| **Frontend** | HTML, CSS, Bootstrap |
| **Machine Learning** | Scikit-learn (Random Forest, TF-IDF) |
| **Cryptography** | PyCryptodome (AES, DES, RC6, Blowfish) |
| **Steganography** | Custom LSB implementation with Pillow |
| **Database** | SQLite with SQLAlchemy ORM |
| **Authentication** | Flask-Login, Werkzeug Password Hashing |
| **Environment** | VS Code, Python 3.9+ |

---

## 📸 Screenshots

 **Homepage**
 <img width="784" height="369" alt="image" src="https://github.com/user-attachments/assets/f62b1525-43a6-43f8-8cd4-3acbe669474a" />


**Dashboard**
<img width="783" height="431" alt="image" src="https://github.com/user-attachments/assets/df3201e4-1526-4420-9e90-19365632e29f" />


## 🚀 How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Run the main Python file.
   
## Author
**Zainab Zahid**

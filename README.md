# সুরক্ষা Wallet | Suraksha Wallet

### আপনার অর্থ, আপনার নিয়ন্ত্রণে।

**An intelligent digital wallet with risk-aware transactions and fraud prevention support.**

Suraksha Wallet is a digital wallet prototype designed to improve financial safety through intelligent transaction screening, explainable risk warnings, suspicious contact reporting, and human-assisted review.

The platform aims to make digital financial transactions safer, more transparent, and accessible through a modern, user-friendly interface.

> **Disclaimer:** This project operates using virtual currency and synthetic transaction histories. It does not process real financial transactions.

## ✨ Key Features

- **Digital Wallet:** Manage virtual balances and perform simulated money transfers.
- **Intelligent Risk Assessment:** Evaluate potentially suspicious transactions using machine learning models.
- **Explainable Warnings:** Provide understandable risk alerts before completing transactions.
- **Contact Verification:** Check and report potentially suspicious contacts.
- **Human-Assisted Review:** Enable analysts to review flagged activities.
- **Role-Based Access:** Separate customer and analyst dashboards.
- **Secure Authentication Interface:** Account registration and login without publicly exposed credentials.
- **Bilingual Interface:** Bangla branding combined with accessible English navigation.
- **Modern UI/UX:** Consistent visual design, smooth animations, and accessibility support.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | FastAPI |
| Machine Learning | Scikit-learn |
| Programming Language | Python, JavaScript |
| Application Server | Uvicorn |
| Testing | Pytest |
| Data | Synthetic transaction histories |

## 📁 Project Structure

```text
Suraksha-Wallet/
├── app/
│   └── static/
├── frontend/
├── models/
├── tests/
├── requirements.txt
├── RUN.md
├── POLISH_NOTES.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.12
- pip
- Windows PowerShell or a compatible terminal

The frontend and machine learning models are already included. Node.js and additional model training are not required for normal application startup.

### Installation

**1. Create a virtual environment**

```powershell
py -3.12 -m venv .venv
```

**2. Install dependencies**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**3. Initialize the application data**

```powershell
.\.venv\Scripts\python.exe -m app.seed
```

**4. Start the application**

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**5. Open the application**

Visit [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

To stop the application, press `Ctrl+C` in the terminal.

## 👥 User Roles

### Customer

- Create and manage an account.
- View wallet balances.
- Perform simulated transactions.
- Receive transaction risk warnings.
- Check and report suspicious contacts.

### Analyst

- Review flagged transactions.
- Examine technical risk indicators.
- Assess reported contacts.
- Conduct human-assisted risk reviews.

## 🧠 Machine Learning and Risk Assessment

Suraksha Wallet incorporates machine learning models to support transaction risk assessment and identify potentially suspicious financial activities.

Rather than presenting every suspicious transaction as confirmed fraud, the system emphasizes:

- Explainable risk indicators.
- Customer awareness.
- Informed decision-making.
- Human oversight.
- Responsible use of artificial intelligence.

Technical model scores are restricted to staff-facing interfaces.

## 🎨 Design Philosophy

The interface follows a green and yellow visual identity inspired by financial trust, security, and accessibility.

The application incorporates responsive visual elements, consistent SVG icons, refined typography, keyboard accessibility, and reduced-motion support.

## 🧪 Development and Testing

Run the automated tests:

```powershell
.\.venv\Scripts\python.exe -m pytest -q tests
```

To rebuild the frontend, install Node.js and execute:

```powershell
cd frontend
npm ci
npm run build
```

The compiled frontend is generated inside `app/static/`.

Maintain the dependency versions specified in `requirements.txt` to ensure compatibility with the included machine learning models.

## 📚 Documentation

| File | Description |
|---|---|
| `RUN.md` | Application setup and developer instructions |
| `POLISH_NOTES.md` | Interface improvements and implementation notes |
| `requirements.txt` | Python dependencies |

## 🔒 Limitations and Responsible Use

- All transactions use virtual currency.
- Transaction histories and seeded accounts are synthetic.
- Risk predictions do not constitute confirmed fraud verdicts.
- Real-world fraud detection accuracy has not been established.
- The application is a prototype and is not intended for production financial services.

## 🔮 Future Scope

Potential areas for further development include:

- Real-time transaction anomaly detection.
- Advanced fraud detection models.
- Graph-based suspicious transaction analysis.
- Multi-factor authentication.
- Expanded Bangla language support.
- Integration with authorized financial service APIs.
- Improved model explainability and performance evaluation.

---

**সুরক্ষা Wallet — আপনার অর্থ, আপনার নিয়ন্ত্রণে।**

*Building a safer, smarter, and more transparent digital financial experience.*

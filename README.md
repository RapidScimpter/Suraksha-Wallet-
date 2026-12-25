# সুরক্ষা Wallet — Suraksha Wallet

**আপনার অর্থ, আপনার নিয়ন্ত্রণে।**

*A risk-aware digital wallet designed to promote safer financial transactions through intelligent risk assessment and human oversight.*

## Overview

Suraksha Wallet is a machine learning-assisted digital wallet prototype that integrates transaction risk assessment, explainable warnings, suspicious contact reporting, and human-assisted review into a unified financial interface.

The project explores how artificial intelligence and responsible interface design can enhance financial awareness, support informed decision-making, and mitigate potential transaction risks.

Designed with accessibility and usability in mind, Suraksha Wallet combines modern web technologies with a customer-centric approach to financial safety.

## Key Features

- **Digital Wallet Management** — Virtual balance management and simulated financial transactions.
- **Intelligent Risk Assessment** — Machine learning-assisted identification of potentially suspicious transactions.
- **Explainable Risk Warnings** — Clear and understandable alerts to support informed financial decisions.
- **Contact Risk Screening** — Identification and reporting of potentially suspicious contacts.
- **Human-in-the-Loop Review** — Human oversight for flagged activities and risk assessments.
- **Role-Based Interface** — Dedicated customer and analyst environments.
- **Accessible User Experience** — Modern interface with keyboard accessibility, reduced-motion support, and localized branding.

## System Architecture

The application follows a modular architecture that separates the presentation layer, application logic, and machine learning components.

```mermaid
flowchart TD
    A[React Frontend] <--> B[FastAPI Backend]
    B <--> C[Application Services]
    C <--> D[Machine Learning Models]
    C <--> E[Data Management]
    C <--> F[Human Review]
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Application Server | Uvicorn |
| Testing | Pytest |
| Data Environment | Synthetic Data |

## Getting Started

### Prerequisites

- Python 3.12
- pip
- Git

### Installation

Clone the repository and navigate to the project directory.

Create a Python virtual environment:

```powershell
py -3.12 -m venv .venv
```

Install the required dependencies:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Initialize the local demonstration environment:

```powershell
.\.venv\Scripts\python.exe -m app.seed
```

Start the application:

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Access the application at:

**http://127.0.0.1:8000**

The compiled frontend and pre-trained models are included in the release. Additional model training or frontend compilation is not required for standard startup.

## Machine Learning and Responsible AI

Suraksha Wallet uses machine learning as a decision-support mechanism rather than an autonomous fraud determination system.

The project emphasizes the following principles:

- Explainability and transparency.
- Human oversight in risk assessment.
- Responsible interpretation of model predictions.
- Customer awareness and informed decision-making.
- Separation of risk indicators from confirmed fraud outcomes.

## Development and Testing

Execute the automated test suite:

```powershell
python -m pytest -q tests
```

To rebuild the frontend:

```bash
cd frontend
npm ci
npm run build
```

Frontend development requires Node.js and npm.

## Future Development

Potential areas of research and development include:

- Advanced transaction anomaly detection.
- Graph-based financial risk analysis.
- Improved model explainability.
- Behavioral risk assessment.
- Enhanced authentication mechanisms.
- Expanded multilingual accessibility.
- Evaluation against representative financial datasets.

## Disclaimer

Suraksha Wallet is a research and demonstration prototype. All financial transactions are simulated using virtual currency and synthetic data.

The application does not process real payments, provide financial services, or guarantee fraud detection accuracy. It is not intended for production financial use without further validation, security assessment, and regulatory compliance.

---

**সুরক্ষা Wallet**

*Intelligent risk assessment. Informed decisions. Safer digital finance.*

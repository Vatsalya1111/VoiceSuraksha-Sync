# 🛡️VoiceSuraksha-Sync
### AI-Powered Voice Security Gateway

**VoiceSuraksha-Sync** is an action-bound voice security gateway that helps protect sensitive operations using AI-powered speaker verification, deepfake detection, and risk-based policy evaluation.

It integrates **DetectifAI Eidos** for speaker verification and **DetectifAI Aletheia** for deepfake detection to evaluate voice-based authentication requests.

---

## 🏗️ System Architecture

<img width="1536" height="1024" alt="VoiceSuraksha-Sync Architecture" src="https://github.com/user-attachments/assets/a928b085-7fdd-4a8a-baff-14a6660a25e7" />


### 🔄 Authentication Workflow

1. **Voice Input:** The user provides a voice sample.
2. **Pre-Checks:** The gateway checks audio quality and replay indicators.
3. **AI Verification:** Aletheia evaluates deepfake risk, while Eidos verifies the speaker.
4. **Risk & Policy Engine:** Context, domain rules, and risk levels are evaluated.
5. **Final Decision:** The gateway returns an authentication outcome.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎙️ Voice Authentication | Speaker verification using DetectifAI Eidos |
| 🤖 Deepfake Detection | Voice authenticity analysis using Aletheia |
| 🔁 Replay Protection | SHA-256 and audio fingerprint-based checks |
| ⚖️ Risk Evaluation | Context-aware authentication decisions |
| 🔐 Secure Tokens | Single-use decision tokens |
| 📋 Audit Logging | Hash-linked audit records |
| 🚦 Rate Limiting | Request throttling and lockout protection |
| 🌐 Domain Profiles | Configurable rules for telecom, IT, banking, and campus use cases |

---

## 🔐 Authentication Outcomes

The gateway produces four canonical outcomes:

| Outcome | Meaning |
|---|---|
| 🟢 **APPROVED** | Authentication requirements are satisfied |
| 🟠 **STEP-UP** | Additional verification is required |
| 🔵 **REVIEW / HOLD** | Request requires further review |
| 🔴 **REJECTED** | Request fails security or policy checks |

---

## 🌍 Supported Use Cases

| Domain | Use Case | Status |
|---|---|---|
| 📱 Telecom | SIM replacement protection | Live MVP |
| 💻 IT Helpdesk | MFA and password-reset protection | Live Secondary |
| 🏦 Banking | Voice-based transaction security | Configuration Preset |
| 🎓 Campus | Student and institutional verification | Configuration Preset |

*Domain profiles provide configurable security policies. Real-world integrations with external telecom, banking, and campus systems require partner-side integration.*

---

## 🧠 AI Integration

VoiceSuraksha-Sync uses external AI services to evaluate voice authenticity and identity.

### DetectifAI Aletheia
- Deepfake detection.
- Voice authenticity evaluation.
- Helps identify potentially manipulated audio.

### DetectifAI Eidos
- Speaker verification.
- Voice identity matching.
- Helps determine whether the voice matches the enrolled speaker.

### Optional Speech Recognition

The project also supports configurable speech recognition providers:

- Sarvam
- Deepgram
- Groq

Provider availability depends on environment configuration and API access.

---

## 🛡️ Security Architecture

The gateway is designed to address several voice-authentication threats.

| Threat | Security Control |
|---|---|
| 🎭 Voice spoofing | Deepfake detection |
| 🔁 Replay attacks | Audio fingerprinting and replay checks |
| 🔑 Token replay | Single-use decision tokens |
| ⚠️ Brute-force attempts | Rate limiting and lockout |
| 📝 Audit manipulation | Hash-linked audit records |
| 👤 Duplicate enrollment | Duplicate voice checks |
| 🧩 Synthetic enrollment | Deepfake checks during enrollment |
| ⚖️ Policy tampering | Deterministic policy evaluation |

### Privacy Considerations

- Raw audio is not stored by the gateway as part of its normal persistence workflow.
- The database stores relevant authentication metadata.
- Persisted information can include hashes, pseudonymous subject references, provider scores, verdicts, and token hashes.
- API credentials and secrets are configured through environment variables.

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Core backend language |
| ⚡ FastAPI | Backend API framework |
| 📦 Pydantic | Data validation |
| 🔗 HTTPX | External API communication |
| 🗄️ SQLAlchemy | Database ORM |
| 🐘 PostgreSQL | Database support |
| 🪶 SQLite | Lightweight database option |
| 🌐 HTML, CSS, JavaScript | Frontend |
| 🧪 Pytest | Testing framework |

---

## 📂 Project Structure

```text
VoiceSuraksha-Sync/
│
├── app/
│   ├── main.py
│   ├── db.py
│   └── ...
│
├── frontend/
│
├── scripts/
│   └── eval_accuracy.py
│
├── tests/
│   └── test_gateway.py
│
├── architecture.png
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── requirements.txt
├── requirements-dev.txt
├── render.yaml
└── README.md
```

*The tree above highlights the main project directories. Individual files may vary with implementation.*

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Python 3.11 or later
- Git
- pip
- Required API credentials for external AI providers

### 1. Clone the Repository

```bash
git clone <repository-url>
cd VoiceSuraksha-Sync
```

### 2. Create a Virtual Environment

**Windows:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create your environment file:

**Windows:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Update the values in `.env` according to your configuration.

### 5. Start the Application

```bash
uvicorn app.main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

---

## 🔧 Environment Configuration

The application supports the following environment variables:

| Variable | Purpose |
|---|---|
| `DETECTIF_API_KEY` | DetectifAI API authentication |
| `DETECTIF_BASE_URL` | DetectifAI API base URL |
| `DEMO_MODE` | Demo-mode configuration |
| `AUTH_SECRET` | Authentication secret |
| `WEBHOOK_SIGNING_SECRET` | Webhook signature verification |
| `ADMIN_USERNAME` | Admin account username |
| `ADMIN_PASSWORD` | Admin account password |
| `ASR_PROVIDER` | Speech recognition provider |
| `ASR_API_KEY` | Speech recognition API key |
| `ASR_LANGUAGE_CODE` | Speech recognition language |
| `DATABASE_URL` | Database connection URL |

**Security note:** Never commit your `.env` file, API keys, passwords, or other secrets to GitHub.

---

## 🧪 Testing

Run the gateway test suite:

```bash
pytest -v tests/test_gateway.py
```

### Real Audio Evaluation

To evaluate the system using an audio dataset:

```bash
python scripts/eval_accuracy.py --dataset-dir ./eval_wavs --speaker-id <EIDOS_SPEAKER_ID> --output reports/eval_accuracy.json
```

Replace `<EIDOS_SPEAKER_ID>` with the appropriate enrolled speaker identifier.

---

## 🚀 Future Scope

Potential improvements include:

- 📞 Real-time telecom and SIP integration.
- 🏦 Banking platform integration.
- 🎓 Campus identity verification integration.
- 📊 Advanced security monitoring dashboard.
- ☁️ Scalable cloud deployment.
- 🔍 Improved voice-risk evaluation and testing.
- 🔔 Real-time alerts for suspicious authentication attempts.

---

## ⚠️ Limitations

- Voice verification should be treated as an additional security layer, not a replacement for KYC, passkeys, OTP, or established fraud-detection systems.
- Real-world detection performance depends on audio quality, provider capabilities, and testing conditions.
- External telecom, banking, and campus integrations require partner infrastructure.
- SQLite deployments on ephemeral hosting environments may not retain data across restarts. Persistent production storage is recommended.
- Production deployment may require SIPREC/WebRTC integration and reliable webhook processing infrastructure.

---

## 🤝 Third-Party Services

This project integrates with or supports external services, including:

- **DetectifAI Eidos:** Speaker verification.
- **DetectifAI Aletheia:** Deepfake detection.
- **Sarvam / Deepgram / Groq:** Optional speech recognition providers.

These services are subject to their respective API terms, availability, and usage policies.

---

## 📌 Project Information

**Project:** VoiceSuraksha-Sync  
**Category:** AI / Cybersecurity / Voice Authentication  
**Backend:** Python, FastAPI  
**AI Integration:** DetectifAI Eidos and Aletheia  
**Database:** PostgreSQL / SQLite

---

<p align="center">
  🛡️ <b>VoiceSuraksha-Sync</b><br>
  <i>Securing voice-based interactions through intelligent verification.</i>
</p>

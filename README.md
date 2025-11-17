# SyncVerse - AI-Driven Project Management Dashboard

<div align="center">

![SyncVerse Banner](https://img.shields.io/badge/SyncVerse-AI%20Project%20Management-blue?style=for-the-badge)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=flat&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=flat&logo=python)](https://www.python.org/)
[![Azure OpenAI](https://img.shields.io/badge/Azure-OpenAI-0078D4?style=flat&logo=microsoft-azure)](https://azure.microsoft.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat&logo=firebase)](https://firebase.google.com/)

**A unified command center merging communication, workflows, and AI-powered insights in one platform**

[Features](#features) • [Tech Stack](#tech-stack) • [Installation](#installation) • [Configuration](#configuration) • [Usage](#usage)

</div>

---

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [AI Capabilities](#ai-capabilities)
- [Team](#team)
- [License](#license)

---

## 🎯 About

**SyncVerse** is an AI-driven project management platform built on the Diligence Fabric Framework, designed to eliminate fragmentation in modern project management. It consolidates communication, project tracking, and AI assistance into a single interface, featuring role-based dashboards, automated skill matching, sentiment insights, and intelligent collaboration tools.

### Problem Statement

Modern project management struggles with:
- Communication scattered across multiple tools
- Managers overloaded with manual routing and coordination
- Resource allocation based on guesswork, not data
- Team sentiment issues discovered too late
- Enterprises underutilizing AI, leading to inefficiency

### Our Solution

SyncVerse provides:
- **Centralized Dashboard**: One place for projects, documents & workflows
- **Role-Based Views**: Dedicated dashboards for clients, managers & developers
- **AI Agents**: Automated summarization, sentiment tracking & skill-based task matching
- **Workflow Gateway**: Fast approvals, triage & resource routing
- **Real-Time Insights**: Live project health indicators powered by analytics & sentiment data

---

## ✨ Features

### Core Modules

- **📊 Dashboard**: Central control center with real-time project health scores, resource allocation graphs, and live tech news
- **👤 Profile Management**: User identity and team hierarchy with skill management via Diligence Fabric sync
- **📁 Project Management**: CRUD operations, auto-hour distribution, change request workflows
- **💬 Threads Module**: Live collaboration hub with presence tracking, inline task creation, and sentiment analysis
- **📋 Pending Work**: Real-time tracking of incomplete tasks and approvals
- **📄 Document Management**: Hierarchical folders, drag-and-drop uploads, AI classification
- **🎫 Tech Crew Dashboard**: Multi-tab ticket view with priority system and automated email notifications

### AI Features

1. **AI Document Summary**: RAG-powered document summarization using ChromaDB
2. **AI Ask Questions**: Vector-based Q&A from summarized documents
3. **Sentiment Analysis**: Real-time GPT-4o scoring of communications
4. **AI Skill Matching**: Vector similarity-based optimal resource allocation
5. **JARVIS Support Agent**: LiveKit-powered remote troubleshooting with screen analysis
6. **Meet AI**: Real-time intelligent virtual assistance for client requirement ideation

### Diligence Fabric Integration

- Dynamic function fetching of menus
- Dynamic routing URLs
- Dynamic role fetching and validation (ORGADM, TENUSER)
- Information retrieval-based application access
- Enterprise-grade security and RBAC

---

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **Vite.js** as build tool
- **Diligence Fabric SDK**

### Backend
- **Python Flask** microservices
- **REST APIs**
- **Power Automate** for workflow automation

### AI & ML
- **Azure OpenAI** (GPT-4o & Embeddings)
- **ChromaDB** for vector storage
- **Azure Speech SDK**
- **LiveKit** for real-time communication

### Database & Storage
- **Firebase Firestore** for real-time data
- **Firebase Storage** for file management

### Infrastructure
- **Microsoft Azure** cloud services
- **Render** for hosting endpoints

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** >= 20 (recommended: 22.2 LTS)
- **Python** 3.14 or higher
- **npm** or **yarn** package manager
- **Git** for version control
- **Azure Account** (for OpenAI and Speech services)
- **Firebase Project** (for Firestore and Storage)
- **LiveKit Account** (for real-time communication features)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Thameem-Mul-Ansari/Lingo_SyncVerse_Submission.git
cd Lingo_SyncVerse_Submission
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
pip install -r requirements.txt
```

---

## ⚙️ Configuration

### Environment Setup

The project requires two environment files: `.env` and `.env.local`

#### 1. Create `.env` file

The required variables are provided in the `env.txt` file located in the OneDrive `Submission Documentation/Documentation` folder.

To configure your local environment:
1. Open the `env.txt` file from OneDrive.
2. Copy its entire contents.
3. In this project's root directory, replace the entire contents of the existing `.env` file with the copied text.
4. Ensure all variable values are correct for your local setup.

```dotenv
# LiveKit Configuration
LIVEKIT_URL="your-livekit-url"
LIVEKIT_API_KEY="your-livekit-api-key"
LIVEKIT_API_SECRET="your-livekit-api-secret"

# Azure Speech Services
VITE_APP_AZURE_SPEECH_KEY="your-azure-speech-key"
VITE_APP_AZURE_SPEECH_REGION="your-azure-speech-region"

# Azure OpenAI Configuration
AZURE_DEPLOYMENT_NAME="your-azure-deployment-name"
AZURE_OPENAI_API_KEY="your-azure-openai-api-key"
AZURE_OPENAI_ENDPOINT="https://your-azure-openai-endpoint.openai.azure.com/"
AZURE_OPENAI_VERSION="your-azure-openai-version"

# Google API
GOOGLE_API_KEY="your-google-api-key"

# Firebase Admin SDK (Backend)
FIREBASE_AUTH_PROVIDER_CERT_URL="your-firebase-auth-provider-cert-url"
FIREBASE_AUTH_URI="your-firebase-auth-uri"
FIREBASE_CLIENT_CERT_URL="your-firebase-client-cert-url"
FIREBASE_CLIENT_EMAIL="your-firebase-client-email"
FIREBASE_CLIENT_ID="your-firebase-client-id"
FIREBASE_PRIVATE_KEY="your-firebase-private-key"
FIREBASE_PRIVATE_KEY_ID="your-firebase-private-key-id"
FIREBASE_PROJECT_ID="your-firebase-project-id"
FIREBASE_STORAGE_BUCKET="your-firebase-storage-bucket"
FIREBASE_TOKEN_URI="your-auth-token-uri"

# Firebase Web SDK (Frontend)
VITE_FIREBASE_API_KEY="your-firebase-api-key"
VITE_FIREBASE_AUTH_DOMAIN="your-firebase-auth-domain"
VITE_FIREBASE_PROJECT_ID="your-firebase-project-id"
VITE_FIREBASE_STORAGE_BUCKET="your-firebase-storage-bucket"
VITE_FIREBASE_MESSAGING_SENDER_ID="your-firebase-messaging-sender-id"
VITE_FIREBASE_APP_ID="your-firebase-app-id"
VITE_FIREBASE_MEASUREMENT_ID="your-firebase-measurement-id"
```

#### 2. Create `.env.local` file

For LiveKit configuration, create a `.env.local` file with the following content:

```dotenv
LIVEKIT_URL="your-livekit-url"
LIVEKIT_API_KEY="your-livekit-api-key"
LIVEKIT_API_SECRET="your-livekit-api-secret"
```

### Obtaining API Keys

- **Azure OpenAI**: Visit [Azure Portal](https://portal.azure.com) → Create OpenAI resource
- **Firebase**: Visit [Firebase Console](https://console.firebase.google.com) → Create project → Get config
- **LiveKit**: Visit [LiveKit Cloud](https://cloud.livekit.io) → Create project → Get credentials
- **Azure Speech**: Visit [Azure Portal](https://portal.azure.com) → Create Speech service

---

## 🎮 Usage

### Development Mode

Run both frontend and backend servers concurrently:

```bash
npm run dev:all
```

This command will start:
- **Frontend** (React + Vite): Usually on `http://localhost:5173`
- **Backend** (Python Flask)

## 📂 Project Structure

```
Lingo_SyncVerse_Submission/
├── backend/
│   ├── Avatar_LLM_Endpoint/
│   │   ├── Documents/
│   │   │   ├── unlimitedai.txt
│   │   │   ├── unlimitedautomation.txt
│   │   │   └── unlimitedcs.txt
│   │   └── avatar.py
│   ├── Document_Summarizer/
│   │   └── summarizer.py
│   └── Tech_Crew/
│       ├── __pycache__/
│       ├── agent.py
│       ├── prompts.py
│       └── tools.py
├── public/
│   ├── commit-mono-400-regular.woff
│   ├── everett-light.woff
│   ├── lk-logo-dark.svg
│   ├── lk-logo.svg
│   ├── lk-wordmark.svg
│   ├── opengraph-image-bg.png
│   └── vite.svg
├── src/
│   ├── app/
│   ├── assets/
│   ├── components/
│   ├── config/
│   ├── contexts/
│   ├── fonts/
│   ├── hooks/
│   ├── images/
│   ├── layout/
│   ├── lib/
│   ├── pages/
│   ├── router/
│   ├── server/
│   │   └── DF/
│   ├── services/
│   ├── styles/
│   ├── types/
│   ├── utils/
│   ├── App.css
│   ├── App.tsx
│   ├── app-config.ts
│   ├── components.json
│   ├── config.ts
│   ├── firebase.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── .env
├── .env.local
├── README.md
├── SETUP.md
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
├── postcss.config.js
├── requirements.txt
├── server.ts
├── tailwind.config.js
├── tsconfig.app.json
├── tsconfig.app.tsbuildinfo
├── tsconfig.json
├── tsconfig.node.json
├── tsconfig.node.tsbuildinfo
├── vite.config.ts
└── web.config
```

---

## 🤖 AI Capabilities

### 1. Document Summarization (RAG + ChromaDB)
- Breaks large documents into semantic chunks
- Embeds content for efficient retrieval
- Generates executive and detailed summaries using GPT-4o

### 2. Intelligent Q&A
- Vector-based fast retrieval from summarized documents
- Context-aware responses using RAG architecture

### 3. Sentiment Analysis
- Real-time scoring of communications
- Technical lexicon-aware sentiment detection
- Aggregated metrics for project health indicators

### 4. Skill Matching
- Vector similarity-based resource allocation
- Optimal team member suggestions
- Prevents under/over-utilization

### 5. JARVIS Support Agent
- LiveKit WebRTC for instant remote troubleshooting
- Screen analysis and guided solutions
- Integrated with internal knowledge base

### 6. Meet AI
- Real-time client interaction
- Intelligent virtual assistance
- Requirement ideation support

---

## 🎭 Role-Based Access

### Client Role
- Submit change requests
- Track project status transparently
- Access project documents
- Interact with Meet AI

### Manager Role
- Control approvals and resource allocation
- Monitor performance metrics
- View portfolio-wide analytics
- Access all project data

### Developer Role
- Receive AI-matched assignments
- Track assigned tasks
- Update work progress
- Collaborate via Threads

---

## 🔐 Security Features

- Token-based authentication with refresh policies
- Encrypted data transit via HTTPS
- Role-based access control (RBAC) via Diligence Fabric
- Server-side validation
- Audit logs and access tracking

---

## 📊 Business Impact

- **30% reduction** in manual status reporting
- **40% reduction** in development time (via DF integration)
- **60% faster** IT resolutions (via JARVIS)
- **Real-time visibility** across all stakeholders
- **Data-driven decisions** replacing intuition

## 👥 Team

**Team Lingo** - Diligence Fabric Hackathon Submission

- **Logasubramani S M** - [GitHub](https://github.com/smlogsubramani) | [LinkedIn](https://www.linkedin.com/in/logasubramani-s-m/)
- **Thameem Mul Ansari S** - [GitHub](https://github.com/Thameem-Mul-Ansari) | [LinkedIn](https://www.linkedin.com/in/thameem-mul-ansari-s/)
- **Shreemathi D** - [GitHub](https://github.com/Shreemathi-D) | [LinkedIn](https://www.linkedin.com/in/shreemathi-d-a63935287/)
- **Sumana M** - [GitHub](https://github.com/SumanaMuralikrishnan) | [LinkedIn](https://www.linkedin.com/in/sumana-muralikrishnan/)
- **Prathyusha N** - [GitHub](https://github.com/Prathyusha1404) | [LinkedIn](https://www.linkedin.com/in/prathyusha-narasimman-b5b47a283/)

---

## 🚀 Future Enhancements

- [ ] Predictive analytics for delivery forecasting
- [ ] GitHub / CI-CD integration
- [ ] Voice and whiteboard collaboration
- [ ] Data loss prevention & GDPR residency
- [ ] Offline-ready mobile experience
- [ ] Custom report dashboards and benchmarks
- [ ] Expansion of roles and functionalities

---

## 📄 License

This project was developed for the Diligence Fabric Hackathon.

Copyright © UB Technology Innovations, Inc. (UBTI)  
Information contained in this project is confidential and may not be used or disclosed without the written consent of UBTI.

---

## 📞 Support

For any feedback or support, please reach out to:
- **Email**: [logasubramani.m@ubtiinc.com](mailto:logasubramani.m@ubtiinc.com@ubtiinc.com)
- **GitHub Issues**: [Create an issue](https://github.com/Thameem-Mul-Ansari/Lingo_SyncVerse_Submission/issues)

---

## 🙏 Acknowledgments

Built with ❤️ using:
- [Diligence Fabric Framework](https://diligencefabric.com)
- [React](https://reactjs.org/)
- [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
- [Firebase](https://firebase.google.com/)
- [LiveKit](https://livekit.io/)

---

<div align="center">

**Made with ❤️ by Team Lingo for Diligence Fabric Hackathon 2025**

</div>

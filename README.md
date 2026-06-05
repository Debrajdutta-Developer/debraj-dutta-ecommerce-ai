# Debraj Dutta E-Commerce AI Platform

🚀 **An AI-Powered E-Commerce Platform** built with modern technologies and intelligent automation.

## 📋 Overview

Debraj Dutta E-Commerce AI is a full-stack e-commerce solution featuring:
- 🤖 **AI-Powered Features**: Product recommendations, intelligent search, chatbot support
- 🛍️ **Modern E-Commerce**: Product catalog, shopping cart, checkout, order management
- 💳 **Payment Integration**: Stripe & PayPal support
- 📊 **Admin Dashboard**: Product management, analytics, order tracking
- 🔐 **Security**: JWT authentication, secure payments
- 📱 **Responsive Design**: Mobile-first approach

## 🏗️ Tech Stack

### Frontend
- **Framework**: Next.js 14+
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: MongoDB
- **ORM**: Mongoose

### AI & ML
- **LLM Integration**: OpenAI/Claude API
- **Recommendation Engine**: Python (Flask/FastAPI)
- **NLP**: Hugging Face Transformers
- **Vector Database**: Pinecone

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB
- Docker & Docker Compose
- API Keys: OpenAI, Stripe, PayPal

### Installation

#### Using Docker (Recommended)
```bash
cd docker
docker-compose up -d
```

#### Manual Setup

**Backend:**
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

**Frontend:**
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

**AI Services:**
```bash
cd ai-services
pip install -r requirements.txt
python app.py
```

### Access
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **AI Services**: http://localhost:5001

## 📚 Documentation

- [API Documentation](./docs/API.md)
- [AI Services Guide](./docs/AI_SERVICES.md)
- [Project Structure](./docs/PROJECT_STRUCTURE.md)

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

## 📄 License

MIT License - See [LICENSE](./LICENSE) file

## 👨 Author

**Debraj Dutta**
- GitHub: [@Debrajdutta-Developer](https://github.com/Debrajdutta-Developer)

---

⭐ If you find this project helpful, please give it a star!

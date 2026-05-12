# MiMo-CodeBuddy 🤖

<div align="center">

![CodeBuddy](https://img.shields.io/badge/CodeBuddy-MiMo-blue?style=for-the-badge&logo=github)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square&logo=typescript)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Intelligent Code Assistant powered by Xiaomi MiMo Large Language Model**

[Features](#features) • [Quick Start](#quick-start) • [Architecture](#architecture) • [API Reference](#api-reference) • [Contributing](#contributing)

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 💬 **Smart Chat** | Conversational AI for code questions and explanations |
| 🔍 **Code Search** | Semantic code search powered by AI |
| 📝 **Code Generation** | Generate high-quality code from natural language |
| 🐛 **Bug Analysis** | Intelligent bug detection and fixing suggestions |
| 📖 **Code Explanation** | Deep understanding of complex code logic |
| 🔄 **Refactoring** | Code optimization and modernization suggestions |

---

## 🚀 Quick Start

### Prerequisites

- Node.js >= 18.x
- npm or yarn
- CodeBuddy API Key

### Installation

```bash
# Clone the repository
git clone https://github.com/SunmayK/MiMo-CodeBuddy.git
cd MiMo-CodeBuddy

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env and add your CODEBUDDY_API_KEY
```

### Development

```bash
# Start development server
npm run dev

# Frontend: http://localhost:3000
# Backend:  http://localhost:3001
```

### Production Build

```bash
# Build for production
npm run build

# Start production server
npm start
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (React)                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Chat    │  │  Code    │  │  Search  │  │  Config  │  │
│  │  Window  │  │  Preview │  │  Results │  │  Panel   │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
└───────┼─────────────┼─────────────┼─────────────┼────────┘
        │             │             │             │
        └─────────────┴─────────────┴─────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend (Express)                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │  Routes  │  │   API    │  │  SSE     │  │   Auth   │     │
│  │          │  │  Handler │  │  Stream  │  │Middleware│     │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
└───────┼─────────────┼─────────────┼─────────────┼──────────┘
        │             │             │             │
        └─────────────┴─────────────┴─────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   External Services                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              CodeBuddy Agent SDK                        │  │
│  │         (Powered by Xiaomi MiMo Model)                  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Frontend | React + TypeScript | 18.x / 5.x |
| UI Library | TDesign | Latest |
| State Management | Zustand | Latest |
| Backend | Express.js | 4.x |
| Database | SQLite | 3.x |
| Runtime | Node.js | 18.x |

---

## 📚 API Reference

### Chat Endpoint

```http
POST /api/chat
Content-Type: application/json

{
  "message": "Explain this function",
  "context": { "code": "function hello() {...}" }
}
```

### Response (SSE Stream)

```javascript
data: {"type": "start", "sessionId": "xxx"}

data: {"type": "chunk", "content": "This function..."}

data: {"type": "end", "sessionId": "xxx"}
```

---

## 🔧 Configuration

| Variable | Description | Required |
|----------|-------------|----------|
| `CODEBUDDY_API_KEY` | Your CodeBuddy API key | ✅ |
| `PORT` | Server port (default: 3001) | ❌ |
| `NODE_ENV` | Environment mode | ❌ |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Xiaomi** - For the MiMo Large Language Model
- **CodeBuddy** - For the Agent SDK infrastructure
- **TDesign** - For the excellent UI component library

---

<div align="center">

**Made with ❤️ by the MiMo-CodeBuddy Team**

</div>

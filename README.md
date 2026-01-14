# 🚀 IdeaSphere

A full-stack project sharing platform with semantic search, OAuth authentication, and AI-powered features.

## ✨ Features

- 🔐 **OAuth 2.0 Authentication** (Google & GitHub)
- 🔍 **Semantic Search** using embeddings
- 📊 **Project Management** with filtering & pagination
- 🎨 **Modern UI** with React & Tailwind CSS
- 🤖 **AI-Powered** (Coming Soon: MCP Agents, Chatbot)

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Auth | Passport.js (OAuth 2.0) |
| AI/ML | HuggingFace Embeddings |

## 📁 Project Structure

```
IdeaSphere/
├── Frontend/    # React application
├── Backend/     # Express API server
└── AI/          # AI agents & chatbot (coming soon)
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB Atlas account
- Google/GitHub OAuth credentials

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/IdeaSphere.git

# Install Backend dependencies
cd Backend && npm install

# Install Frontend dependencies
cd ../Frontend && npm install
```

### Environment Variables

Create `Backend/.env`:
```
PORT=3000
MONGODB_URL=your_mongodb_url
GOOGLE_ID=your_google_client_id
GOOGLE_SECRET=your_google_secret
GITHUB_ID=your_github_id
GITHUB_SECRET=your_github_secret
```

### Run Development

```bash
# Terminal 1: Backend
cd Backend && npm run dev

# Terminal 2: Frontend
cd Frontend && npm run dev
```

## 🗺️ Roadmap

- [x] OAuth Authentication
- [x] Semantic Search
- [ ] MCP Agentic AI Integration
- [ ] AI Chatbot
- [ ] Real-time Collaboration

## 📄 License

MIT License

## 👤 Author

**Your Name**
- GitHub: [@your_username](https://github.com/your_username)
- LinkedIn: [Your Name](https://linkedin.com/in/your_profile)
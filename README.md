# AgentForge — Autonomous AI Software Engineering Platform

AgentForge is a full-stack, dark-first autonomous AI software engineering IDE combining multi-agent orchestration, Monaco Editor, Git integration, real-time Socket.IO telemetry, and Docker-isolated Node.js & Python execution.

## Architecture Overview

```
agentforge/
  frontend/        React + TypeScript + Vite + Tailwind + Shadcn/UI + Monaco + Zustand + Socket.IO Client
  backend/         Node.js + Express + TypeScript + Mongoose + OpenAI SDK + simple-git + Socket.IO
  docker/          Hardened runner images (Node.js & Python) + production service Dockerfiles
  docs/            ROADMAP.md and ARCHITECTURE.md
  tests/           Test suite documentation
  docker-compose.yml
```

## Specialized AI Agents

1. **Planner Agent** — Requirements analysis & dependency-ordered task planning
2. **Architect Agent** — System design, directory layouts, APIs, and schemas
3. **Developer Agent** — Multi-file code generation and workspace tool execution
4. **Debugger Agent** — Error analysis, root-cause tracing, and code patching
5. **Tester Agent** — Automated unit test generation and container test execution
6. **Reviewer Agent** — Security vulnerability and performance auditing
7. **DevOps Agent** — Production Dockerfiles and CI/CD workflow generation

Pipeline: `User Prompt → Planner → Architect → Developer → Debugger → Tester → Reviewer → DevOps`

## External Infrastructure & Credentials

AgentForge does not fake AI responses or run untrusted code on the host:

| Integration | Environment Variable | Purpose |
| --- | --- | --- |
| **MongoDB** | `MONGODB_URI` | Persists Users, Projects, Files, Agents, Tasks, Workflows, Conversations, ExecutionLogs, and GitHistory |
| **OpenAI API** | `OPENAI_API_KEY` | Powers all 7 autonomous agents, streaming chat, and editor AI actions (stored server-side only) |
| **JWT Auth** | `JWT_SECRET` | Signs and verifies API and Socket.IO authentication tokens |
| **Docker Engine** | `DOCKER_NODE_IMAGE`, `DOCKER_PYTHON_IMAGE` | Executes Node.js and Python code inside `--network=none`, memory/CPU/PID-limited containers |

## Quick Start (Docker Compose)

1. Copy `.env.example` to `.env` inside `agentforge/` and configure `OPENAI_API_KEY` and `JWT_SECRET`:
   ```bash
   cp .env.example .env
   ```
2. Build and start all services (including the isolated Node.js and Python runner images):
   ```bash
   docker compose up --build
   ```
3. Open `http://localhost:8080` in your browser.

## Local Development Setup

### Prerequisites
- Node.js >= 20
- MongoDB running locally (or MongoDB Atlas URI)
- Docker Engine (required only for running code inside isolated containers)
- OpenAI API Key (`OPENAI_API_KEY`)

### 1. Install Dependencies
```bash
cd agentforge/backend && npm install
cd ../frontend && npm install
```

### 2. Configure Backend Environment
Create `agentforge/backend/.env` using `.env.example`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/agentforge
JWT_SECRET=replace-with-a-strong-random-64-char-secret
OPENAI_API_KEY=sk-...
CORS_ORIGIN=http://localhost:5173
```

### 3. Build Runner Images (for Isolated Execution)
```bash
docker build -f docker/node-runner.Dockerfile -t agentforge-node-runner:latest ./docker
docker build -f docker/python-runner.Dockerfile -t agentforge-python-runner:latest ./docker
```

### 4. Run Backend & Frontend
```bash
# Terminal 1 (Backend)
cd agentforge/backend
npm run dev

# Terminal 2 (Frontend)
cd agentforge/frontend
npm run dev
```
Open `http://localhost:5173`.

## Verification Commands

```bash
# Typecheck backend & frontend
cd agentforge/backend && npm run typecheck
cd agentforge/frontend && npm run typecheck

# Run unit & integration tests
cd agentforge/backend && npm test
cd agentforge/frontend && npm test

# Production builds
cd agentforge/backend && npm run build
cd agentforge/frontend && npm run build
```

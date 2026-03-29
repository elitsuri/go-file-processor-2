# Go File Processor 2

> Async file processing service with Go, S3, and worker pools

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Go, Gin, PostgreSQL, Docker, Redis

## 🏗️ Architecture
Backend service with Go, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/go-file-processor-2
cd go-file-processor-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```

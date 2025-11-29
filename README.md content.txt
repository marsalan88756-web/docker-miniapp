# Docker MiniApp Lab — Node.js on Docker

**Objective:** Build a Node.js web app with Express, containerize it with Docker, and run it locally.

## Files
- `Dockerfile` — Builds the Node.js image
- `server.js` — Simple Express server
- `package.json` / `package-lock.json` — App dependencies
- `.dockerignore` — Exclude local node_modules and debug logs

## Build and Run

1. Build Docker image:
```bash
docker build -t yourdockerhubusername/node-web-app .

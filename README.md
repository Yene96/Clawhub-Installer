# ClawHub Installer

A minimalist local interface for automatically installing OpenClaw skills via ClawHub URLs.

## Overview
This application provides a graphical frontend and streaming backend for the `npx clawhub@latest install` command. It takes a ClawHub URL or skill slug, securely downloads the files into your local OpenClaw workspace cross-platform, configures dependencies, and restarts the gateway.

## Features
- **URL Installation**: Uses the official `npx clawhub` executor to install skills from slugs or OpenRouter links.
- **Live Logging**: Directly streams stdout/stderr chunks from the active child processes back to the UI interface.
- **Background Restarts**: Detaches the OpenClaw gateway daemon securely in the background upon successful installation, preventing memory blocks.
- **Auto-Setup Script**: Includes a `start.bat` file to automatically provision Node.js/Python via `winget` (Windows) if not found.

## Project Architecture
- **Frontend**: React, Vite, Framer Motion, running on `http://localhost:5173`.
- **Backend**: Node.js, Express, running on `http://localhost:3001`.

## Getting Started

### Quick Start (Windows)
Run the automated installation and build script. It will open all required servers:
```bat
start.bat
```

### Manual Setup
If you want to run the project manually or if you're on Mac/Linux:

1. Copy `.env.example` to `.env` if applying custom backend configs.
2. In the project root, run the backend:
```bash
npm install
node server.js
```
3. Run the Vite frontend:
```bash
npm run dev
```
4. Access the web interface at `http://localhost:5173`.

## How It Works
1. The React app POST requests a `/api/install-slug` payload.
2. The Node.js server extracts the correct package name and spawns a child shell process.
3. Node streams the console output of the Python `pip`/Node `npm` configurations to the browser via Transfer-Encoding.
4. When `clawhub install` exits successfully, the backend spins up an independent detached payload to restart `openclaw gateway`, applying the skill automatically.

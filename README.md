# Anant Somani — Portfolio

A personal portfolio website showcasing my background, technical skills, education, and selected software projects.

The site is served as a static website by a small [Express](https://expressjs.com/) application. Its project cards link to separate applications through routes defined in the server.

## Overview

The portfolio includes:

- An introduction and profile links
- Education and technical skills
- Featured projects with short descriptions and technology tags
- Routes to the separately hosted project applications

## Tech stack

- **Server:** Node.js and Express
- **Frontend:** HTML, CSS, and JavaScript
- **Development:** Nodemon
- **Containerization:** Dockerfile included

## Repository structure

```text
render/
├── public/
│   ├── assets/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── Dockerfile
├── package.json
├── package-lock.json
└── server.js
```

## Run locally

### Prerequisites

- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/AnantSom/render.git
cd render
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Start the server

```bash
npm start
```

By default, the server listens on port `3000`. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Development mode

To run the server with Nodemon:

```bash
npm run dev
```

## Available npm scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Express server |
| `npm run dev` | Start the server with Nodemon |

## Configuration

The server reads the `PORT` environment variable. If it is not set, it uses port `3000`.

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `3000` | Port on which the Express server listens |

Example:

```bash
PORT=4000 npm start
```

## Project routes

The server defines the following project routes:

| Portfolio route | Project |
| --- | --- |
| `/ai-mcq-generator` | AI MCQ Generator |
| `/youtube-ai-quizzer` | YouTube AI Quizzer |
| `/bookmark-manager` | Bookmark Manager |
| `/movie-hub` | Movie Hub |
| `/todo-list` | To-Do List |

Each route redirects to its corresponding project service. Those applications are maintained separately, so their availability depends on the destination services.

The server also serves the portfolio's static files from `public/` and responds to other GET routes with the portfolio's `index.html`.

## Docker

A `Dockerfile` is included in the repository. This README does not prescribe Docker build or run commands because the container configuration has not been independently validated as part of this documentation change.

## Notes

- This repository contains the portfolio site and its project redirect routes; it does not contain the source code for the linked project applications.
- No `test` script is currently defined in `package.json`.

# Local LLM Chatbot

![A chat window running on a laptop](docs/images/cover.png)

A complete chat application whose language model runs on your own machine instead of in the cloud. It has accounts, saved conversations, message limits and an admin panel, and it starts with one command.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js) ![React](https://img.shields.io/badge/React-19-20232A?logo=react) ![Django](https://img.shields.io/badge/Django-6-092E20?logo=django) ![Ollama](https://img.shields.io/badge/Ollama-Llama%203.2-111111) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## The idea

Most chat assistants send every message to an outside service. Here the model runs next to the application, so conversations stay on the machine that hosts it. The project covers everything around the model that turns it into a usable product: who can enter, what is remembered and how much each person can use it.

## What it looks like

| A conversation | Saved chats |
|---|---|
| ![A question and its answer in the chat](docs/images/chat.png) | ![List of saved chats with a search box](docs/images/chats.png) |

The interface is in Spanish. The conversation shown is a sample.

## What you can do

- Create an account, sign in and edit your profile
- Start conversations, search them, reopen them and delete them
- Ask follow-up questions, since the model receives the whole conversation each time
- See how many messages you have used and how many are left
- Manage users and reset their limits from an admin panel

## How it works

```mermaid
flowchart LR
    U[Browser] --> F[Next.js interface]
    F -->|JWT| A[Django REST API]
    A --> D[(PostgreSQL)]
    A --> O[Ollama]
    O --> M[Llama 3.2 3B]
```

1. The interface sends each message to the API with the user's token.
2. The API checks the message limit and loads the conversation so far.
3. Ollama runs the model and returns the answer.
4. The question and the answer are saved. If the model is not available, the question is discarded and the user sees a clear error.

## Run it

You need [Docker](https://www.docker.com/products/docker-desktop/) and a few gigabytes of free space for the model.

```bash
cp .env.example .env
```

Open `.env`, choose a value for `POSTGRES_PASSWORD` and `DJANGO_SECRET_KEY`, and then:

```bash
docker compose up --build
```

The first start takes a while because it downloads the model. Then open:

| What | Where |
|---|---|
| Application | http://localhost:3000 |
| API documentation | http://localhost:8000/api/docs/ |

To use the admin panel, create an administrator:

```bash
docker compose exec backend python restApi/manage.py createsuperuser
```

<details>
<summary>Run it without Docker</summary>

You need Python 3.14, [uv](https://docs.astral.sh/uv/), Node.js 20 and [Ollama](https://ollama.com). It uses SQLite, so no database server is needed.

```bash
ollama pull llama3.2:3b

cd backend
cp .env.example .env
uv sync
uv run python restApi/manage.py migrate
uv run python restApi/manage.py runserver
```

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

</details>

## Project structure

```text
backend/restApi/
  ai/            connection with the language model
  chats/         conversations, messages and limits
  users/         accounts, profiles and administration
frontend/src/
  app/           pages
  components/    reusable interface pieces
  services/      calls to the API
docker-compose.yml
```

## Limits

This is a university project meant to run on a local machine. It uses Django's development server and has very few automated tests, so it would need more work before being used in production.

## About

Team project for the course Development of Applications and Services, in the degree in Mathematical Engineering and Artificial Intelligence at Comillas ICAI.

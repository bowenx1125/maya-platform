# Mayaform

Mayaform is a classroom platform for cultural exchange. Teachers publish Agents,
Teams, and Knowledge; students chat with those Agents and take Classroom Quizzes.
Debates run a fixed four-round classroom discussion with optional Immerse 3D
(beta). The public site is [https://app.mayaform.net/](https://app.mayaform.net/).

## ▶ Watch the demo

Watch below. To download the file, open [docs/mayaform-intro.mp4](docs/mayaform-intro.mp4) and press View raw.

https://github.com/user-attachments/assets/c7a6695f-e87f-4ea0-9bfc-21c6ecbf0e7f

![Sign-in with optional research consent](docs/screenshots/login.png)

## Product map by role

The sidebar has four groups. There is no separate Admin role — only teacher and
student surfaces.

| Group     | Teacher                         | Student                         |
| --------- | ------------------------------- | ------------------------------- |
| Studyform | Agents, Teams                   | Agents, Teams                   |
| Brainform | RAG, Voices, Knowledge          | RAG, Voices                     |
| Chatform  | Chat with Agent, Chat with Team | Chat with Agent, Chat with Team |
| Classroom | Debates, Quizzes, Accounts      | Live, Quiz                      |

Record for assessments lives under Quizzes (teacher Submissions) and Quiz
(student results), not under Brainform.

![Teacher home](docs/screenshots/teacher-home.png)

## Studyform

Teachers and students create Agents and Teams. Agents have Public or Private
visibility, a name card, and an avatar — including the Egg template with an ink
drawing board. Publishing freezes an immutable Agent version. Teacher Public
Agents are visible course-wide; students can edit them but cannot delete them.

![Agent Egg avatar drawing](docs/screenshots/teacher-agent-egg.png)

![Teams](docs/screenshots/teacher-teams.png)

## Brainform

RAG holds Markdown course materials with retrieval receipts. Voices are
uploader-owned clones with Made by / Used by attribution. Knowledge (teacher
only) is the structured set of Concepts, Questions, Notes, and Graph that
teachers save, generate, or regenerate under an authorized provider manifest.

![Knowledge](docs/screenshots/teacher-knowledge.png)

![RAG](docs/screenshots/teacher-rag.png)

## Chatform

Chatform splits into **Chat with Agent** and **Chat with Team**. Replies are
text-only: the client never plays TTS after a chat turn. Ordinary chats do not
write Classroom Quiz Record rows. A Team Ruleset may still declare a formal
assessment roster; that path remains available in code beside Classroom Quiz.

![Chat with Agent](docs/screenshots/teacher-chat.png)

## Classroom Debates

Debates use four rounds: Opening, Discussion, Response, and Conclusion.
Teachers prepare Preview audio for the first three rounds; Final combines live
classroom messages. Students join through **Live** when the teacher opens the
classroom; a QR token page admits guests at `/classroom/{access_token}`.

**Immerse** is the full-screen 3D classroom (beta) at the debates-beta control
route. There is no manual barrage pause; entering Final freezes new message
collection. If voice synthesis fails, published text still stands.

![Debates list](docs/screenshots/teacher-debates.png)

![Immerse 3D classroom (beta)](docs/screenshots/teacher-immerse-beta.png)

## Classroom Quizzes

Classroom Quiz is a questionnaire domain separate from Team chat. Publishing a
paper does not open taking. Teachers use **Start evaluation** / **Pause
evaluation** for a taking window, one attempt per taking epoch, optional
exemptions with a deadline after pause, and a show/hide results switch for
students. Papers use Paper | Submissions tabs. Teachers can grade text items by
hand, opt into AI grading per text item when a provider is configured, hide an
attempt, and download a ZIP of XLSX workbooks. Settings such as
`time_limit_sec` may be stored on the document but are not enforced as a
countdown.

![Quiz Paper](docs/screenshots/teacher-quiz.png)

![Student Quiz](docs/screenshots/student-quiz-live.png)

![Student Live](docs/screenshots/student-live.png)

## Accounts and access

Accounts (roster) lists course members, display names, and groups. Teachers can
deactivate accounts, reset passwords, and temporarily Enter a student group for
a read-only visit. Students self-register into a class and group from the
sign-in page.

At password login, an optional research-consent checkbox links to the static
PDF at `/legal/learning-data-consent-v1.pdf`. Consent defaults to false and is
written or revoked only after a successful password check. Consent is recorded
per account; research-export gating is not shipped yet.

Local Demo may enable quick identity switching; production keeps Demo mode and
quick login off.

## Architecture

Local Demo is four containers behind one same-origin gateway. The browser talks
only to this platform’s REST and WebSocket APIs.

```mermaid
flowchart LR
  browser[Browser]
  gateway["Caddy :8080"]
  web[Next.js]
  api[FastAPI]
  db[(PostgreSQL)]
  files["data/ files"]
  models["LLM, embedding, TTS, voice"]
  browser --> gateway
  gateway --> web
  gateway -->|"/api and /ws"| api
  api --> db
  api --> files
  api --> models
```

- Provider URLs, keys, internal model ids, and private paths stay on the
  backend. Browser DTOs never receive them.
- PostgreSQL is the only database. Markdown and audio live under a controlled
  `data/` directory outside Git.
- Published Agent versions are immutable. Debates freeze participant Agent
  versions and Knowledge snapshots for that run.

## Tech stack

| Layer    | Choice                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------- |
| Frontend | Next.js 16, React 19, Tailwind CSS 4, neobrutalism-inspired Arcade UI; pnpm 11.19.0, Node.js 24.14.0  |
| Backend  | FastAPI, SQLAlchemy, Alembic, Pydantic; Python 3.12; uv; Agno 3.0.11 (public SDK)                     |
| Data     | PostgreSQL 16                                                                                         |
| Gateway  | Caddy 2                                                                                               |
| Models   | DashScope for chat, embedding, TTS, and voice clone; DeepL for translation; mock providers when unset |

The migration head is `0096_learning_research_consent` (`ALEMBIC_HEAD` in
`backend/app/core/db.py`). The backend migrates to that head on startup.

## Repository layout

```text
backend/          FastAPI app, Alembic migrations, pytest
frontend/         Next.js app and Vitest
contracts/        Frozen OpenAPI and WebSocket schemas
docs/             Progress, architecture, ADRs, contracts, screenshots
infra/            Caddyfile and autoheal
scripts/          Checks, local bootstrap, load tools
docker-compose.yml
docker-compose.production.yml
```

## Local Demo

You need Docker, Git, Node.js 24.14.0, pnpm 11.19.0, and uv.

```sh
git clone https://github.com/bowenx1125/maya-platform.git
cd maya-platform
pnpm install --frozen-lockfile
pnpm bootstrap:local
docker compose up -d --build --wait
```

`pnpm bootstrap:local` writes a root `.env` and
`backend/config/demo-accounts/accounts.private.md` (Git-ignored). Existing
files are left alone. Open [http://localhost:8080](http://localhost:8080).
Demo teacher credentials live only in that private catalog — do not commit
them or put them in screenshots.

New environments default to mock providers (`LLM_PROVIDER=mock` and related
flags). Students can register from the sign-in page.

| Action                               | Command                               |
| ------------------------------------ | ------------------------------------- |
| Start                                | `docker compose up -d --wait`         |
| Stop                                 | `docker compose stop`                 |
| Rebuild after code or `.env` changes | `docker compose up -d --build --wait` |
| Status                               | `docker compose ps`                   |

After the LAN address changes, refresh the classroom public origin so the QR
code and CSRF origin match the browser URL (including port):

```sh
uv run --directory backend python ../scripts/refresh_classroom_address.py
docker compose up -d --wait
```

Always `docker compose down` before `scripts/reset_demo_runtime.py` and the next
`up -d`. Reset renames the runtime directory; a stopped container can keep
writing into the quarantined copy if the old mount stays attached.

## Testing

GitHub Actions runs `.github/workflows/wave0.yml` on pull requests. It does not
read production secrets.

Run the same deterministic suite locally:

```sh
pnpm check
```

`pnpm check` requires `MAYA_TEST_POSTGRES_URL` pointing at a disposable
PostgreSQL server. Run backend tests from `backend/` so CSRF tests do not load
the repository-root `.env`.

Known flake:
`tests/test_wave3_knowledge.py::test_two_database_threads_concurrent_replace_have_one_winner`
— re-run once before treating it as a regression.

## Deployment

Production publish steps live in [AGENTS.md](AGENTS.md) (section 8) and
[docs/RELEASE_POLICY.md](docs/RELEASE_POLICY.md). Build only from a commit
already on GitHub `main`. Do not put hostnames, SSH details, or credentials in
this README.

## Related docs

- [Working agreement](AGENTS.md)
- [Product progress](docs/PROJECT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Release policy](docs/RELEASE_POLICY.md)
- [Real provider setup](docs/REAL_PROVIDER_SETUP.md)
- [OpenAPI contract](contracts/openapi-v0.1.yaml)
- [Classroom Quiz contract](docs/contracts/CLASSROOM_QUIZ_API.md)

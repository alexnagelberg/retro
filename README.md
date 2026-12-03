# Sprint Retro Board

A Next.js sprint retrospective app backed by Redis. Each board lives under a shareable session URL, with a configurable timer and four note columns: went well, needs improvement, action items, and kudos.

When creating a session, choose a timed session or **No timer**. Enable **Allow notes before starting** to prepare and edit items before a timed session begins. Untimed sessions always allow advance notes and run until someone selects **End session**. Prepared items stay on the board when the session starts.

Timed sessions without advance notes accept new notes only while the timer is running. After a session ends, new notes are closed except for action items, which can be added at any time. Existing notes can always be edited or deleted. The UI and API enforce the same collection rules.

Sessions are stored in Redis for 30 days. Boards can be exported offline with the Export PDF button, which downloads a PDF snapshot.

## Setup

Install dependencies:

```bash
npm install
```

Create an environment file:

```bash
cp .env.example .env.local
```

Start Redis locally, or point `REDIS_URL` at a hosted Redis instance:

```bash
docker run --rm -p 6379:6379 redis:7
```

Run the app:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Create a new session from the start screen, or open a shared link such as `http://localhost:3000/team-alpha-retro`.

## Scripts

```bash
npm run dev
npm run lint
npm run build
npm run start
```

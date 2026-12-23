# Discord Progress Bot

A Discord bot that walks members through a step-by-step program, asks each of them about one task at a time, tracks who has done what, and gives admins a web dashboard of everyone's progress.

- Tasks are defined in `tasks.json` (stage, question, task, instructions, optional resource link), so you can turn any course, onboarding flow or challenge into a tracked program.
- Posts the questions in the first text channel of the category you set in `CATEGORY_IDS`, and mentions the member. If you list several categories, they all go to one of them. Only that member can answer.
- After a **No**, it shows the instructions and asks again five days later.
- Admin dashboard with password login, plus a per-member progress page.
- SQLite, created automatically. No external database.

## Requirements

- Python 3.9+
- A Discord application with a bot, invited to your server with the `bot` and `applications.commands` scopes and permission to view channels, send messages and embed links

## Install

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configure

Copy `.env.example` to `.env` and fill in your Discord bot token, the category IDs to track, and a dashboard password. Set `DASHBOARD_SECRET` to any long random string, so admins stay signed in after a restart. Edit `tasks.json` with your own program steps.

```bash
copy .env.example .env
```

On macOS/Linux:

```bash
cp .env.example .env
```

Enable these intents in the Discord Developer Portal:

- Server Members Intent
- Message Content Intent, only if you want the `!start` and `!reset` commands. Turn it on there first, then set `PREFIX_COMMANDS=true` in `.env`.

## Run

```bash
python bot.py
```

## Use it

Each member starts by running `/test_deploy` in a text channel of a tracked category. The bot posts their first question, and every **Yes** brings the next one. Anyone who can use slash commands in that channel can start.

With `PREFIX_COMMANDS=true`, members with the Manage Server permission also get:

- `!start`: start their own questions
- `!reset @member`: put a member back to step 1

## Dashboard routes

Admin login:

```text
http://127.0.0.1:5000/admin/login
```

Admin dashboard:

```text
http://127.0.0.1:5000/admin
```

Member dashboard:

```text
http://127.0.0.1:5000/member?guild_id=YOUR_SERVER_ID&user_id=DISCORD_USER_ID
```

The SQLite database is created automatically when the bot starts.

The member page has no login. Anyone who can reach the dashboard and knows both IDs can open it, so keep `DASHBOARD_HOST=127.0.0.1` unless you put your own login in front.

## Known limits

- Buttons on questions sent before a restart stop working. The member can run `/test_deploy` again to get the question back.
- There is no command yet that starts the questions for someone else.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to set it up, test a change and send a pull request.

## License

MIT. See [LICENSE](LICENSE).

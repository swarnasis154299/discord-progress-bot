# Contributing to discord-progress-bot

Thanks for helping. The bot walks members through a list of steps and shows admins how everyone is doing. I read every issue and pull request myself.

**Not sure where to start?** Open an issue and tell me what you want to change. For anything bigger than a small fix, please do that before you write code, so your time isn't wasted.

## Set it up

Follow the [README](README.md) with your own Discord bot and a test server that has at least one category with a text channel.

## Test a change

There is no automated test suite yet.

1. Run `python bot.py` and wait for `Logged in as ...`.
2. Run `/test_deploy` in a channel of a tracked category, then answer **Yes** and **No**.
3. Open `http://127.0.0.1:5000/admin`, sign in, and check that the answers show up.

The bot waits five days after a **No** before it asks again. To test that part, set `WAIT_DAYS = 0` in `bot.py` and `CHECK_INTERVAL_SECONDS=10` in `.env`, and don't commit either.

## How the code is laid out

Everything is in `bot.py`: the database helpers, the Discord questions and commands, then the Flask dashboard. The steps themselves live in `tasks.json`.

Never put tokens, keys, `.env` files or real member data in an issue or pull request. For security problems, see [SECURITY.md](SECURITY.md).

## Send a pull request

1. Fork this repo and make a branch: `git checkout -b short-name-of-the-change`.
2. Keep it to one change. Two fixes are easier to review as two pull requests.
3. Run the checks above and say in the pull request what you ran and what you saw.
4. Update the README if a command, setting or default changes.

If you used an AI tool, that's fine. Please read and test the result yourself first, because I'll ask you about it.

By contributing, you agree that your work is released under this project's [MIT license](LICENSE).

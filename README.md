# Triviapoor Discord Bot

A Discord bot that asks multiple-choice trivia questions using the Open Trivia Database API. Players can choose a category and difficulty, answer a question, and check their correct and incorrect answer totals.

## Features

- Trivia questions by category and difficulty
- Four multiple-choice answers per question
- Correct and incorrect answer tracking
- SQLite database storage
- Questions retrieved from the Open Trivia Database

## Commands

- `$trivia` — starts a trivia round; the bot asks you to choose a category and difficulty.
- `$trivia <category> <difficulty>` — starts a round with those choices. For example: `$trivia science easy`
- `$points` — shows your answer totals.
- `$points @user` — shows another user's totals.

Available categories include `general`, `books`, `film`, `music`, `television`, `video games`, `science`, `comp sci`, `mathematics`, `mythology`, `sports`, `geography`, `history`, `politics`, `art`, `celebrities`, `animals`, `vehicles`, `anime & manga`, and `cartoon & animation`.

Difficulties: `easy`, `medium`, or `hard`.

## Requirements

- Python
- A Discord bot token
- The Python packages `discord.py`, `requests`, and `python-dotenv`

Install the packages with:

```bash
python -m pip install discord.py requests python-dotenv
```

The bot also uses `os`, `random`, `html`, and `sqlite3`. These are included with Python and do not need to be installed separately.

## Configuration

Create a `.env` file in the project folder:

```env
DISCORD_TOKEN=your_bot_token_here
```

In the Discord Developer Portal, enable the **Message Content Intent** for your bot, since it reads command arguments and player replies.

## Run

Start the bot with:

```bash
python main.py
```

Replace `main.py` with the name of your Python file if it’s different. The SQLite database file is created automatically when the bot starts.

## How It Works

The bot requests a question from the Open Trivia Database, shuffles the answer choices, and waits for the player to respond. It stores each user's correct and incorrect answer counts in a local SQLite database.

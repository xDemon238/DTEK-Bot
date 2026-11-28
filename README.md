# DTEK Bot

A Telegram bot with the power outage schedule: an hourly chart on a button, alerts when the schedule changes and reminders before outages. It runs on my Orange Pi.

It replaced the first version, [DTEK-Schedule-Parser](https://github.com/xDemon238/DTEK-Schedule-Parser). The code of this version is not published: this page only describes the project.

## Features

- Schedule from the public Yasno API for any outage group, for today and tomorrow.
- Hourly chart with the current hour highlighted: whether the power is on right now, when it changes and how long is left.
- Each member picks one or more groups and switches between them with buttons.
- Checks the schedule every few minutes and tells members when it changes.
- Reminds members before an outage.
- Tells the admin when Yasno stops responding and when it is back. Meanwhile members see the last known data.
- Private: strangers get no reply. The admin gets a card with their details and decides whether to let them in.
- The admin sets the check interval and the reminder lead time right in the bot.

## How it works

- It runs as a systemd service on an Orange Pi Zero 3. After a power cut the service waits for the clock to sync, because the board has no RTC battery and the reminders depend on the time.
- If the bot crashes, it is back in 15 seconds. Memory is capped at 300 MB and the CPU priority is lowered, so the other bots on the board keep running. The whole system is read-only for the bot except its own folder.
- aiogram is pinned at 3.28: newer versions use 30 to 65 MB more memory, which matters on a 2 GB board.
- All data is in one file that is written atomically, so a power cut in the middle of a write cannot corrupt it.
- All bot texts are in one file and reload without a restart. A broken line falls back to the default text, and the admin gets a report.

## Tech stack

- Python 3.10+
- aiogram 3.28: Telegram Bot API
- Yasno API: schedule source
- systemd on Armbian (Orange Pi Zero 3)

## How it was made

I built it together with an AI assistant (Claude): I set what the bot should do and how, tested it through real outages and run it on my Orange Pi. Most of the code was written by the AI.

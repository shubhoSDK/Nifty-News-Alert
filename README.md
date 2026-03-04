"""
nifty_news_alert.py - India Market News Alert System
Pops up Windows notifications for ALL news that can move Nifty/Sensex.

SETUP (run once):
    pip install win10toast feedparser requests
    (tkinter is built into Python — no install needed)

TELEGRAM SETUP (one time — 2 minutes):
    Step 1: Message @BotFather on Telegram → /newbot → get BOT_TOKEN
    Step 2: Message your new bot → then open:
            https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
            → copy your chat_id from the JSON
    Step 3: Paste both below in TELEGRAM CONFIG section

RUN:
    python nifty_news_alert.py           # live mode
    python nifty_news_alert.py --test    # test all popups
    python nifty_news_alert.py --tgtest  # test Telegram only
"""

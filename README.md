# HTBot

Automated DOGEUSDT futures bot. It stores hourly candles in PostgreSQL, watches for three candles in a row of the same color, and opens a single market position on [CoinCatch](https://www.coincatch.com/) with a fixed stop-loss and take-profit. Scheduling runs through Celery and Redis.

Candle history comes from the Bitget spot API. Orders are sent to CoinCatch. The bot keeps at most one open position.

## Strategy

`Database/tasks.py` runs two steps on each beat:

1. **Close check.** If a position is open, the bot tries to modify the existing stop-loss at the same trigger price. CoinCatch code `43020` means that order can no longer be changed, so the bot treats the position as closed, clears the remote order id, and moves `timestamp_cursor` forward so the same candles do not open a new trade.
2. **Entry.** If no position is active, the bot pulls new `DOGEUSDT` 1-hour candles, saves them, and walks backward from the latest candle.
   - Three red candles in a row (`close < open`) open a short.
   - Three green candles in a row (`close >= open`) open a long.
   - Size is about 50 USDT (`quantity = 50 / mark price`).
   - Take-profit is 8% in favor of the position. Stop-loss is 1% against it.

A doji (`open == close`) counts as green.

`Strategies/Indicators.py` can compute RSI from stored candles. That indicator is not part of the live entry rule. `Plan.txt` notes a hammer pattern for longs; that pattern is not implemented.

## Stack

- Python 3.12
- Django 5.2 (admin is the only web UI)
- PostgreSQL
- Celery 5 with `django-celery-beat` (schedule lives in the database)
- Redis on `localhost:6379` (broker and result backend)
- CoinCatch mix API for orders, Bitget for candles

## Project layout

```
HTBot/                  Django project (settings, Celery app, admin URL)
Database/               Models, CoinCatch client on PositionManager, Celery tasks
ExchangeAPI/            Bitget candle fetch and persistence
Strategies/             RSI indicator
main.ipynb              Notebook experiments
check_strategy.ipynb    Strategy checks
```

## Setup

PostgreSQL and Redis need to be running locally. Redis is expected at `redis://localhost:6379/0`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` in the project root. `HTBot/settings.py` loads it with `python-dotenv`.

```
DB_NAME=htbot
DB_USER=htbot
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=5432
```

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

In Django admin (`/admin/`):

1. Create one `PositionManager` row with the CoinCatch API key, secret, and passphrase. `PositionManager.objects.get()` expects exactly one row.
2. Seed `DOGEUSDT` 1-hour candles before the first live run. `CandleAgent.fetch_future_candles()` returns nothing when that symbol and interval are missing from the database. `ExchangeAPI/APICallManager.py` can backfill a range through `fetch_candles_range`.
3. Add a Periodic Task for `Database.tasks.my_task`. That task checks the open position, then looks for a new entry. Beat reads its schedule from the database, not from code.

## Run the worker

From the project root, with the virtualenv active and Redis up:

```bash
celery -A HTBot worker -l info
celery -A HTBot beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

## Notes

- API credentials are stored on the `PositionManager` row. Do not commit `.env` or a database dump.
- The bot places real market orders when the three-candle rule matches and no position is marked active.
- `settings.py` ships with `DEBUG = True` and `ALLOWED_HOSTS = ["*"]`. Change both before exposing the admin to a network.

# UNKOWN LOOTERS OTP Bot

Channel: https://t.me/UNKOWN_LOOTERS

## Railway deploy

1. New Project → Deploy from GitHub / upload this folder
2. Set start command / use Procfile: `python ZYRO_FINAL.py`
3. Optional env:
   - BOT_TOKEN
   - ADMIN_IDS=6361596911
4. Railway service type: **Worker** (not Web) — long polling
5. If you use Web service, disable HTTP healthcheck or add a dummy port

## Local

```bash
pip install -r requirements.txt
python ZYRO_FINAL.py
```

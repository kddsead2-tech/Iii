# Telegram Admin Control Bot

## Deploy on Railway

1. Shko te [railway.app](https://railway.app) dhe krijo llogari
2. Kliko **New Project** → **Deploy from GitHub Repo** (ose ngarko ZIP direkt)
3. Shto variablat e mjedisit (Environment Variables):
   - `TELEGRAM_BOT_TOKEN` — tokenin nga @BotFather
   - `TELEGRAM_ADMIN_ID` — ID-në tënde Telegram
4. Railway do e deployjë automatikisht

## Funksionet

- **Admins** — Menaxho adminët (shto/fshi/modifiko/shiko)
- **Bots** — Shto/fshi bot me token dhe admin ID
- **Accounts** — Shiko llogaritë
- **Get Key User** — Cilët adminë marrin çelësat
- **Banned Users** — Ban/unban përdorues
- **Broadcast** — Dërgo mesazhe të gjithëve
- **Admin Broadcast** — Dërgo mesazhe vetëm adminëve
- **Reset Service** — Rivendos shërbimin
- **Time Control** — Kontrollo orarin e botit
- **Language** — Ndrysho gjuhën

## Shto bot të ri

Shkruaj `/start` dhe kliko **Bots** → **Add Bot**. Vendos:
- Token e botit të ri
- Admin ID për atë bot

Boti i ri do të startojë automatikisht dhe rri on 24/7 falë Railway.

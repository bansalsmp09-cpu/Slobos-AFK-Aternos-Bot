# Bansal SMP

Minecraft bot for the Bansal SMP Aternos server, by Bhuvesh Bansal.

The bot joins `BansalSMP.aternos.me`, logs in, and stays on the server. It stands still until the server accepts the login, then uses small anti-afk actions. If the server says to wait before logging in again, the bot waits out that timer before it connects.

## Run

```bash
npm install
npm start
```

On Vercel, deploy this repo as one production project in a single region. A second instance joins from another address and the server rejects it with a login wait.

Server address, port, and account settings are in `settings.json`.

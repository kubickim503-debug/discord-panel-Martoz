# discord-panel-Martoz
Strona do zarządzania 
import os
from urllib.parse import urlencode

import httpx
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse

app = FastAPI()

DISCORD_CLIENT_ID = os.environ.get("DISCORD_CLIENT_ID", "1573529129972666541").strip()
GUILD_ID_1 = os.environ.get("GUILD_ID", "1575095402603225218").strip()
GUILD_ID_2 = os.environ.get("SECOND_GUILD_ID", "").strip()  # Wpisz ID 2. serwera w Environment lub tutaj

DISCORD_CLIENT_SECRET = os.environ["DISCORD_CLIENT_SECRET"].strip()
DISCORD_TOKEN = os.environ["DISCORD_TOKEN"].strip()
REDIRECT_URI = os.environ["REDIRECT_URI"].strip()

ALLOWED_ROLE_IDS = {
    # Serwer 1
    "1575282914927579268",  # Zarząd
    "1575282916521541703",  # Kierownik / asystent serwera
    "1575095539979128874",  # HighStaff
    "1575285341475180584",  # Rada administracyjna
    "1575095541522763826",  # Rada nadzorcza
    "1575100884906676255",  # OWNER
    # Serwer 2
    "1575623116074262640",  # Zarząd / OWNER (2. serwer)
    "1575623124588691587",  # High Staff (2. serwer)
    "1575623129605087232",  # Rada Administracyjna (2. serwer)
    "1575623131912077463",  # Rada Nadzorcza Administracji (2. serwer)
}

extra_role = os.environ.get("REQUIRED_ROLE_ID", "").strip()
if extra_role:
    ALLOWED_ROLE_IDS.add(extra_role)


async def user_has_allowed_role(client: httpx.AsyncClient, user_id: str, guild_id: str) -> bool:
    if not guild_id:
        return False
    resp = await client.get(
        f"https://discord.com/api/guilds/{guild_id}/members/{user_id}",
        headers={"Authorization": f"Bot {DISCORD_TOKEN}"},
    )
    if resp.status_code != 200:
        return False
    roles = {str(r) for r in resp.json().get("roles", [])}
    return bool(roles & ALLOWED_ROLE_IDS)


@app.get("/", response_class=HTMLResponse)
async def home():
    params = urlencode(
        {
            "client_id": DISCORD_CLIENT_ID,
            "redirect_uri": REDIRECT_URI,
            "response_type": "code",
            "scope": "identify",
        }
    )
    login_url = f"https://discord.com/api/oauth2/authorize?{params}"
    return f"""
    <html>
      <body style="font-family: Arial, sans-serif; text-align: center; margin-top: 80px;">
        <h2>Panel weryfikacji roli Discord</h2>
        <a href="{login_url}" style="padding: 12px 24px; background: #5865F2; color: white; text-decoration: none; border-radius: 6px;">
          Zaloguj przez Discorda
        </a>
      </body>
    </html>
    """


@app.get("/callback", response_class=HTMLResponse)
async def callback(code: str, request: Request):
    async with httpx.AsyncClient() as client:
        token_resp = await client.post(
            "https://discord.com/api/oauth2/token",
            data={
                "client_id": DISCORD_CLIENT_ID,
                "client_secret": DISCORD_CLIENT_SECRET,
                "grant_type": "authorization_code",
                "code": code,
                "redirect_uri": REDIRECT_URI,
            },
            headers={"Content-Type": "application/x-www-form-urlencoded"},
        )
        token_resp.raise_for_status()
        access_token = token_resp.json()["access_token"]

        user_resp = await client.get(
            "https://discord.com/api/users/@me",
            headers={"Authorization": f"Bearer {access_token}"},
        )
        user_resp.raise_for_status()
        user = user_resp.json()
        user_id = str(user["id"])
        username = user.get("username", "użytkownik")

        ok_1 = await user_has_allowed_role(client, user_id, GUILD_ID_1)
        ok_2 = await user_has_allowed_role(client, user_id, GUILD_ID_2)

        if not (ok_1 or ok_2):
            return HTMLResponse(
                f"<h3>Cześć {username}, brak dostępu lub nie masz wymaganej roli na żadnym z serwerów.</h3>",
                status_code=403,
            )

        return HTMLResponse(
            f"<h2>Dostęp przyznany!</h2><p>Witaj w panelu, <b>{username}</b>.</p>"
        )

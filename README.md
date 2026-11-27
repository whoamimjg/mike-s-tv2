# Mike TV

A private, good-looking home screen for a family TV. It runs as a small local
web server (Python) and is shown full-screen on the TV. In use, it's a clean
grid of your streaming apps plus a "Continue Watching" row pulled from your own
Stremio account. When the TV sits idle, it fades into an **ambient dashboard** —
a big clock, the weather, and the week's dinners — like a Skylight frame.

Nothing is installed on the TV and nothing about the TV itself is changed.

## What it does

- **App grid** of your streaming services (opens the real site)
- **Continue Watching** row with real posters and resume progress, from your
  Stremio library
- **Ambient dashboard** when idle: clock, date, weather, and this week's meals
- **Remote control** three ways: your LG remote over HDMI-CEC, a phone over a
  QR code, or any USB arrow-key remote
- **Meal planner** you edit from your phone; it shows up on the ambient screen
- Three background themes, switchable live from on-screen Settings
- Choose which apps show and in what order

## How it's meant to run

The intended setup: a Proxmox box drives the TV over HDMI and **boots straight
into the UI full-screen** (a Chromium kiosk). The LG remote controls it over
the HDMI cable. See `deploy/kiosk/` for that, and `deploy/CONTAINER_SETUP.md`
for running the server itself as a service.

## Try it locally first

```bash
./run.sh
```

Then open `http://localhost:4950` in a browser, or
`http://<this-machine's-LAN-IP>:4950` from the TV/phone.

## Connect Stremio (for Continue Watching)

Run this once on the box that runs Mike TV. It trades your Stremio login for a
token and stores **only the token** in `data/secrets.json` (gitignored). Your
password is never written to disk.

```bash
python3 scripts/stremio_login.py
```

Continue Watching fills in within about two minutes. Settings shows the
connection status.

## Meals from your recipe manager (Google Calendar)

Mike TV can show the week's dinners on the ambient screen, pulled straight from
a Google Calendar your recipe manager writes to. It reads the calendar's
**secret iCal address** (read-only, no Google login or API keys).

1. In Google Calendar (web): Settings -> pick the calendar your recipe manager
   writes meals to -> **Integrate calendar** -> copy the **Secret address in
   iCal format**.
2. On your phone, open the Mike TV remote page -> **Meals** tab -> check
   **Pull meals from Google Calendar**, paste that URL, and Save.
3. If meals share a calendar with other events, set the optional title filter
   (e.g. `Dinner`) so only meal events show. A dedicated meal calendar needs no
   filter.

Leave the toggle off to plan meals by hand on the same Meals tab instead. The
iCal URL is stored only in `data/secrets.json` (gitignored).

## Background photos (Google Photos shared album)

The ambient screen can rotate through a Google Photos album behind the clock,
like a photo frame. Google's API no longer allows reading your albums
unattended, so this reads a **shared album link** instead (no login, no keys).

1. In Google Photos, open the album -> Share -> **Create link**, and copy it.
2. On your phone, open the Mike TV remote -> **Photos** tab -> check the box,
   paste the link, set seconds-per-photo, and Save. The status shows how many
   photos were found.

Add photos to the album anytime and they show up on the TV within ~30 minutes
(the feed is cached). The link is stored only in `data/secrets.json`. Note this
reads Google's public shared-album page, so a future change on Google's side
could require a small update here.

## Remote control

- **LG remote (recommended):** needs HDMI-CEC. Most PC GPUs don't carry CEC, so
  this usually means a small USB-CEC adapter (Pulse-Eight, ~$40). Setup and the
  honest hardware notes are in `deploy/kiosk/README.md`.
- **Phone:** open Settings on the TV and scan the QR code. The phone page also
  has the **Meals** tab for planning dinners.
- **USB remote:** any "air-mouse" style remote whose arrow keys / Enter / Esc
  work needs no setup at all.

### TV input, volume, and power setup

The phone remote’s **INPUT** button selects **PC**, **HDMI 2**, **HDMI 3**, or
**Live TV** on `media_player.living_room_tv_new`. **VOL −**, **Mute**, and
**VOL +** send LG webOS remote button presses to that same TV. **Power** toggles
the TV through Home Assistant. Powering on requires a configured
[LG webOS wake automation](https://www.home-assistant.io/integrations/webostv/#turning-on-the-tv-from-home-assistant).
Set these environment
variables on the Mike TV server before starting it:

- `MIKE_TV_HA_URL` is the Home Assistant base URL, preferably HTTPS, without `/api`.
- `MIKE_TV_HA_TOKEN` is a Home Assistant long-lived access token with access to the TV entity.

For the bundled systemd service, put the two `NAME=value` entries in a
root-owned environment file with mode `0600`. Add
`EnvironmentFile=/path/to/that/file` under `[Service]` in a
`sudo systemctl edit mike-tv` override, then restart `mike-tv`. Keep the
environment file outside the repository. The token is used on the server
for the [Home Assistant REST call](https://contributors.home-assistant.io/core/internals/rest-api/#post-apiservicesdomainservice).
Keep the remote reachable only from your trusted network.

**Open Mike’s TV** launches the Mike TV Android app on the Google TV Streamer
and selects HDMI 2 on the LG. Install a Mike TV Android build that handles
`miketv://open`, then pair the Streamer with Home Assistant’s
[Android TV Remote integration](https://www.home-assistant.io/integrations/androidtv_remote/).
Set `MIKE_TV_HA_STREAMER_REMOTE` to the integration’s Streamer `remote.*` entity ID
in the same environment file and restart Mike TV.

## Project layout

```
server.py              the web server (aiohttp)
scripts/stremio_login.py   one-time Stremio token setup
templates/             the TV page (home) and the phone-remote page
static/                CSS and JS for both pages
data/config.json       your settings (theme, apps, order, meals) — gitignored
data/secrets.json      Stremio token — gitignored
deploy/                systemd unit + container setup notes
deploy/kiosk/          boot-into-UI kiosk + LG-remote (CEC) setup
```

<p align="center"><img src="assets/banner.svg" alt="LomboVisa" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/github/license/Lombo-Forge/lombo-visa"></a>
  <a href="https://github.com/Lombo-Forge/lombo-visa/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-visa/ci.yml?branch=main&label=CI"></a>
  <a href="https://github.com/Lombo-Forge/lombo-visa/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-visa/codeql.yml?branch=main&label=CodeQL"></a>
  <a href="https://github.com/Lombo-Forge/lombo-visa/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-visa?include_prereleases"></a>
  <img alt="Python 3.12+" src="https://img.shields.io/badge/python-3.12%2B-blue">
  <a href="https://ko-fi.com/datlombardo"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white"></a>
</p>

# LomboVisa

Watches a Jellyfin server for new sign-ins and, if one comes from a country you did not list, tells you and (when you turn that on) signs that device out again. People who are travelling get a "travel window" first. If anything is unclear, it lets the sign-in through.

## Two modes: pick one, or use both

| | **Session mode** (`lombo-visa run --loop`, the default) | **Gateway mode** (`lombo-visa gateway`, optional) |
|---|---|---|
| When it acts | **After** Jellyfin accepted the sign-in. It polls the session list. | **Before** the sign-in exists: a foreign sign-in is refused with a 403 and never reaches Jellyfin. |
| A correct password used from abroad | Works for up to one interval (60 s by default), then the device is signed out. | Refused straight away. |
| What you set up | Nothing but the container and an API key. | Your reverse proxy must send Jellyfin's **sign-in paths only** to the gateway (Caddy and nginx examples in [examples/](examples/)), and must tell it the real client address. |
| If it stops | Jellyfin carries on as before. | Sign-ins sent through it fail until it is back (everything else is untouched). |
| Needs the API key | Yes | Only to look up who a typed name is (and it falls back to the name without it) |

Both use the same country database, home countries, travel windows and settings, and both fail open: when either cannot decide, it lets the sign-in through. A gateway that
has stopped is different: sign-ins sent to it fail unless your proxy falls back to Jellyfin, as the Caddy example does.
The gateway
refuses nothing until you set **both** `LOMBO_VISA_DRY_RUN=false` and `LOMBO_VISA_GATEWAY_MODE=enforce`; with dry run on it
only logs what it would have refused. **Keep your reverse proxy's rate limits and Jellyfin's own lockout switched on in either
mode:** neither stops password guessing. Security notes for the gateway and the audit log: [docs/security.md](docs/security.md).

> **Status: early.** The gateway runs on one live server (Jellyfin 12.4 behind Caddy) and has been tried from another country. It has not been tried with nginx or confirmed with phone or TV apps, and there has been **no independent security review**. [docs/security-review.md](docs/security-review.md) is the author's own threat model and a checklist to tick before trusting it. Keep it in dry-run mode until you have read that review and the decisions look right.

```text
$ lombo-visa plan
alice on Pixel 8 (Jellyfin Android) from DE: deny -> would end it
bob on Living room TV (Jellyfin Android TV) from US: allow-home
```

## Contents

- [Two modes](#two-modes-pick-one-or-use-both)
- [What it does and does not do](#what-it-does-and-does-not-do)
- [Install in a minute](#install-in-a-minute)
- [Commands](#commands)
- [Settings](#settings)
- [Gateway mode](#gateway-mode)
- [Self-service travel](#self-service-travel)
- [Audit log](#audit-log)
- [What stays the same in 1.x](#what-stays-the-same-in-1x)
- [What is not verified](#what-is-not-verified)
- [Travel windows](#travel-windows)
- [FAQ](#faq)
- [Credits](#credits)
- [Go further](#go-further)
- [Contributing and licence](#contributing-and-licence)

## What it does and does not do

It polls Jellyfin's list of signed-in sessions (`GET /Sessions`) every minute. A session it has not seen before is a **new sign-in**. For each one it looks up the country of the address Jellyfin recorded:

| Where it is from | Result |
|---|---|
| Your own network, or a country in `HOME_COUNTRIES` | allowed, remembered |
| A foreign country, and the person has a travel window for it | allowed, remembered |
| A foreign country, no window | **denied**: logged; with `DRY_RUN=false` an alert is sent; with `BLOCK_SESSIONS=true` the device is signed out |
| Cannot tell (no database, address not in it, odd address, or a code such as `ZZ` that is not a country) | allowed, remembered (so it is never ended later), and mentioned |

Three stages, so you can trust it step by step: **dry run** (default: prints what it would do; sends and ends nothing, but `run` still records sessions in its state file, only `plan` writes nothing), **alerts only** (`DRY_RUN=false`), **blocking** (`DRY_RUN=false` and `BLOCK_SESSIONS=true`).

**Important limits, stated plainly:**

- Session mode (this section) reacts **after** Jellyfin accepted the sign-in. The new session lives until the next round (60 seconds by default). It does not stop password guessing; it limits what a correct password used from abroad can do. Keep your reverse proxy's rate limits and Jellyfin's own lockout on. [Gateway mode](#gateway-mode) closes that gap at the price of a proxy setup.
- Sessions that already exist keep working anywhere. A device that was allowed once is never judged again.
- It sees the address **Jellyfin** records. Behind a reverse proxy Jellyfin must be told to trust the proxy, or every address looks like your own network. `doctor` warns about that.
- VPN users appear in the country of their VPN exit.

What it **never** does: delete or change users, passwords or policies; touch libraries or media; end a session that is already known; end anything when the country is unknown, when the database is missing, or when more than `MAX_BLOCKS_PER_ROUND` different accounts are denied in one round (a safety stop for setup mistakes); block an account in `EXEMPT_USERS`; sit in the path of your traffic (if it stops, Jellyfin carries on as before).

More in [docs/integrate.md](docs/integrate.md) (building it into your own dashboard), [docs/how-it-works.md](docs/how-it-works.md) and [docs/security-review.md](docs/security-review.md).

## Install in a minute

1. In Jellyfin, open Dashboard > API Keys and create a key for LomboVisa.
2. Copy `.env.example` to `.env`; fill in the URL, the key and `LOMBO_VISA_HOME_COUNTRIES` (for example `US,CA`).
3. Make the data folder writable for the container user and start it:
   ```sh
   mkdir data && sudo chown 999 data
   docker compose -f compose.example.yaml up -d
   docker compose -f compose.example.yaml exec lombo-visa lombo-visa geoip update
   docker compose -f compose.example.yaml exec lombo-visa lombo-visa doctor
   ```
4. Read what it decides for a few days: `docker compose -f compose.example.yaml logs lombo-visa`, or `lombo-visa plan`.
5. When the decisions look right, set `LOMBO_VISA_DRY_RUN=false` (alerts), later `LOMBO_VISA_BLOCK_SESSIONS=true` (sign-outs).

Setup details, including making Jellyfin see real client addresses behind a proxy: [docs/setup.md](docs/setup.md).

## Commands

| Command | What it does |
|---|---|
| `lombo-visa doctor` | Checks settings, Jellyfin, the key, the session list, the country database and the state file. Exit code 1 if something fails. |
| `lombo-visa plan` | Shows what the next round would do. Never changes anything. |
| `lombo-visa run [--loop]` | Does it. `--loop` repeats every `LOMBO_VISA_INTERVAL_SECONDS`. The first run only records the sessions and signed-in devices that exist. |
| `lombo-visa travel add NAME DAYS [--country CC]` | Let a person sign in from abroad, starting now. |
| `lombo-visa travel list` / `revoke ID` | Show or end windows. |
| `lombo-visa geoip update [--force]` | Download the country database. Monthly is enough. |
| `lombo-visa gateway` | Optional second mode: a small server that refuses sign-ins from abroad before Jellyfin sees them. See [Gateway mode](#gateway-mode). |
| `lombo-visa audit [--last N] [--user NAME]` | Shows the decision log (needs `LOMBO_VISA_AUDIT_FILE`). |
| `lombo-visa api` | Optional: a token-guarded local API so a page service (such as Shelf) can let a signed-in person open their own travel window. Off unless `LOMBO_VISA_API_TOKEN` is set. See [Self-service travel](#self-service-travel). |

## Settings

Everything is an environment variable with the `LOMBO_VISA_` prefix, listed with defaults in [.env.example](.env.example). A bad value, or a name that is not a setting (a typo such as `EXEMPT_USER`), stops the app at start-up and names the variable.

The gateway settings are `LOMBO_VISA_GATEWAY_MODE` (`off`, `log` (default) or `enforce`), `LOMBO_VISA_GATEWAY_BIND` (default `127.0.0.1:8099`), `LOMBO_VISA_GATEWAY_UPSTREAM` (default: the Jellyfin address), `LOMBO_VISA_GATEWAY_MESSAGE` (the refusal text) and `LOMBO_VISA_TRUSTED_PROXIES`; the audit log is `LOMBO_VISA_AUDIT_FILE`. The self-service travel API has `LOMBO_VISA_API_TOKEN` (empty = off), `LOMBO_VISA_API_BIND` (default `127.0.0.1:8097`), `LOMBO_VISA_SELF_MAX_DAYS` (default 14) and `LOMBO_VISA_SELF_COOLDOWN_DAYS` (default 30).

## Gateway mode

`lombo-visa gateway` is a small HTTP server for **Jellyfin's sign-in paths only**: password sign-in (`/Users/AuthenticateByName`), Quick Connect sign-in (`/Users/AuthenticateWithQuickConnect`) and the older `/Users/{id}/Authenticate`, with or without the `/emby` or `/mediabrowser` prefix. Anything else gets a 404; it is not a general proxy.

For each sign-in it works out the client's country (same database, same `LAN_SUBNETS` rule, same travel windows as session mode). Allowed: the request goes to Jellyfin as it came and Jellyfin's answer comes back untouched. Refused (`enforce`, `DRY_RUN=false`, foreign country, no window): a plain 403 with a short JSON message, and Jellyfin never sees the password. Every doubt lets the sign-in through: no database, unknown address, unreadable windows, mode `off` or `log`.

1. Put the gateway beside Jellyfin (see [examples/compose.gateway.yaml](examples/compose.gateway.yaml)), reachable only by your reverse proxy.
2. Set `LOMBO_VISA_TRUSTED_PROXIES` to the proxy's address or network. The client address is read from `X-Forwarded-For` **only** when the connection comes from there; from anyone else the header is ignored.
3. Send the sign-in paths to the gateway and everything else to Jellyfin: [examples/Caddyfile](examples/Caddyfile) or [examples/nginx.conf](examples/nginx.conf).
4. Jellyfin must trust the gateway like it trusts your proxy (Known proxies), so it still records real addresses.
5. Run `lombo-visa doctor`, then watch the log in the default mode `log` (decides and records, always forwards). Only then set `LOMBO_VISA_DRY_RUN=false` and `LOMBO_VISA_GATEWAY_MODE=enforce`.

The gateway knows Jellyfin's sign-in paths at the root only: a Jellyfin served under a base URL (such as `/jellyfin`) is not supported and its sign-ins would get a 404.

Limits: 64 KiB request bodies, 64 headers, short timeouts, 64 connections at once, no redirects followed. Bodies, passwords, tokens and addresses are never logged.

## Self-service travel

Optional, and **off by default**. Normally an admin runs `lombo-visa travel add`. With `lombo-visa api` a person can open their own window from a page, with limits. Visa has no page of its own: a page service calls it, for example the [Shelf](https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf) plugin for Jellyfin (Shelf's side is documented in Shelf).

1. Set `LOMBO_VISA_API_TOKEN` to a long random value (`openssl rand -hex 32`) and give the same value to the calling service. Run `lombo-visa api` beside Jellyfin; it listens on `127.0.0.1:8097` unless `LOMBO_VISA_API_BIND` says otherwise, and only that service should be able to reach it.
2. The service sends `Authorization: Bearer <token>` and, **from the user it has verified, never from the browser**, `GET /v1/travel/{user_id}` (is a window open, when may a new one be made) or `POST /v1/travel` with `{"user_id": "...", "days": 7}`.
3. Visa asks Jellyfin who that is and opens a window for any foreign country, starting now, only when: the person exists and is not an administrator, `days` is 1 to `LOMBO_VISA_SELF_MAX_DAYS`, they have no window open or upcoming, and `LOMBO_VISA_SELF_COOLDOWN_DAYS` days have passed since their last self-opened window **ended** (0 = no wait; `LOMBO_VISA_SELF_COOLDOWN_FROM=start` counts from when it was made). Anything else is refused with a plain message the person can read.
4. Like everything else here, `LOMBO_VISA_DRY_RUN=true` (the default) makes it answer without writing anything.

Whoever holds the token can open a window for any non-administrator, so treat it like the Jellyfin key. The exact calls are in [docs/contracts.md](docs/contracts.md), the safety notes in [docs/security.md](docs/security.md), and `lombo-visa doctor` explains the state it is in.

## Audit log

Set `LOMBO_VISA_AUDIT_FILE=/data/audit.jsonl` and every decision of both modes adds one line: time, mode (`session` or `gateway`; `api` for self-service windows), decision, country, user and a keyed hash of the address (the address itself is never stored; the key is made beside the file, mode 0600). The file moves to `audit.jsonl.1` at 5 MiB. Read it with `lombo-visa audit --last 20 --user alice` when someone asks "why was I blocked?". Gateway decisions are `allow-home`, `allow-window`, `exempt`, `unknown`, `deny` (refused) and `would-deny` (only logged); session mode uses its own verdict names.

## What stays the same in 1.x

The command names and their options, the `LOMBO_VISA_*` setting names and what they mean, the travel API in [docs/contracts.md](docs/contracts.md), the admin API in [docs/integrate.md](docs/integrate.md) (`/v1/admin/windows` and its `last7` counts) and the default ports (gateway 8099, API 8097) will not change in
1.x. New commands, settings and fields can be added, and a new setting has a default that keeps the old behaviour.
Something that has to go is named in the release notes of the release before it is removed.

## What is not verified

The gateway has run on one live server; much of the rest was tested only against fakes. Not confirmed there:

- Session mode refusing or signing out a real sign-in from abroad, and any Jellyfin version other than 12.4.
- Gateway mode behind nginx, and the example files as shipped. Quick Connect and `/Sessions/Logout` have run only against a throwaway Jellyfin ([test/real-jellyfin](test/real-jellyfin/)).
- The self-service travel API has run on one live server (2026-12-02): a person opened their own trip from that server's account page, and an admin revoke ended it. It has not been called by the Shelf plugin, and a sign-in from abroad under a self-service window (including from a TV or phone app) has not been tried.
- Which sign-in paths every Jellyfin client and version uses is not confirmed; the three above are the ones the author knows.
- No independent security review and no load test. See [docs/security.md](docs/security.md) and [docs/security-review.md](docs/security-review.md).

## Travel windows

```sh
lombo-visa travel add alice 14 --country DE   # alice may sign in from Germany for 14 days
lombo-visa travel list
lombo-visa travel revoke 1                    # ends it; devices that signed in under it are signed out on the next round
```

Windows are per Jellyfin account (a renamed account keeps its window), start now, last at most `MAX_WINDOW_DAYS`, and are never made for administrator accounts. A person can also open their own through the [self-service API](#self-service-travel), when you turn it on. When a window ends or is revoked, the devices that signed in abroad under it are signed out (with blocking on).

## FAQ

**Is it safe to try?** Dry run is the default and sends and ends nothing (it does write its state file; `plan` writes nothing). Even so, read the [security review](docs/security-review.md) first; it has had little real-world use.

**Why a country database file, and where does it come from?** The free "IP to Country Lite" database from DB-IP is downloaded when you run `lombo-visa geoip update`. It is not part of this repository.

**What if the database is missing or old?** Every address becomes "unknown" and is let through. `doctor` warns.

**Why is the gateway optional?** A gateway can refuse a sign-in before Jellyfin sees the password, but then it is on the path of every sign-in and needs your proxy set up for it. So session mode, which stays beside Jellyfin so that a crash cannot lock anyone out, is the zero-setup default; the price is the delay described above. Use the gateway when that delay matters to you.

**What about a "strict mode" that judges every request, not only sign-ins?** Not built. A visitor with an existing session keeps it anywhere.

**Does it work with Quick Connect and SSO?** It judges the session, whatever way it was created.

## Credits

IP geolocation by [DB-IP.com](https://db-ip.com) (the free "IP to Country Lite" database, licence CC BY 4.0). More in [NOTICE.md](NOTICE.md).

## Go further

The quick start above is the whole app; nothing here is needed to use it. When you want more:

- **Tune it:** every setting is in [Settings](#settings) and [.env.example](.env.example).
- **Build it into your own dashboard:** [docs/integrate.md](docs/integrate.md): an admin page for trips, an "I'm travelling" button and the sign-in gateway.
- **Change what it does:** open this repository in a coding agent and ask for the change; its `adapt` skill
  (`.claude/skills/adapt/`) keeps the safety checks in place. How the code is laid out: [docs/architecture.md](docs/architecture.md).
- **Wire it into a whole server**, next to the other Lombo-Forge apps, the way the author's is:
  [the map](https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md).

## Contributing and licence

Contribution, security and conduct rules come from the [Lombo-Forge organisation](https://github.com/Lombo-Forge/.github). Licensed under [GPL-3.0](LICENSE). Not affiliated with or endorsed by the Jellyfin project.

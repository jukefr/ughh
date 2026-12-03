# ughh

Small Python script that checks your latest Mastodon posts with VADER sentiment analysis, updates a customizable display-name suffix, and inverts your avatar colors when your recent posts skew negative.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/ughh/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

> Quick prototype script. Read `ughh/main.py` before running it against your own account.

## How it works

1. Polls your latest Mastodon posts at a configurable interval.
2. Runs `vaderSentiment` across the last `LIMIT` posts and averages the compound score.
3. If the score stays within `-MARGIN` to `+MARGIN` (or positive), sets `POSITIVE_SUFFIX` (default `(calm)`) and restores your normal avatar.
4. If the score drops below `-MARGIN`, sets `NEGATIVE_SUFFIX` (default `(not calm)`) and uploads a color-inverted copy of your avatar.

## Installation

Requires Python 3.

```bash
git clone https://github.com/jukefr/ughh.git
cd ughh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Setup

Create a Mastodon application under **Preferences -> Development** with these scopes:

- `read:accounts`
- `read:statuses`
- `write:accounts`

### OAuth first run

Pass `CLIENT_ID`, `CLIENT_SECRET`, and `SERVER_URL` (domain only, no `https://` or trailing slash). The script opens an authorization URL, asks for the callback code, and saves credentials to `.token` (keep `.token` private):

```bash
CLIENT_ID=... CLIENT_SECRET=... SERVER_URL=mastodon.example python -m ughh.main
```

### Manual token file or env var

Either pass `ACCESS_TOKEN` and `SERVER_URL` directly, or create `.token` with two lines (domain on line 1, token on line 2):

```bash
ACCESS_TOKEN=... SERVER_URL=mastodon.example python -m ughh.main
```

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERVER_URL` | required on setup | Mastodon instance hostname (`domain.tld`) |
| `CLIENT_ID` / `CLIENT_SECRET` | setup only | OAuth app credentials for interactive token generation |
| `ACCESS_TOKEN` | unset | Direct token override (skips `.token`) |
| `INTERVAL` | `1.5` (`300/200`) | Seconds between checks |
| `MARGIN` | `0.2` | Neutral band around `0` treated as calm |
| `LIMIT` | `3` | Number of recent posts averaged for sentiment |
| `POSITIVE_SUFFIX` | `(calm)` | Display name suffix when calm |
| `NEGATIVE_SUFFIX` | `(not calm)` | Display name suffix when negative |

Example with custom settings:

```bash
INTERVAL=10 MARGIN=0.4 LIMIT=1 NEGATIVE_SUFFIX=">:{" POSITIVE_SUFFIX=":}" python -m ughh.main
```

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).

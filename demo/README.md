# Demo

**English** · [Bahasa Indonesia](README.id.md)

A fake orders app, "Kedai Orders", in a single HTML file, and the GuShot config that captures it. No server is needed: the config opens `app.html` straight from disk.

| File | What it is |
|---|---|
| [`app.html`](app.html) | the app: login, a 6-digit email code, a dashboard with customer data, and a "New order" modal |
| [`gushot.json`](gushot.json) | the config that logs in and takes the four screenshots |
| [`screenshots/`](screenshots/) | the result, committed so you can see it without running anything |
| [`gushot-demo.mp4`](gushot-demo.mp4), [`gushot-demo.gif`](gushot-demo.gif) | a 30-second recording of the run, shown in the main README |
| [`record/`](record/) | the script that makes the video: `node demo/record/record.cjs` from the repo root (needs ffmpeg) |

## Run it

Install the dependency once, from the repo root:

```bash
npm install --omit=dev --prefix skills/gushot/scripts
```

Then, from this folder:

```bash
# macOS / Linux / Git Bash
DEMO_PASSWORD=demo node ../skills/gushot/scripts/shot.cjs gushot.json
```

```powershell
# Windows PowerShell
$env:DEMO_PASSWORD='demo'; node ../skills/gushot/scripts/shot.cjs gushot.json
```

With the `gushot` command installed (see the [main README](../README.md#quick-start)), `DEMO_PASSWORD=demo gushot` in this folder does the same, because it picks up `gushot.json`.

The four PNGs in `screenshots/` are overwritten. Any password works; the demo app does not check it. To watch the browser do the steps, add `"headless": false` to `gushot.json`.

## What the config does

1. **Logs in** (`sessions.admin`): opens `app.html`, types the email and the password from `DEMO_PASSWORD`, and clicks Sign in.
2. **Enters the email code**: a `run` step writes `Your Kedai code: 482913` to `mail.log`, standing in for a real app that logs outgoing mail in development. The `otp` step reads the code from that file and types it in.
3. **Blurs personal data** on every shot: `alwaysBlur` covers customer names, phone numbers, and the signed-in user.
4. **Takes four shots:**

| Shot | Shows | Uses |
|---|---|---|
| `01_login` | the login form, steps numbered 1 to 3 | `highlight` with `label`, no session |
| `02_dashboard` | the orders table, "+ New order" highlighted | `session`, `highlight` |
| `03_new_order` | only the modal, fields numbered 1 to 4 | `steps` (click, wait), `element`, `highlight` with `label` |
| `04_mobile` | the dashboard at phone width | `viewport`, `freshSession` |

To try your own changes, edit `gushot.json` (for example, add `"fullPage": true` or another selector to `highlight`) and run it again. To capture just one shot, add part of its name: `... gushot.json 03`.

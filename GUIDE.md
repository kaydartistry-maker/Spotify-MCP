# Spotify MCP: Beginner Install Guide

Let your AI companion play music, search Spotify and build playlists for you. You run your own copy on your own free Cloudflare account. About 30 minutes.

Free for personal use. See `LICENSE` and `ADDITIONAL-PERMISSIONS.md`.

---

## Before you start

You need:

- **Spotify Premium.** Spotify requires Premium for the owner of a personal developer app, and playback control only works with Premium.
- **A free Cloudflare account** at cloudflare.com.
- **Node.js** (version 18 or newer) from nodejs.org. To check, open a terminal and type `node --version`.
- **About 30 minutes** and a terminal (Terminal on Mac, PowerShell on Windows).

You do **not** need to install anything globally. Every command below uses `npx`, which downloads Cloudflare's `wrangler` tool when it's needed.

---

## Step 1: Make your project folder

```bash
mkdir spotify-mcp
cd spotify-mcp
mkdir src
```

## Step 2: Log in to Cloudflare

```bash
npx wrangler login
```

A browser window opens. Log in and allow access, then come back to the terminal.

## Step 3: Pick your worker name

Your worker's address will look like:

```
https://spotify-mcp.YOUR-SUBDOMAIN.workers.dev
```

To find `YOUR-SUBDOMAIN`, open the Cloudflare dashboard, go to **Workers & Pages**, and look for your `workers.dev` subdomain. Write the full address down. You need it in Steps 4 and 6.

## Step 4: Create your Spotify app

1. Go to the Spotify developer dashboard at developer.spotify.com/dashboard and log in.
2. Click **Create app**.
3. Fill in:
   - **App name:** anything you like.
   - **App description:** anything.
   - **Redirect URI:** your worker address plus `/callback`, for example `https://spotify-mcp.YOUR-SUBDOMAIN.workers.dev/callback`. It must match exactly.
   - Tick **Web API**.
4. Save, then open the app's **Settings**.
5. Copy the **Client ID**. Click **View client secret** and copy that too. Keep both private.
6. Open **User Management** and add the email address of your Spotify account. A personal app works for you plus up to 5 people you add here.

## Step 5: Create the config file

In your `spotify-mcp` folder, create a file named `wrangler.toml` with this inside:

```toml
name = "spotify-mcp"
main = "src/index.js"
compatibility_date = "2024-01-01"

[[kv_namespaces]]
binding = "SPOTIFY_KV"
id = "YOUR_KV_ID_HERE"
```

Now create the storage space the worker uses for its login token:

```bash
npx wrangler kv namespace create SPOTIFY_KV
```

It prints an `id`. Paste that id over `YOUR_KV_ID_HERE` in `wrangler.toml` and save.

> Older guides say `wrangler kv:namespace create`. Current versions of wrangler reject that spelling, so use the one above.

## Step 6: Add the worker code

Open this repository's `README.md`, find **Part 6: The Worker Code**, and copy everything inside the code block into a new file at `src/index.js`.

## Step 7: Add your secrets

Run each command and paste the value when it asks. Nothing shows on screen while you paste; that's normal.

```bash
npx wrangler secret put SPOTIFY_CLIENT_ID
npx wrangler secret put SPOTIFY_CLIENT_SECRET
npx wrangler secret put SPOTIFY_REDIRECT_URI
```

For `SPOTIFY_REDIRECT_URI`, paste the same address you used in Step 4, ending in `/callback`.

If wrangler asks whether to create a new worker, say yes.

## Step 8: Deploy and connect your Spotify account

```bash
npx wrangler deploy
```

Then:

1. Open `https://spotify-mcp.YOUR-SUBDOMAIN.workers.dev/auth` in your browser.
2. Log in to Spotify and accept the permissions it shows.
3. You land on a page that says **Success!** and shows a long token. Copy it.
4. Save it as a secret and deploy again:

```bash
npx wrangler secret put SPOTIFY_REFRESH_TOKEN
npx wrangler deploy
```

## Step 9: Connect it to your companion

Your MCP address is:

```
https://spotify-mcp.YOUR-SUBDOMAIN.workers.dev/mcp
```

**In Claude:** go to **Settings → Connectors → Add custom connector**, give it a name, and paste the MCP address.

Then ask: *"What's playing on Spotify?"* Start some music in the Spotify app first, so there is something to see.

---

## Keep your MCP address private

This worker has no password on its `/mcp` address. Anyone who has the address can control your Spotify and see your listening. Don't post it, screenshot it or share it.

## Spotify's rules

When you create a Spotify app, you agree to Spotify's Developer Terms and Developer Policy. You are responsible for following them. Read them at developer.spotify.com before you use this.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Unknown arguments: kv:namespace` | Use `npx wrangler kv namespace create SPOTIFY_KV` (with spaces). |
| `INVALID_CLIENT: Invalid redirect URI` | The redirect address in your Spotify app and in `SPOTIFY_REDIRECT_URI` must match exactly, including `https://` and `/callback`. |
| 401 or "invalid access token" | In the Cloudflare dashboard, open your KV namespace, delete the `access_token` key, and try again. |
| 403 on playback | Playback control needs Spotify Premium, and your account must be listed under **User Management**. |
| "No active device" | Open Spotify on your phone or computer and play something first. |
| `spotify_get_recommendations` fails | Spotify stopped giving new apps access to recommendations on November 27, 2024. This tool will not work on a new app. |
| Playlist tools fail or return empty rows | Make sure your `src/index.js` matches the latest code in `README.md`. |
| Missing permissions | Remove the app at spotify.com/account/apps, delete `access_token` and `refresh_token_backup` from KV, and repeat Step 8. |

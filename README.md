# einfo v3 — Full Free Fire Esports Platform (₹0 Launch Kit)

## Upgrading from v2 (Takes 2 Minutes)
1. Open Supabase -> **SQL Editor** -> **New query** -> paste and run **`supabase-v3-upgrade.sql`** (safe upgrade, keeps all existing tables & admins).
2. Open **`index.html`** in Notepad/VS Code, paste your existing **`SUPABASE_URL`** and **`SUPABASE_ANON_KEY`** at the top of `<script>`, and press `Ctrl + S`.
3. Upload the folder to **Vercel Hobby** (free) — every saved match scoreboard stays permanently accessible at your URL forever!

## What's New in v3
- **Screenshot AI Tab (`/admin` -> `Screenshot AI`):** Paste (`Ctrl + V`) or upload any scoreboard screenshot, or use Chrome **Auto-Watch Tab** (`20s` / `30s` / `60s`) with a free Gemini API key + sanity guardrails.
- **Permanent Match Archive:** Click **Save & Archive Match Forever** or **Create New Match** inside `/admin` — every past match scoreboard is stored permanently in Supabase and clickable anytime from the Match Center strip.
- **Full Team Stats Editor:** Edit Team Name, Tag, Wins (Booyahs), Losses, Kills, Placement Points, and 4-player Roster.
- **Full Individual Player Stats Editor (`/admin` -> `Player Stats`):** Edit every player's **IGN, Kills, Knocks, Damage, MVPs, Wins, and Losses** — reflected live in Top Fraggers & expandable squad drawers.

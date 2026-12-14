# Scholgy.net — The Neon Coast

Scholgy is an original, single-file web workspace with a warm coastal-city, neon-at-night style inspired by open-world crime-game art direction. It uses original CSS and built-in tools; it does not embed or copy Lumimc or use GTA artwork.

## Features

- Visitor-code gate and separate administrator sign-in
- Admin stats, visitor search, ban/unban, activity, code tools and reports
- Original home dashboard and app catalog
- Arcade mini-games, Notes, Task Board, Focus Timer and Calculator
- Web Viewer and saved quick links that stay inside the Scholgy page
- Prompt Library, themes, HUD controls, fullscreen and keyboard shortcuts
- Local Chromebook mode when the downloaded `index.html` is opened

## Use the downloadable Chromebook version

Open [index.html](https://github.com/duafkhan015-cell/luminalos-online/blob/main/index.html), choose **Download raw file**, then open the saved `index.html` file. It requires a visitor code. The Scholgy site itself is built into the file; the Web Viewer is optional and school network rules still apply.

Local mode keeps codes, bans, stats, notes and tasks in that browser on that Chromebook. It does not sync to other devices.

Local visitor code: `SCHOLGY-SCHOOL-ACCESS-7K4M9`  
Local admin code: `SCHOLGY-OWNER-LOCAL-2Q8N6`

These local codes are included in the public HTML source, so local mode is a basic gate rather than secure authorization. Supabase-hosted mode checks visitor and admin codes online.

## Hosted versions

- Chromebook/download project: https://github.com/duafkhan015-cell/luminalos-online
- Supabase project: https://github.com/duafkhan015-cell/luminalos-supabase-online
- Current GitHub Pages site: https://duafkhan015-cell.github.io/luminalos-online/
- Supabase GitHub Pages site: https://duafkhan015-cell.github.io/luminalos-supabase-online/

Both websites require a visitor code before opening the workspace. The Supabase version shares visitor codes, bans and stats through the existing Supabase project.

## Supabase admin enhancements

The repository includes the code-expiration/use-limit migration and role-aware Edge Function source. The live Supabase service has not yet received those changes. Apply `supabase/migrations/20261210000000_admin_code_limits.sql` and deploy `supabase/functions/luminal-api/index.ts` before relying on code expiration, multi-use limits or admin roles in the hosted dashboard.
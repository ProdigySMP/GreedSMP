# GreedSMP website

A GitHub Pages-ready static website with a premium black-and-gold visual theme.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and the `assets/` folder to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.

## How players join
There is no website application form. Players should:
1. Join the GreedSMP Discord: https://discord.gg/r3f7SGWPEU
2. Introduce themselves and start participating in the community chat.
3. Join the Minecraft server during a scheduled session.
4. Ask the community or staff in Discord if they need help connecting.

## Customize before publishing
- Replace `[OWNER DISPLAY NAME]` in `index.html` with the name you want displayed.
- Your supplied Minecraft character artwork is `assets/owner.webp`.
- The cinematic hero background is `assets/greedsmp-hero.png`.

## Static-site limitations
This package is designed for GitHub Pages. It includes a JST launch countdown, calculated session statuses and next-session countdown, responsive navigation, and Java/Bedrock copy buttons. It does not include a public application database, administrator dashboard, real-time Minecraft status ping, Discord webhook sender, or automatic Minecraft whitelist integration. It does not claim that the server is online.

All schedule and countdown timestamps use the explicit JST offset (`+09:00`). The original scheduled launch was December 18, 2026 at 6:00 PM JST; after that time, the page directs visitors to Discord for current operational updates rather than falsely claiming the Minecraft server is online.

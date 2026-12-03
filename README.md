# Medy Skyhop

A mobile browser game with a home-screen app and offline play. This folder is the complete static site; no build step or package installation is required.

## Publish with GitHub Pages

Upload these files and the entire `assets/` folder to the root of the `omarkarem3836-collab/medy-skyhop` repository. Keep the filenames and folder structure unchanged. In **Settings → Pages**, deploy from the `main` branch and `/ (root)`. Set the custom domain to `play.medsky.aero` and keep the included `CNAME` and `.nojekyll` files.

Add a DNS **CNAME** record for **play** pointing to **omarkarem3836-collab.github.io**. The target has no protocol, repository path, or trailing slash. Do not replace the DNS records for the main Medsky website. After GitHub verifies DNS and issues the certificate, enable **Enforce HTTPS**. The intended address is `https://play.medsky.aero/`; it works only after deployment, DNS, and HTTPS setup are complete.

## Install and play

Open the game over HTTPS. Tap **Install app** for instructions. On iPhone/iPad, use Safari's Share menu → Add to Home Screen; on supporting Android browsers, use the install action or browser menu. Offline play becomes available after the first complete online load. Browser/device storage can be cleared by the user or operating system. No trial expiry is set.

Tap the flight area to flap. Scores and settings stay on the device/browser that saved them. Changing the host creates a separate app installation and separate local scores.

## Update

Replace the static files together and bump `REVISION` in `sw.js` whenever the cached app files change. Installed updates wait until all game windows close so an active flight is not interrupted. All app references, manifest URLs, and service-worker scope are relative, supporting either a domain root or a GitHub Pages project path.

## Leaderboard

The ordinary game at https://play.medsky.aero/ asks for a name before playing and automatically saves each player's best completed-flight gate score. Enter the same name to continue an existing ranking. **Fly again** keeps that player; **Home** allows another player to enter their name. Open **Leaderboard** on the home or results screen. Equal scores share a rank. Rankings are saved in this browser on this device, with no separate mode or special URL.

If a phone still shows an older saved copy, open https://play.medsky.aero/update.html and tap **Update game** after finishing the current flight. Keep it open until the normal game returns. The updater preserves saved names and scores.

## Medy Sky Pilot

The site home page (`index.html`, https://play.medsky.aero/) is the Medy Sky Pilot scan-to-play screen. A phone that opens the home page is sent straight to the game; computers, tablets and display screens see the QR code. A screen left on the home page checks every 5 minutes whether the page has changed and reloads itself. The Medy Skyhop QR and leaderboard screen is at `skyhop.html`; its old address `leaderboard.html` now forwards to the home page. `play.html`, the address that the old Skyhop QR codes and shared links open, now forwards to Medy Sky Pilot. Medy Skyhop itself is still at `game.html`, and the QR on `skyhop.html` (`assets/skyhop-game-qr.svg`) opens it directly.

The game lives in `sky-pilot/` and is served at https://play.medsky.aero/sky-pilot/. It is one self-contained page (`index.html` plus `three.min.js`, three.js r128) that plays in the browser on phones and computers. It is not part of the Medy Skyhop app shell, so `sw.js` and its `REVISION` do not change when it is updated: replace `sky-pilot/index.html` with the new build.

`sky-pilot/qr.html` is the same scan-to-play screen without the phone forwarding (it also reloads itself when it changes), for print and for phones (https://play.medsky.aero/sky-pilot/qr.html). Keep it and `index.html` in step when the screen changes. `qr.svg` and `qr.png` hold the QR code for the game address, `hero.jpg` is the background of that screen and `share.jpg` is the link preview image.

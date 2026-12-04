+++
author = "Alone Fancy"
title = "HOI4 Lobby Observer"
date = "2026-12-04"
description = "A local web dashboard for finding and monitoring Hearts of Iron IV multiplayer lobbies."
tags = ["Projects", "Python", "Hearts of Iron IV"]
categories = ["Projects"]
+++

[View the project on GitHub](https://github.com/AloneFancy/Hoi4LobbyObserver)

**HOI4 Lobby Observer** is a lightweight, local web tool for discovering worldwide *Hearts of Iron IV* multiplayer lobbies through Steamworks. It serves a browser-based dashboard from your own computer, so you can inspect available games without relying on a hosted lobby-tracking service.

{{< figure src="dashboard.png" width=1420 title="HOI4 Lobby Observer dashboard" >}}

### What it does

- Queries worldwide lobbies through the Steamworks matchmaking API.
- Refreshes on demand or automatically at configurable intervals.
- Filters results by lobby name, mod, description, version, checksum, Steam ID, password status, and open slots.
- Shows raw lobby metadata for closer inspection.
- Exposes a small local HTTP API for lobby data and health checks.

### Built with

Python, Steamworks matchmaking, and a lightweight local HTTP server with a browser-based interface.

### Requirements

The monitor currently runs on 64-bit Windows and needs Python 3.11+, the Steam desktop client signed in to an account with access to *Hearts of Iron IV*, and the official 64-bit `steam_api64.dll` from the Steamworks SDK. It runs locally and is not an online lobby service.

See the [GitHub README](https://github.com/AloneFancy/Hoi4LobbyObserver#readme) for setup instructions, troubleshooting, and standalone packaging details.

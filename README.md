# Astro Player — IPTV for XUI One, activation panel and Android / iOS app

**A complete IPTV solution, ready to carry your brand.** Built by **AwiiDev**, it has two parts:

- **An activation panel connected to XUI One.** You create and manage your customers' activation codes there.
- **A complete Flutter app for Android, iOS and Android TV.** The customer enters their activation code:
  the app connects to your server, with no username, password or M3U link to type.

![Astro Player, the Live screen](screenshots/01-direct.webp)

> This repository presents the project with screenshots. The source code is not published.

## Activation by code

1. You create an activation code in the panel for a customer.
2. The customer installs the app and enters the code.
3. The app activates and loads the channels, movies and series from your XUI One server.

You stay in control from the panel: a code can be created, tracked and disabled without touching the app.

## What the app does

- **Live TV**: categories, channel list, built-in player and fast zapping.
- **Movies and series**: posters, categories, detailed pages and resume playback.
- **Programme guide (EPG)**: XMLTV grid, with what is on now and next.
- **Sports calendar**: today's matches, with reminders.
- **Search** across channels, movies and series.
- **Three languages**: French, Arabic (full right-to-left interface) and English.
- **Settings**: autoplay, animated background, reminders and updates.
- **Android, iOS and Android TV**, with navigation designed for the remote control.

## Screenshots

| Video player | Movies |
|---|---|
| ![Player](screenshots/02-player.webp) | ![Movies](screenshots/03-films.webp) |

| Catalogue | Sports calendar |
|---|---|
| ![Catalogue](screenshots/04-affiches.webp) | ![Sports calendar](screenshots/05-sport.webp) |

| Programme guide | Series |
|---|---|
| ![Programme guide](screenshots/06-guide.webp) | ![Series](screenshots/07-series.webp) |

| Languages | Settings |
|---|---|
| ![Language selection](screenshots/08-langue.webp) | ![Settings](screenshots/09-reglages.webp) |

Astro Player provides no channels or content: the app connects to the operator's own XUI One server.

## Technologies

App: Flutter · Dart · Cubit / BLoC · mpv playback engine · Xtream Codes · M3U · XMLTV

Server: XUI One, with the code-based activation panel

## Demo, pricing and white-label version

The panel and the app are available on quote, with a demo. Contact **AwiiDev**:

- Website: [awiidev.site](https://awiidev.site)
- WhatsApp: [+213 660 90 51 35](https://wa.me/213660905135?text=Hello%20AwiiDev%2C%20I%27m%20interested%20in%20Astro%20Player.)
- Facebook: [facebook.com/awiidev](https://facebook.com/awiidev)
- GitHub: [github.com/AwiiDev](https://github.com/AwiiDev)

© AwiiDev. All rights reserved.

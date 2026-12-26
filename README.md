# ft_transcendence: a co-op horde survival game in the browser

[![Play](https://img.shields.io/badge/▶_Play_it-transcendence.blobfish.cloud-2bb673?style=for-the-badge)](https://transcendence.blobfish.cloud)

![Unity](https://img.shields.io/badge/-Unity_6_WebGL-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Relay](https://img.shields.io/badge/-Netcode_+_Relay-222222?style=flat-square&logo=unity&logoColor=white)
![SvelteKit](https://img.shields.io/badge/-SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

https://github.com/user-attachments/assets/42e9d826-c08d-4c3a-9bba-e04b89404105

The final project of the 42 common core, built by a team of five. Instead of the usual Pong, we made
our own game: a 2D top-down horde survival game where up to four heroes fight enemy waves, level up
during the run, find a portal and face a boss. It runs in the browser and is tied to a social
website: one account, one profile and one friends list, shared by the site and the game.

**Try it:** create an account on [transcendence.blobfish.cloud](https://transcendence.blobfish.cloud)
and open the game page. The [How to play](https://transcendence.blobfish.cloud/how-to-play) page
explains the controls.

> This repository is a showcase. The source lives in our team's private repository, because the game
> uses third-party art and paid audio packs that cannot be redistributed.

## The game

- **Four modes:** Solo, Coop (2 to 4 players), Versus (teams survive their own horde on their own
  island, then meet in an arena) and Arena (pure PvP, best of 3 or 5, with a bonus draft before each
  round).
- **Online multiplayer** with Unity Relay: join codes, friend invites from the website, reconnection
  to the same run after a disconnection. No open port needed.
- **Progression:** five classes, each with its own kit and spell tree, level-up bonuses during the
  run, gold spent on permanent upgrades, and a map of 3 biomes × 3 levels plus an endless level.
- **A living island:** a day/night cycle, nights lit by the hero's lantern, and a Troll boss at the
  end of each run.
- **English, French and Spanish**, on the site and in the game.

<p align="center">
  <img src="media/horde.webp" alt="A hero clearing a horde of enemies" width="720"/>
</p>
<p align="center">
  <img src="media/archer_fire.webp" alt="Archer fire attack and level-up choices" width="356"/>
  <img src="media/training_skills.webp" alt="Trying class skills on the training island" width="356"/>
</p>
<p align="center">
  <img src="media/day_to_night.webp" alt="Day turning into night on the island" width="356"/>
  <img src="media/night_lantern.webp" alt="Fighting at night by lantern light" width="356"/>
</p>
<p align="center">
  <img src="media/boss_troll.webp" alt="The Troll boss fight" width="356"/>
  <img src="media/boss_shockwave.webp" alt="The Troll boss shockwave attack" width="356"/>
</p>

## My part: Product Owner and game lead

I owned the product vision and the backlog, and validated each module before its epic was closed. On
the code side:

- **Game (Unity / C#):** most of the game: player controller, combat, four of the five class kits, enemies and
  their AI, waves and elites, the Troll boss and its cinematics, procedural terrain and biomes,
  day/night, the run portal, revive, score, gold and permanent upgrades, map progress, menus and HUD.
- **Multiplayer:** sessions, Relay, join codes, reconnection, ready check, the Versus and Arena modes.
- **Web ↔ game integration:** the bridge between the SvelteKit site and the WebGL player (profile,
  settings, friend events, invites), the game page, the game API with server-side checks, and the
  link between the Unity player id and the website account.
- **Infrastructure:** Docker Compose, the Makefile and the WebGL build profiles; the first CI
  workflows.

### Problems worth telling

- **Relay in a browser.** WebGL cannot open UDP sockets, so Relay has to go through secure
  WebSockets. A transport mismatch first blocked every connection; it was fixed in the network
  configuration.
- **WebGL performance.** Loading the whole island at once, tuning the graphics settings and the
  canvas pixel ratio made the game smooth in the browser.
- **Trusting the client.** Game results are sent by the client, so the server re-checks each run
  against its own clock and the game's spawn tuning before granting rewards.

## Stack

| Part | Technologies |
| --- | --- |
| Game | Unity 6, C#, Netcode for GameObjects, Unity Relay, WebGL build |
| Website | SvelteKit (Svelte 5), WebSockets, Paraglide (i18n) |
| Data | PostgreSQL, Prisma |
| Infrastructure | Docker Compose, nginx (HTTPS, rate limiting), GitHub Actions with GameCI, a preview environment per branch |

## Team

| GitHub | Role |
| --- | --- |
| [SaruM4N3](https://github.com/SaruM4N3) | Product Owner, game lead |
| [Nikad0](https://github.com/Nikad0) | Backend lead: authentication, database, WebSocket presence, friends |
| [E-B3rry](https://github.com/E-B3rry) | Technical lead: CI/CD and deployment, game audio, lobby |
| [dabuchhe](https://github.com/dabuchhe) | Scrum Master, chat |
| [willda-s](https://github.com/willda-s) | Frontend lead: design system, pages, translations |

## Credits

- Game art: [Tiny Swords](https://pixelfrog-assets.itch.io/tiny-swords) by Pixel Frog.
- Fonts: [Alagard](https://www.dafont.com/alagard.font) by Hewett Tsoi,
  [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) and [Inter](https://rsms.me/inter/).
- Audio: paid packs, plus [Monsters SFX Free](https://ateliermagicae.itch.io/monster-sound-effects-vol1)
  by Riria/Ririsaurus and [IndieSFX Loops: Nature](https://indiesfx.itch.io/indiesfx-k002a) by Mark Sheeky.

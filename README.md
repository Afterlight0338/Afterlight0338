<div align="center">

CS student from Malaysia. I build tools for problems that are way too specific,<br>
mostly around **osu!**, **rhythm games** and **hardware I own**.

[![vivlos.dev](https://img.shields.io/badge/vivlos.dev-portfolio-FF6FB5?style=flat-square)](https://vivlos.dev)
[![osu!](https://img.shields.io/badge/osu!-RyoYamada-FF66AA?style=flat-square&logo=osu&logoColor=white)](https://osu.ppy.sh/users/14671577)

</div>

## Things I've made

### Hardware and firmware

| Project | What it is |
| --- | --- |
| [**re-fun60-ultra-tmr**](https://github.com/Afterlight0338/re-fun60-ultra-tmr) | My keyboard typed letters twice and the vendor never fixed it, so I replaced its firmware. Stock: 13 to 165 doubled keys per test run. Mine: **0 in 121 hard taps**. Comes with a WebHID remapping tool. |
| [**s640-fw-docs-claude**](https://github.com/Afterlight0338/s640-fw-docs-claude) | Brought a bricked Veikk S640 drawing tablet back over SWD, then pushed it to a steady **1000 Hz** with no smoothing delay. Other owners can install it from a [browser flasher](https://vivlos.dev/s640/flash/). |
| [**8bitdo-u2-fw-docs-claude**](https://github.com/Afterlight0338/8bitdo-u2-fw-docs-claude) | A new controller's trigger started drifting on its own. Traced it to a misconfigured ADC clock in the co-processor and fixed it in firmware. |

### Web

| Project | What it is |
| --- | --- |
| [**osu! Beatmap Gacha**](https://github.com/Afterlight0338/osu-beatmap-gacha) | A gacha game where you pull osu! beatmaps instead of characters. A friend asked for it, now **55 players, 262k+ pulls**. [Play it](https://gacha.vivlos.dev) |
| [**steal-framework**](https://github.com/Afterlight0338/steal-framework) | Checks whether an osu! map was copied from another map of the same song, including flipped, rotated and shifted copies. [Try it](https://steal.vivlos.dev) |
| [**Hitsound Studio**](https://github.com/Afterlight0338/hitsound-studio) | An FL Studio-style hitsound editor for osu! mappers, in the browser. [Try it](https://hitsound.vivlos.dev) |
| [**vivlos.dev**](https://github.com/Afterlight0338/Afterlight0338.github.io) | My site. Hand-written HTML and CSS, live osu! stats through a Cloudflare Worker, and the write-ups for everything above. |

### Setup

| Project | What it is |
| --- | --- |
| [**my-nix-setup**](https://github.com/Afterlight0338/my-nix-setup) | My whole NixOS + Hyprland system as one flake. |
| [**osu-skins**](https://github.com/Afterlight0338/osu-skins) | The osu! skins I play with. |

## How I build

I build with AI coding agents, mostly Claude. I pick the problem, steer the work, test it on the real device or with real users, and only ship what I've checked. Repos say so up front where an agent wrote most of the code or docs.

**Usually touching:** TypeScript · Python · C (firmware) · React · Supabase · Cloudflare Workers · NixOS

<div align="center">

<sub>more in my <a href="https://github.com/Afterlight0338?tab=repositories">repositories</a> · write-ups on <a href="https://vivlos.dev/#blog">vivlos.dev</a></sub>

</div>

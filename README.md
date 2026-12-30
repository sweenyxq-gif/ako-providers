# AKO Arabic Providers (`أكو عربي`)

![Version](https://img.shields.io/badge/version-v2.5.7-10B981?style=flat-square) ![Providers](https://img.shields.io/badge/providers-18%20Arabic%20Sources-0EA5E9?style=flat-square) ![Platform](https://img.shields.io/badge/platform-Android%20Mobile%20%26%20TV-1F2937?style=flat-square) [![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/AMsxGSrwu)

Official **100% on-device** provider repository for **[Ako Arabic (أكو عربي)](https://github.com/sweenyxq-gif/ako-arabic)** — crafted for the community by **Lunatic**.

Every source runs directly on your Android phone or Android TV with **no external proxy server**, supporting multi-quality **HLS & Direct MP4** playback, offline downloads, full multi-page catalogs, Arabic search, and automatic runtime domain updates.

---

## Quick Install in Ako Arabic

1. Open **Ako Arabic → Settings → Extensions → Add Source**.
2. Paste this repository URL:
   ```text
   https://github.com/sweenyxq-gif/ako-providers
   ```
3. Select the Arabic providers you want and start watching or downloading immediately.

> **Updating existing providers:** Open **Extensions → Update Providers** inside Ako Arabic to pull the latest release (`v2.5.7`).

---

## Included Arabic Sources (18)

| Category | Providers |
| --- | --- |
| **Arabic Movies & Series (10)** | **Akwam** (أكوام) · **ShoofLive** (شوف لايف) · **MovieBox Arabic** (موفي بوكس عربي) · **ShoofVod** (شوف فود) · **VidiPlay** (فيدي بلاي) · **QFilm** (كيو فيلم) · **TXCima** (تاكسي السيما) · **ArabFleex** (عرب فليكس) · **TopCinema** (توب سينما) · **ArabSeed** (عرب سيد) |
| **Turkish & Arabic Drama (2)** | **Esheeeq** (قصة عشق) · **Krmzy** (قرمزي) |
| **Anime & Arabic Cartoons (5)** | **AnimeWitcher** (أنمي ويتشر) · **AnimeZid** (أنمي زد) · **Carateen** (كراتين وسبيستون) · **StarDima** (ستارديما) · **DimaToon** (ديماتون) |
| **Live TV & Matches (1)** | **Yacine TV** (ياسين TV — Live Channels & Today's Matches) |

---

## What's New in v2.5.7

- **New Provider — AnimeZid (`أنمي زد`):** 19 curated anime, Disney, and Spacetoon shelves (60 items/page) with multi-season support and multi-host Direct MP4 + HLS playback & downloads.
- **StarDima 2026 Redesign:** Updated listings, `?season=N` multi-season support, episode cards, and Direct MP4 + multi-quality HLS servers.
- **Expanded Multi-Quality & Downloads:** Multi-server 1080p/720p/480p resolution with unique server labels for reliable download refresh & automatic server fallback, plus file-size badges where available.
- **Full Pagination & Speed Upgrades:** Fixed multi-page pagination across TXCima and DimaToon (unlocking 190+ cartoons & 7,000+ episodes), eliminated ArabFleex cold-start delays, and hardened episode parsing, subtitle detection, and mirror failover across all 18 providers.

---

## Centralized Domain Updates (`domains.json`)

All provider domains are managed centrally in [`domains.json`](./domains.json). Whenever an upstream site changes domains, Ako Arabic automatically picks up the new mirror at runtime without waiting for an app update.

You can also override any individual provider's mirror inside **Provider Settings → Custom Mirror Domain**.

---

## Community & Support

- **Download Ako Arabic (Mobile & Android TV):** [sweenyxq-gif/ako-arabic](https://github.com/sweenyxq-gif/ako-arabic)
- **Report Broken Sources or Request Features:** [Join the Ako Arabic Discord](https://discord.gg/AMsxGSrwu)

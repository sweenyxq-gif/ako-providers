# AKO Arabic Providers (`أكو عربي`)

![Version](https://img.shields.io/badge/version-v2.6.3-10B981?style=flat-square) ![Providers](https://img.shields.io/badge/providers-18%20Arabic%20Sources-0EA5E9?style=flat-square) ![Platform](https://img.shields.io/badge/platform-Android%20Mobile%20%26%20TV-1F2937?style=flat-square) [![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/AMsxGSrwu)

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

> **Updating existing providers:** Open **Extensions → Update Providers** inside Ako Arabic to pull the latest release (`v2.6.3`).

---

## Included Arabic Sources (18)

| Category | Providers |
| --- | --- |
| **Arabic Movies & Series (10)** | **Akwam** (أكوام) · **ShoofLive** (شوف لايف) · **MovieBox Arabic** (موفي بوكس عربي) · **ShoofVod** (شوف فود) · **VidiPlay** (فيدي بلاي) · **QFilm** (كيو فيلم) · **TXCima** (تاكسي السيما) · **ArabFleex** (عرب فليكس) · **TopCinema** (توب سينما) · **ArabSeed** (عرب سيد) |
| **Turkish & Arabic Drama (2)** | **Esheeeq** (قصة عشق) · **Krmzy** (قرمزي) |
| **Anime & Arabic Cartoons (5)** | **AnimeWitcher** (أنمي ويتشر) · **AnimeZid** (أنمي زد) · **Carateen** (كراتين وسبيستون) · **StarDima** (ستارديما) · **DimaToon** (ديماتون) |
| **Live TV & Matches (1)** | **Yacine TV** (ياسين TV — Live Channels & Today's Matches) |

---

## What's New in v2.6.3

- **Episode-List Accuracy & Parent-Series Scoping:** Fixed ShoofVod episode cards hijacking to unrelated nav-menu albums, fixed ShoofLive episode pages mixing unrelated carousel shows into episode lists (now cleanly upgrading to the full parent series), fixed DimaToon breadcrumb series upgrades, and hardened parent-series selectors across Akwam, ArabSeed, TopCinema, Krmzy, Esheeeq, ArabFleex, and AnimeZid.
- **41% Smaller Release & ~3× Faster Cold Start:** Streamlined bundle & obfuscation pipeline (`11.2 MB` total across 90 modules, largest module `232 KB`, ~370 ms all-provider sandbox initialization).
- **Smarter Multi-Tier Caching & Reliability:** Direct 1-RPC deterministic KV HTTP caching, single-pass embed unpacker, automatic `429 Retry-After` backoff, non-cacheable tokenized stream endpoints, and awaited KV persistence across ephemeral sandbox workers.

---

## Centralized Domain Updates (`domains.json`)

All provider domains are managed centrally in [`domains.json`](./domains.json). Whenever an upstream site changes domains, Ako Arabic automatically picks up the new mirror at runtime without waiting for an app update.

You can also override any individual provider's mirror inside **Provider Settings → Custom Mirror Domain**.

---

## Community & Support

- **Download Ako Arabic (Mobile & Android TV):** [sweenyxq-gif/ako-arabic](https://github.com/sweenyxq-gif/ako-arabic)
- **Report Broken Sources or Request Features:** [Join the Ako Arabic Discord](https://discord.gg/AMsxGSrwu)

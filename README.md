# Hi, I'm TheHatchetMan 👋

I build **self-hosted apps and one-command Proxmox VE installers** — mostly LXC containers, some VMs. Local-first, no cloud accounts, no subscriptions.

## ⭐ Featured projects

| Project | What it does |
|---|---|
| **[MediaThekLoader](https://github.com/HatchetMan111/MediaThekLoader)** | Local downloader for the German public broadcasters' media libraries (ARD, ZDF, Arte, 3sat, KiKa) with a web UI — search, grab episodes, download via yt-dlp + ffmpeg. |
| **[StromNetzLive](https://github.com/HatchetMan111/StromNetzLive)** | Self-hosted live dashboard for the German power grid: energy mix, exchange prices, grid frequency, neighbor flows and an animated Germany map. |
| **[KeptBoxServer](https://github.com/HatchetMan111/KeptBoxServer)** | One-click LXC for KeptBox — your own file, photo and phone-backup cloud in a single Go binary with web and Android apps. |
| **[WildWachtServer](https://github.com/HatchetMan111/WildWachtServer)** | RTSP wildlife camera for Proxmox: motion detection, clips, AI species ID, motion zones and Home Assistant / MQTT / ntfy alerts. |
| **[HausMeisterCheckliste](https://github.com/HatchetMan111/HausMeisterCheckliste)** | Calendar-based maintenance planner for house and garden: recurring tasks, history, offline PWA, backups and email summaries. |
| **[SecondBrain-obsidian-llm-wiki-proxmox](https://github.com/HatchetMan111/SecondBrain-obsidian-llm-wiki-proxmox)** | One-click LXC for a Second Brain: Syncthing sync plus two Obsidian vaults (work/private) built for Karpathy's LLM-wiki pattern. |

## 🧰 More projects

- **Energy & heating:** [WolkenCast](https://github.com/HatchetMan111/WolkenCast) (cloud nowcast for PV), [HeizlastRechnerServer](https://github.com/HatchetMan111/HeizlastRechnerServer) (DIN EN 12831), [StromWacht](https://github.com/HatchetMan111/StromWacht), [HeizungsWaechter](https://github.com/HatchetMan111/HeizungsWaechter), [WarmWasserWacht](https://github.com/HatchetMan111/WarmWasserWacht), [KaminOfenWaechter](https://github.com/HatchetMan111/KaminOfenWaechter), [AkkuDoktor-EOS-Proxmox](https://github.com/HatchetMan111/AkkuDoktor-EOS-Proxmox)
- **Media, docs & knowledge:** [DeutschesRechtServer](https://github.com/HatchetMan111/DeutschesRechtServer), [BookWormServer](https://github.com/HatchetMan111/BookWormServer), [HimmelsBlickServer](https://github.com/HatchetMan111/HimmelsBlickServer), [TubeHaus-Proxmox](https://github.com/HatchetMan111/TubeHaus-Proxmox), [proxmox-zeitung](https://github.com/HatchetMan111/proxmox-zeitung), [OpenPDF](https://github.com/HatchetMan111/OpenPDF)
- **Home, garden & field:** [HausMeisterCheckliste](https://github.com/HatchetMan111/HausMeisterCheckliste), [WildWachtServer](https://github.com/HatchetMan111/WildWachtServer), [HimmelsBlickServer](https://github.com/HatchetMan111/HimmelsBlickServer), [FeldWatch](https://github.com/HatchetMan111/FeldWatch), [JagdRevierServer](https://github.com/HatchetMan111/JagdRevierServer)
- **Work & business:** [WerkStattDatenBank](https://github.com/HatchetMan111/WerkStattDatenBank), [HandwerkerOS](https://github.com/HatchetMan111/HandwerkerOS), [HandwerkerKalkulator](https://github.com/HatchetMan111/HandwerkerKalkulator), [LagerFuchsProxmox](https://github.com/HatchetMan111/LagerFuchsProxmox), [HausTechnikServer](https://github.com/HatchetMan111/HausTechnikServer), [CompDeskTicketingSystem](https://github.com/HatchetMan111/CompDeskTicketingSystem)
- **Self-hosted tools:** [OpenTodoServer](https://github.com/HatchetMan111/OpenTodoServer), [BambuMqttProxyServer](https://github.com/HatchetMan111/BambuMqttProxyServer), [ZeitTracking](https://github.com/HatchetMan111/ZeitTracking), [Koch-I-Doo](https://github.com/HatchetMan111/Koch-I-Doo), [FitnessSchmiede](https://github.com/HatchetMan111/FitnessSchmiede), [KickScanServer](https://github.com/HatchetMan111/KickScanServer), [100X-Engineer](https://github.com/HatchetMan111/100X-Engineer)

➡️ **[Full index with descriptions](https://github.com/HatchetMan111/selfhosted-on-proxmox)**

## 🚀 How my installers work

Most projects install on a **Proxmox VE host** as `root` with a single command:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/HatchetMan111/<repo>/main/install/<name>.sh)"
```

Every installer creates an **unprivileged** container/VM, pins upstream versions where possible, and keeps user data local. Each repository's README has the exact command and requirements.

> Unofficial installers for third-party open-source apps keep their upstream license; see each repository for details.

# 🛡️ Easy IRL APP Protection

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)
![Runtime](https://img.shields.io/badge/Built%20with-Node.js-339933?style=flat&logo=nodedotjs)
![OBS](https://img.shields.io/badge/OBS-WebSocket%20v5-302E31?style=flat&logo=obsstudio)
![Web](https://img.shields.io/badge/Web-easyirl.com.mx-black?style=flat)

A lightweight, portable Windows utility designed to protect live IRL broadcasts. It monitors your **SRT / Belabox** bitrate statistics in real time and controls **OBS Studio** via WebSocket to automatically switch scenes during low-bitrate drops or full signal loss—preventing frozen feeds and unexpected stream disconnects.

---

## ✨ Features

- **Real-Time Bitrate Monitoring:** Continuously polls your SRT / Belabox statistics endpoint.
- **Automated Failover Protection:** Instantly switches between your *Live*, *Low Bitrate*, and *Offline* scenes based on your configured bitrate triggers.
- **Automatic Recovery:** Returns to your main live scene as soon as the signal stabilizes.
- **Standalone & Portable:** Packaged as a single Windows executable (`EASY_IRL.exe`)—no Node.js installation or extra dependencies required.
- **External Configuration:** Manage all settings through `config.json` without rebuilding the executable.
- **Low Footprint:** Minimal CPU and memory usage, suited for local streaming PCs and 24/7 remote OBS instances.

---

## 📋 Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **OBS Studio:** v28 or newer (**OBS WebSocket v5** enabled)
- **IRL Ingest:** Active Belabox / SRT statistics URL

---

## 🚀 Installation & Usage

1. Download the latest release from **Releases** (`EASY_IRL.exe` and `config.json`).
2. Place both `EASY_IRL.exe` and `config.json` in the **same folder**.
3. In **OBS Studio**, go to `Tools` → `WebSocket Server Settings`:
   - Check **Enable WebSocket server**.
   - Note your **Server Port** and **Server Password**.
4. Edit `config.json` with your stats URL, OBS credentials, bitrate thresholds, and exact OBS scene names.
5. Run `EASY_IRL.exe` and keep it open while live.

---

## ⚙️ Configuration (`config.json`)

```json
{
  "belabox_stats_url": "[https://stats.srt.belabox.net/YOUR_STATS_TOKEN](https://stats.srt.belabox.net/YOUR_STATS_TOKEN)",
  "obs": {
    "puerto": 4459,
    "password": "YOUR_WEBSOCKET_PASSWORD"
  },
  "bitrate_triggers": {
    "low": 450,
    "offline": 400
  },
  "escenas": {
    "live": "STREAMM",
    "low": "LOW",
    "offline": "Sinseñal"
  }
}
```

### Parameters

| Key | Description |
| :--- | :--- |
| `belabox_stats_url` | Statistics endpoint URL for your SRT / Belabox server. |
| `obs.puerto` | OBS WebSocket server port (OBS default is `4455`; set it to match yours). |
| `obs.password` | OBS WebSocket server password. |
| `bitrate_triggers.low` | Bitrate threshold (in kbps) below which OBS switches to the `low` scene. |
| `bitrate_triggers.offline` | Bitrate threshold (in kbps) below which OBS switches to the `offline` scene. |
| `escenas.live` | Exact OBS scene name for your main live feed. |
| `escenas.low` | Exact OBS scene name for low bitrate. |
| `escenas.offline` | Exact OBS scene name for signal loss / offline state. |

> ⚠️ **Important:** Keep the JSON key names (`puerto`, `escenas`) exactly as shown. Scene names are case-sensitive and must match OBS Studio verbatim. Never commit your real `config.json` with live tokens or passwords to a public repository.

---

## 🌐 Support & Contact

Built by **EASY IRL**.

- **Website:** [easyirl.com.mx](https://easyirl.com.mx)
- **Email:** contacto@easyirl.com.mx

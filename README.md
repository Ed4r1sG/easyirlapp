# 🛡️ Easy IRL APP Protección

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)
![Runtime](https://img.shields.io/badge/Built%20with-Node.js-339933?style=flat&logo=nodedotjs)
![OBS](https://img.shields.io/badge/OBS-WebSocket%20v5-302E31?style=flat&logo=obsstudio)
![Web](https://img.shields.io/badge/Web-easyirl.com.mx-black?style=flat)

Aplicación ligera y portable para Windows diseñada para proteger transmisiones IRL en vivo. Monitorea en tiempo real las estadísticas de bitrate de tu señal **SRT / Belabox** y controla **OBS Studio** mediante WebSocket para cambiar automáticamente de escena ante caídas de señal o bajadas críticas de bitrate, evitando pantallas congeladas o cortes inesperados en el directo.

---

## ✨ Características

- **Monitoreo en tiempo real:** Consulta continuamente la URL de estadísticas de tu servidor SRT / Belabox.
- **Protección automática (Failover):** Cambia instantáneamente a tu escena de *Bajo Bitrate* o *Desconectado / BRB* cuando la señal cae por debajo del umbral configurado o se pierde la conexión.
- **Recuperación automática:** Regresa a tu escena principal en cuanto el bitrate se estabiliza.
- **100% Portable:** Compilada como un ejecutable independiente (`EASY_IRL.exe`), sin necesidad de instalar Node.js ni dependencias extra en el equipo del streamer.
- **Configuración externa:** Todos los parámetros se ajustan fácilmente desde un archivo `config.json` sin recompilar la aplicación.
- **Bajo consumo de recursos:** Ideal tanto para PCs locales como para servidores remotos con instancias de OBS 24/7.

---

## 📋 Requisitos

- **Sistema operativo:** Windows 10 / 11 (64 bits)
- **OBS Studio:** v28 o superior (con el servidor **OBS WebSocket v5** activado)
- **Ingesta IRL:** URL de estadísticas activa (Belabox / servidor SRT)

---

## 🚀 Instalación y uso

1. Descarga la última versión desde la sección de **Releases** (incluye `EASY_IRL.exe` y `config.json`).
2. Coloca `EASY_IRL.exe` y `config.json` dentro de la **misma carpeta**.
3. En **OBS Studio**, abre `Herramientas` → `Ajustes del servidor WebSocket`:
   - Activa la casilla **Habilitar servidor WebSocket**.
   - Anota el puerto (por defecto `4455`) y tu contraseña.
4. Edita el archivo `config.json` con tus datos de OBS, tu URL de estadísticas, los nombres exactos de tus escenas y tus umbrales de bitrate.
5. Ejecuta `EASY_IRL.exe` y mantenlo abierto durante tu transmisión.

---

## ⚙️ Ejemplo de configuración (`config.json`)

> Ajusta los nombres de las claves según la versión actual de tu compilación.

```json
{
  "obs": {
    "host": "ws://127.0.0.1:4455",
    "password": "TU_CONTRASENA_WEBSOCKET"
  },
  "statsUrl": "https://tu-servidor-srt-o-belabox/stats",
  "scenes": {
    "live": "IRL En Vivo",
    "lowBitrate": "Bajo Bitrate",
    "offline": "Sin Señal"
  },
  "thresholds": {
    "lowBitrateKbps": 800,
    "offlineKbps": 100,
    "checkIntervalMs": 2000
  }
}
```

---

## 🛠️ Compilación desde el código fuente (Desarrolladores)

Si deseas modificar el proyecto y generar tu propio ejecutable `.exe`:

```bash
# 1. Clonar el repositorio
git clone [https://github.com/TU_USUARIO/TU_REPOSITORIO.git](https://github.com/TU_USUARIO/TU_REPOSITORIO.git)
cd TU_REPOSITORIO

# 2. Instalar dependencias
npm install

# 3. Ejecutar en modo desarrollo
node index.js

# 4. Empaquetar a ejecutable de Windows (.exe)
npx @yao-pkg/pkg . --targets node20-win-x64 --output EASY_IRL.exe
```

---

## 🌐 Soporte y contacto

Desarrollado por **EASY IRL**.

- **Sitio web:** [easyirl.com.mx](https://easyirl.com.mx)
- **Contacto:** contacto@easyirl.com.mx



# 🛡️ Easy IRL APP Protection

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)
![Runtime](https://img.shields.io/badge/Built%20with-Node.js-339933?style=flat&logo=nodedotjs)
![OBS](https://img.shields.io/badge/OBS-WebSocket%20v5-302E31?style=flat&logo=obsstudio)
![Web](https://img.shields.io/badge/Web-easyirl.com.mx-black?style=flat)

A lightweight, portable Windows utility designed to protect live IRL broadcasts. It monitors your **SRT / Belabox** ingest bitrate statistics in real time and controls **OBS Studio** via WebSocket to automatically switch scenes during signal drops or low-bitrate spikes—preventing frozen feeds and abrupt stream disconnects.

---

## ✨ Features

- **Real-Time Bitrate Monitoring:** Continuously polls your SRT / Belabox statistics endpoint.
- **Automated Failover Protection:** Instantly switches OBS to your *Low Bitrate* or *Offline / BRB* scene when the bitrate drops below your configured threshold or the connection fails.
- **Automatic Recovery:** Switches back to your main live scene as soon as the signal stabilizes.
- **Standalone & Portable:** Packaged as a single Windows executable (`EASY_IRL.exe`)—no Node.js installation or extra dependencies required on the streamer's machine.
- **External Configuration:** Manage OBS credentials, scenes, and bitrate thresholds via an external `config.json` file without rebuilding.
- **Low Footprint:** Minimal CPU and memory usage, suited for local streaming PCs and 24/7 remote OBS server instances.

---

## 📋 Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **OBS Studio:** v28 or newer (**OBS WebSocket v5** enabled)
- **IRL Ingest:** Active statistics URL (Belabox / SRT relay server)

---

## 🚀 Installation & Usage

1. Download the latest release from the **Releases** page (`EASY_IRL.exe` and `config.json`).
2. Place both `EASY_IRL.exe` and `config.json` in the **same folder**.
3. In **OBS Studio**, go to `Tools` → `WebSocket Server Settings`:
   - Check **Enable WebSocket server**.
   - Note the port (default `4455`) and server password.
4. Edit `config.json` with your OBS WebSocket credentials, statistics URL, exact scene names, and desired bitrate thresholds.
5. Run `EASY_IRL.exe` and keep it running while live.

---

## ⚙️ Configuration Example (`config.json`)

> Adjust key names to match your current build schema if needed.

```json
{
  "obs": {
    "host": "ws://127.0.0.1:4455",
    "password": "YOUR_WEBSOCKET_PASSWORD"
  },
  "statsUrl": "https://your-srt-or-belabox-server/stats",
  "scenes": {
    "live": "IRL Live",
    "lowBitrate": "Low Bitrate",
    "offline": "Offline"
  },
  "thresholds": {
    "lowBitrateKbps": 800,
    "offlineKbps": 100,
    "checkIntervalMs": 2000
  }
}
```

---

## 🛠️ Building from Source (Developers)

To modify the source code and compile your own Windows executable:

```bash
# 1. Clone the repository
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO.git](https://github.com/YOUR_USERNAME/YOUR_REPO.git)
cd YOUR_REPO

# 2. Install dependencies
npm install

# 3. Run in development mode
node index.js

# 4. Build standalone Windows executable (.exe)
npx @yao-pkg/pkg . --targets node20-win-x64 --output EASY_IRL.exe
```

---

## 🌐 Support & Contact

Built by **EASY IRL**.

- **Website:** [easyirl.com.mx](https://easyirl.com.mx)
- **Email:** contacto@easyirl.com.mx

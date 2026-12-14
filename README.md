# DX Agent

[![Downloads](https://img.shields.io/github/downloads/lw5hr/dx-agent-download/total?label=downloads&cacheSeconds=3600)](https://github.com/lw5hr/dx-agent-download/releases)
[![Latest version](https://img.shields.io/github/v/release/lw5hr/dx-agent-download?sort=semver&label=version)](https://github.com/lw5hr/dx-agent-download/releases/latest)

**DX Agent** watches the DX cluster and the Reverse Beacon Network, checks every spot against
your log, and tells you the moment a station you still need is on the air: a new country, band
or mode, a DXpedition that adds something, a summit or park you haven't worked. It runs on
your PC (Windows, Linux or Mac) and you use it from your browser.

*Castellano más abajo.*

![DX Agent: the alert list and a station](images/station.en.png)

## Download

**[Download the latest version](https://github.com/lw5hr/dx-agent-download/releases/latest)**
— Windows: `dx-agent-<version>-win64-setup.exe`, open it (it can add the desktop window, a beta); or,
without installing, `dx-agent-<version>-win64.zip`, unzip it and double-click `start-dx-agent.bat`.
Linux (x86_64): `dx-agent-<version>-linux-x86_64.tar.gz`, unpack it and run `./start-dx-agent.sh`.
Mac: `dx-agent-<version>-macos.tar.gz`, unpack it and double-click `start-dx-agent.command`.
Nothing to install: Python comes inside.

- **[User manual](MANUAL.en.md)** — install, first setup, the screen, alerts, tuning the
  radio, your logger, DXpeditions, POTA/SOTA, the map, the CQ DX Marathon, LoTW, the logbook.
- [Technical documentation](docs/DOCUMENTATION.md) — every setting and how it works inside.
- Problems or ideas: [Issues](https://github.com/lw5hr/dx-agent-download/issues).
- Questions and conversations: [GitHub Discussions](https://github.com/lw5hr/dx-agent-download/discussions).
- Page for sharing: **https://lw5hr.github.io/dx-agent-download/** (and [/es/](https://lw5hr.github.io/dx-agent-download/es/) in Spanish) — screenshots and the answers to the usual questions, to send someone instead of the whole README.

What it does:

- Alerts for **ATNO**, new band, new mode, DXpeditions you need, and your watchlist, from the
  cluster and the RBN (CW, RTTY, FT8/FT4). The modes are picked group by group or one by one, and
  what counts as a new mode can be the exact mode (FT8 without RTTY).
- **Ventanas:** when each country you still need is heard from near you, hour by hour, and an
  **ITS HOUR** alert at the top of each UTC hour.
- **Bandmap:** with a radio, a strip beside the list with the band around the VFO, the stations in
  their alert's colour, zoom, a rail with the whole band, CW/SSB/DIGI labels and a click to tune;
  two strips with two radios.
- **DXpeditions** from NG3K, 425 DX News and Club Log, with what each one adds to your log and
  whether you're in their log.
- **Near you:** whether the station is being heard close to your QTH, and whether your own
  signal gets to it.
- **Propagation:** VOACAP built in, the chance of a QSO with each station this hour; and an alert
  when 6 m or 2 m opens around you.
- **LoTW:** who uploads, and your own confirmations.
- **Tune** your radio with one click (Log4OM, N1MM, DXLog.net, OmniRig, Hamlib, flrig, DXLab, WSJT-X), with
  the call filled in in Log4OM and WSJT-X; with a FlexRadio on AetherSDR (TCI, in testing) the alerts
  also show on its panadapter.
- **POTA, SOTA, IOTA, WWFF** and more, with the summits and parks you haven't worked.
- A **world map** with your DXCC and WAZ standing and your Maidenhead grid squares (VUCC, FFMA); click a country to see what you have of it. Its layers menu adds the admin-1 borders and the CQ or ITU zones, and the **APRS layer** shows the iGates, digipeaters and RF links near you.
- The **CQ DX Marathon**, the year or the Sprint: your countries and zones, and alerts for the
  ones you still need.
- **Several callsigns** (a contest call, say), each with its own log, counted together.
- Your new QSOs counted at once: straight from Log4OM, or over UDP from N1MM Logger+,
  DXLog.net, HRD and WSJT-X.
- **Its own logbook** (experimental): log, edit and filter your QSOs in DX Agent, upload them to
  LoTW and Club Log, and see who confirmed.

---

# DX Agent (castellano)

**DX Agent** vigila el DX cluster y la Reverse Beacon Network, compara cada spot con tu log y te
avisa apenas sale al aire una estación que necesitás: un país, una banda o un modo nuevos, una
DXpedición que te suma algo, una cumbre o un parque que no trabajaste. Para Windows, Linux y Mac: corre en tu
PC y se usa desde el navegador.

![DX Agent: la lista de alertas y una estación](images/station.es.png)

## Descarga

**[Bajar la última versión](https://github.com/lw5hr/dx-agent-download/releases/latest)**
— Windows: `dx-agent-<versión>-win64-setup.exe`, abrilo (puede sumar la ventana de escritorio, una
beta); o, sin instalar, `dx-agent-<versión>-win64.zip`, descomprimilo y hacé doble clic en
`start-dx-agent.bat`. Linux (x86_64): `dx-agent-<versión>-linux-x86_64.tar.gz`, descomprimilo y
corré `./start-dx-agent.sh`. Mac: `dx-agent-<versión>-macos.tar.gz`, descomprimilo y hacé doble
clic en `start-dx-agent.command`. No hay nada que instalar: trae Python adentro.

- **[Manual de usuario](MANUAL.es.md)** — instalación, primera configuración, la pantalla,
  alertas, sintonizar la radio, tu programa de log, DXpediciones, POTA/SOTA, el mapa, el CQ DX
  Marathon, LoTW, el logbook.
- [Documentación técnica](docs/DOCUMENTACION.md) — todas las opciones y cómo funciona por
  dentro.
- Problemas o ideas: [Issues](https://github.com/lw5hr/dx-agent-download/issues).
- Preguntas y conversaciones: [Discussions de GitHub](https://github.com/lw5hr/dx-agent-download/discussions).

---

Made by / Creado por Diego – LW5HR · Collaborators / Colaboradores: **Javi – LU5FF** (QA Product Advocate), Franco – LU2PWY, Juan Pablo – LU9HVR, Gustavo – LU7HW, Daniel – LU1HLH

Free software, [MIT License](LICENSE) / Software libre, licencia MIT.

We have no intention of making money with DX Agent: a contribution helps us keep it going. / No tenemos intención de ganar dinero con DX Agent: un aporte nos ayuda a seguir adelante.

Thanks for their support / Gracias por su aporte: Pancho – LU4DCW, Javi – LU5FF, Enrique – CP6UA, Murf – N7UVH

Support DX Agent / Apoyá DX Agent:
[Ko-fi](https://ko-fi.com/lw5hr) · [PayPal](https://paypal.me/diegodimunzio1) ·
[Cafecito](https://cafecito.app/lw5hr) (also with crypto / también con cripto) ·
[Wise](https://wise.com/pay/me/diegod2572) (card or bank transfer / tarjeta o transferencia)

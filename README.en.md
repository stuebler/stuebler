# Moritz Stübler

### Home server · Electronics · Electrical engineering · Cycling · [Deutsche Version](README.md)

![Docker](https://img.shields.io/badge/Docker-Container--based-2496ED?logo=docker&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Smart%20Home-18BCF2?logo=homeassistant&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Network%20%26%20DNS-F38020?logo=cloudflare&logoColor=white)
![PaperMC](https://img.shields.io/badge/Minecraft-Paper-46A545?logo=minecraft&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)

## About me

My name is Moritz Stübler. My main focus at the moment is building and running my own home server. I am particularly interested in Docker, networking, Home Assistant, web hosting and Minecraft server administration.

I am also interested in electronics and want to focus more strongly on **electrical engineering** in the future. In about a year, I plan to start pursuing this field through an HTL technical school or vocational training. Practical experimentation is an important part of how I learn: I deploy services, test configurations and adapt solutions to my own infrastructure.

I can work with HTML and CSS, and I am familiar with Windows and Linux. Tools I regularly use include Visual Studio Code, Git and Cloudflare. For some projects, I use ChatGPT to help with code drafts, configuration and documentation; I adapt the results and operate the services in my own environment.

## Main interests

- **Home server and Docker:** Self-hosting services, managing containers and connecting systems.
- **Smart home:** Home Assistant and automations.
- **Networking and web services:** DNS, Dynamic DNS, Cloudflare, tunnels and web hosting.
- **Minecraft:** Running a Paper server with separate worlds and permission levels.
- **Electronics and SDR:** Experimenting with radio technology and Software Defined Radio.
- **Cycling:** Going on rides and documenting them – [report about my latest ride (German)](radfahren.md).

## My infrastructure

I use a **ThinkCentre** as the central server for Home Assistant and Minecraft. I also run Raspberry Pi systems for smaller and specialised services. Containers are managed with Docker and Portainer.

I tried Proxmox VE but discontinued it: running several virtual machines required more CPU capacity than was available. I therefore currently run Docker containers directly instead of using a virtualisation layer.

### Architecture overview

```mermaid
flowchart TB
    Internet((Internet))
    Cloudflare["Cloudflare<br/>DNS · Zero Trust · Tunnels · Workers · Turnstile"]
    DDNS["connection-ip.stuebler.org<br/>Dynamic DNS<br/>TCP · UDP · mail server connections"]
    Tunnel["Cloudflare Tunnel"]
    Cloudflared["cloudflared"]
    ThinkCentre["ThinkCentre<br/>Docker"]
    HA["Home Assistant"]
    MC["Paper Minecraft<br/>city · dev"]
    Stalwart["Stalwart<br/>(planned)"]
    Pi["Raspberry Pi systems<br/>Docker"]
    Database["public_database<br/>Nginx web server"]
    Traccar["Traccar"]
    OWRX["OpenWebRX+"]
    NAS["NAS<br/>Shares · backups · file exchange"]
    SDR["SDRplay RSPduo"]
    Portainer["Portainer<br/>Docker web interface"]

    Internet --> Cloudflare
    Cloudflare --> Tunnel --> Cloudflared
    Cloudflared --> Database
    Cloudflared --> Traccar
    Cloudflared --> OWRX
    Cloudflare --> DDNS
    DDNS -.->|"direct protocol connections"| ThinkCentre
    ThinkCentre --> HA
    ThinkCentre --> MC
    ThinkCentre -.-> Stalwart
    Pi --> Database
    Pi --> Traccar
    Pi --> OWRX
    Database -->|"publishes a NAS directory"| NAS
    OWRX --> SDR
    Portainer -.->|"manages Docker"| ThinkCentre
    Portainer -.->|"manages Docker"| Pi
```

*The diagram shows the logical layout of the services. Not every connection represents a separate physical network path.*

## Active projects

### 1. Docker server and container management

Docker is the foundation of my server environment. The main systems are:

- **ThinkCentre:** Home Assistant and the Minecraft Paper server.
- **Raspberry Pi:** Cloudflare DDNS, Cloudflared, `public_database`, Traccar and OpenWebRX+.
- **Portainer:** Web interface for managing the Docker environment.

### 2. Home Assistant

Home Assistant runs as a Docker container on the ThinkCentre. One current use is reminders about open windows.

Additional smart-home features are planned, including smart plugs, remote control of my PC and smartphone, and a speaker in the kitchen.

### 3. Minecraft server

I run my own **Paper server** with two worlds:

- **city:** The main city and building world.
- **dev:** A separate development world for unpublished builds, templates, copies and tests. Larger building ideas can be prepared and tested there.

Important plugins and tools:

- **FastLoginPlus** – authentication; my own bots can sign in using the designated access method.
- **Axiom** – my primary building tool.
- **BlueMap** – publishes the world as a web map, so visitors do not need to install Minecraft.
- **EssentialsX** – core server features.
- **ImageFrame** – displays images in the game.
- **LuckPerms** – manages groups and permissions.
- **Sit and Lay** – adds sitting and lying features.

Visitors have limited permissions to view and interact with the world. Friends receive additional permissions.

### 4. Networking, DNS and Cloudflare

Cloudflare handles several parts of my infrastructure:

- DNS management for my domains and subdomains.
- Cloudflare Zero Trust and tunnels for published web services.
- Cloudflare Workers, including the contact form API.
- Turnstile for CAPTCHA protection.
- Dynamic DNS using [favonia/cloudflare-ddns](https://github.com/favonia/cloudflare-ddns).

The hostname `connection-ip.stuebler.org` is continuously updated to point to my current public IP address. It acts as a shared connection point for services that need direct TCP or UDP access and is also intended for the planned mail server.

### 5. NAS and public_database

My NAS provides several separate shares, as well as storage for backups and file exchange between devices.

With **public_database**, I run an Nginx web server on a Raspberry Pi. It publishes a designated NAS directory under `database.stuebler.org`. Its contents can be accessed through the corresponding paths.

Backups are currently made manually. More extensive backup automation is planned.

### 6. Traccar

Traccar runs as a Docker service on a Raspberry Pi. Its container configuration is managed through a Compose file.

### 7. OpenWebRX+ and SDR

I run **OpenWebRX+** on a Raspberry Pi system together with an **SDRplay RSPduo**. It provides web-based access to my SDR receiving setup.

**SatDump** is planned as an additional SDR project.

### 8. Websites, domains and web services

My web projects use GitHub Pages, Nginx and Cloudflare. Several sites share an AI-assisted HTML/CSS foundation that I have adapted. It includes responsive layouts, headers and navigation, cards, liquid-glass effects, buttons, typography, photo grids, iframes, code blocks and form fields.

| Domain / area | Purpose |
|---|---|
| `stuebler.org` | Main website hosted with GitHub Pages |
| `sabine.stuebler.org` | Business website with information about personal care services and soldering courses |
| `georg.stuebler.org` | OpenWebRX and link overview |
| `assets.stuebler.org` | Shared stylesheets, footer, error-page backgrounds and favicon; a Minecraft resource pack is planned |
| `services.stuebler.org` | Service overview, notifications and Resend mail service |
| `database.stuebler.org` | Access to the published area of `public_database` |
| `connection-ip.stuebler.org` | Dynamic DNS hostname for direct connections |
| `owrx` and `bluemap` | Technical hostnames or aliases for embedded services |

The former `moritz` subdomain was discontinued. My personal profile is now hosted here on GitHub.

### 9. Contact form and contact API

The contact form is complete. It uses a shared CSS foundation, standard client-side validation and a Cloudflare Worker as its API.

A honeypot and Cloudflare Turnstile help protect it against automated submissions. The `?from` parameter determines which designated recipient receives a message. Emails are sent through Resend.

## Planned projects and ideas

The following items should not be considered completed services:

| Project | Status |
|---|---|
| Stalwart mail server | Planned |
| Automated backups | Planned; backups are currently manual |
| SatDump | Planned |
| Camera monitoring with Frigate | Idea for a future Raspberry Pi project |
| Smart plugs and additional Home Assistant controls | Planned |
| PC and smartphone remote control through the smart home | Planned |
| Kitchen speaker and tablet as a wall panel or additional display | Planned |
| Additional custom Minecraft bots and automation | Planned |
| Minecraft resource pack | In planning |
| Minecraft subway network and Backrooms project | Early ideas, not yet in planning |

## Technologies and tools

**Server and containers:** Docker, Portainer, Nginx, Raspberry Pi

**Smart home:** Home Assistant

**Networking and web:** Cloudflare DNS, Zero Trust, Tunnels, Workers, Turnstile, Dynamic DNS, GitHub Pages

**Minecraft:** Paper, FastLoginPlus, Axiom, BlueMap, EssentialsX, ImageFrame, LuckPerms, Sit and Lay

**SDR:** OpenWebRX+, SDRplay RSPduo

**Web development and management:** HTML, CSS, Visual Studio Code, Git

---

*This overview describes the current state of my projects. Active services, planned improvements and early ideas are deliberately listed separately.*

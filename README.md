# Moritz Stübler

### Homeserver · Elektronik · Elektrotechnik · Radfahren · [English version](README.en.md)

![Docker](https://img.shields.io/badge/Docker-Container--based-2496ED?logo=docker&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Smart%20Home-18BCF2?logo=homeassistant&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Network%20%26%20DNS-F38020?logo=cloudflare&logoColor=white)
![PaperMC](https://img.shields.io/badge/Minecraft-Paper-46A545?logo=minecraft&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)

## Über mich

Ich heiße Moritz Stübler. Mein aktueller Schwerpunkt ist der Aufbau und Betrieb meines eigenen Homeservers. Dabei beschäftige ich mich besonders mit Docker, Netzwerktechnik, Home Assistant, Webhosting und Minecraft-Serveradministration.

Außerdem interessiere ich mich für Elektronik und möchte mich künftig stärker auf **Elektrotechnik** konzentrieren. In etwa einem Jahr plane ich, diesen Weg über eine HTL oder eine berufliche Ausbildung zu beginnen. Praktisches Ausprobieren ist für mich ein wichtiger Teil des Lernens: Ich baue Dienste auf, teste Konfigurationen und passe Lösungen an meine eigene Infrastruktur an.

HTML und CSS kann ich anwenden. Windows und Linux sind mir als Betriebssysteme vertraut. Zu meinen regelmäßig verwendeten Werkzeugen gehören Visual Studio Code, Git und Cloudflare. Bei einzelnen Projekten nutze ich ChatGPT als Unterstützung für Codeentwürfe, Konfigurationen und Dokumentation; die Ergebnisse passe ich an und betreibe sie in meiner Umgebung.

## Schwerpunkte

- **Homeserver und Docker:** Dienste selbst hosten, Container verwalten und miteinander verbinden.
- **Smart Home:** Home Assistant und eigene Automatisierungen.
- **Netzwerk und Webdienste:** DNS, Dynamic DNS, Cloudflare, Tunnels und Webhosting.
- **Minecraft:** Einen eigenen Paper-Server mit getrennten Welten und abgestuften Spielerrechten betreiben.
- **Elektronik und SDR:** Mit Funktechnik und Software Defined Radio experimentieren.
- **Radfahren:** Touren unternehmen und dokumentieren – [Bericht über meine letzte Tour](radfahren.md).

## Meine Infrastruktur

Ich verwende einen **ThinkCentre** als zentralen Server für Home Assistant und Minecraft. Ergänzend betreibe ich Raspberry-Pi-Systeme für kleinere und spezialisierte Dienste. Die Container werden mit Docker betrieben und über Portainer verwaltet.

Proxmox VE habe ich ausprobiert, aber wieder verworfen: Mehrere virtuelle Maschinen waren für die verfügbare CPU-Leistung zu aufwendig. Deshalb setze ich derzeit direkt auf Docker-Container statt auf eine Virtualisierungsschicht.

### Architekturübersicht

```mermaid
flowchart TB
    Internet((Internet))
    Cloudflare["Cloudflare<br/>DNS · Zero Trust · Tunnels · Workers · Turnstile"]
    DDNS["connection-ip.stuebler.org<br/>Dynamic DNS<br/>TCP · UDP · Mailserver-Verbindungen"]
    Tunnel["Cloudflare Tunnel"]
    Cloudflared["cloudflared"]
    ThinkCentre["ThinkCentre<br/>Docker"]
    HA["Home Assistant"]
    MC["Paper Minecraft<br/>city · dev"]
    Stalwart["Stalwart<br/>(geplant)"]
    Pi["Raspberry-Pi-Systeme<br/>Docker"]
    Database["public_database<br/>Nginx-Webserver"]
    Traccar["Traccar"]
    OWRX["OpenWebRX+"]
    NAS["NAS<br/>Freigaben · Backups · Dateiaustausch"]
    SDR["SDRplay RSPduo"]
    Portainer["Portainer<br/>Docker-Weboberfläche"]

    Internet --> Cloudflare
    Cloudflare --> Tunnel --> Cloudflared
    Cloudflared --> Database
    Cloudflared --> Traccar
    Cloudflared --> OWRX
    Cloudflare --> DDNS
    DDNS -.->|"direkte Protokollverbindungen"| ThinkCentre
    ThinkCentre --> HA
    ThinkCentre --> MC
    ThinkCentre -.-> Stalwart
    Pi --> Database
    Pi --> Traccar
    Pi --> OWRX
    Database -->|"veröffentlicht ein NAS-Verzeichnis"| NAS
    OWRX --> SDR
    Portainer -.->|"verwaltet Docker"| ThinkCentre
    Portainer -.->|"verwaltet Docker"| Pi
```

*Die Grafik zeigt die logische Aufteilung der Dienste. Nicht jede Verbindung stellt einen eigenen physischen Netzwerkweg dar.*

## Laufende Projekte

### 1. Docker-Server und Containerverwaltung

Docker ist die Grundlage meiner Serverumgebung. Die wichtigsten Systeme sind:

- **ThinkCentre:** Home Assistant und der Minecraft-Paper-Server.
- **Raspberry Pi:** Cloudflare DDNS, Cloudflared, `public_database`, Traccar und OpenWebRX+.
- **Portainer:** Weboberfläche zur Verwaltung der Docker-Umgebung.

### 2. Home Assistant

Home Assistant läuft als Docker-Container auf dem ThinkCentre. Aktuell nutze ich ihn unter anderem für Erinnerungen an offene Fenster.

Weitere Smart-Home-Funktionen sind geplant, darunter smarte Steckdosen, die Fernsteuerung von PC und Smartphone sowie ein Lautsprecher in der Küche.

### 3. Minecraft-Server

Ich betreibe einen eigenen **Paper-Server** mit zwei Welten:

- **city:** Die eigentliche Stadt- und Bauwelt.
- **dev:** Eine separate Entwicklungswelt für unveröffentlichte Bauwerke, Vorlagen, Kopien und Tests. Auch größere Bauideen können dort vorbereitet und ausprobiert werden.

Wichtige Plugins und Werkzeuge:

- **FastLoginPlus** – Authentifizierung; eigene Bots können sich über den vorgesehenen Zugang anmelden.
- **Axiom** – mein wichtigstes Werkzeug für Bauarbeiten.
- **BlueMap** – macht die Welt als Webkarte sichtbar, ohne dass Besucher Minecraft installieren müssen.
- **EssentialsX** – grundlegende Serverfunktionen.
- **ImageFrame** – Bilder im Spiel darstellen.
- **LuckPerms** – Verwaltung von Gruppen und Rechten.
- **Sit and Lay** – zusätzliche Sitz- und Liegefunktionen.

Besucher erhalten eingeschränkte Rechte zum Anschauen und Interagieren. Freunde bekommen weitergehende Berechtigungen.

### 4. Netzwerk, DNS und Cloudflare

Cloudflare übernimmt mehrere Aufgaben in meiner Infrastruktur:

- DNS-Verwaltung meiner Domains und Subdomains.
- Cloudflare Zero Trust und Tunnels für veröffentlichte Webdienste.
- Cloudflare Workers, unter anderem für die Kontaktformular-API.
- Turnstile als CAPTCHA-Schutz.
- Dynamic DNS über [favonia/cloudflare-ddns](https://github.com/favonia/cloudflare-ddns).

Der Hostname `connection-ip.stuebler.org` wird laufend auf meine aktuelle öffentliche IP-Adresse aktualisiert. Er dient als gemeinsamer Verbindungspunkt für Dienste, die direkt über TCP oder UDP erreichbar sein müssen, und ist auch für den geplanten Mailserver vorgesehen.

### 5. NAS und public_database

Mein NAS stellt mehrere getrennte Freigaben bereit. Dazu kommen Backups und ein Bereich für den Dateiaustausch zwischen Geräten.

Mit **public_database** betreibe ich einen Nginx-Webserver auf einem Raspberry Pi. Er veröffentlicht ein dafür vorgesehenes NAS-Verzeichnis unter `database.stuebler.org`. Die Inhalte können über entsprechende Pfade aufgerufen werden.

Backups werden derzeit manuell erstellt. Eine weitergehende Backup-Automatisierung ist geplant.

### 6. Traccar

Traccar läuft als Docker-Dienst auf einem Raspberry Pi. Die Container-Konfiguration wird über eine Compose-Datei verwaltet.

### 7. OpenWebRX+ und SDR

Ich betreibe **OpenWebRX+** auf einem Raspberry-Pi-System in Verbindung mit einem **SDRplay RSPduo**. Damit stelle ich einen webbasierten Zugang zu meinem SDR-Empfangssystem bereit.

**SatDump** ist als ergänzendes SDR-Projekt geplant.

### 8. Websites, Domains und Webdienste

Meine Webprojekte verwenden GitHub Pages, Nginx und Cloudflare. Für mehrere Seiten nutze ich eine gemeinsame, KI-unterstützt erstellte und von mir angepasste HTML-/CSS-Grundlage. Sie enthält unter anderem responsive Layouts, Header und Navigation, Cards, Liquid-Glass-Effekte, Buttons, Textstile, Fotogitter, Iframes, Codeblöcke und Formularfelder.

| Domain / Bereich | Aufgabe |
|---|---|
| `stuebler.org` | Zentrale Website auf GitHub Pages |
| `sabine.stuebler.org` | Geschäftliche Website mit Informationen zu Personenbetreuung und Lötkursen |
| `georg.stuebler.org` | OpenWebRX und Linkübersicht |
| `assets.stuebler.org` | Gemeinsame Stylesheets, Footer, Hintergründe für Fehlermeldungen und Favicon; ein Minecraft-Ressourcenpaket ist geplant |
| `services.stuebler.org` | Dienstübersicht, Meldungen und Resend-Mailservice |
| `database.stuebler.org` | Zugriff auf den veröffentlichten Bereich von `public_database` |
| `connection-ip.stuebler.org` | Dynamic-DNS-Hostname für direkte Verbindungen |
| `owrx` und `bluemap` | Technische Hostnamen bzw. Aliase für eingebundene Dienste |

Die frühere `moritz`-Subdomain wurde eingestellt. Das persönliche Profil befindet sich nun hier auf GitHub.

### 9. Kontaktformular und Kontakt-API

Das Kontaktformular ist fertiggestellt. Es verwendet eine gemeinsame CSS-Grundlage, clientseitige Standardprüfungen und einen Cloudflare Worker als API.

Zum Schutz vor automatisierten Einsendungen kommen ein Honeypot und Cloudflare Turnstile zum Einsatz. Über den `?from`-Parameter wird festgelegt, an welchen vorgesehenen Empfänger eine Nachricht weitergeleitet wird. Der Versand erfolgt über Resend.

## Geplante Projekte und Ideen

Die folgenden Punkte sind noch nicht als fertige Dienste zu verstehen:

| Projekt | Status |
|---|---|
| Stalwart-Mailserver | Geplant |
| Automatisierte Backups | Geplant; aktuell manuelle Backups |
| SatDump | Geplant |
| Kameraüberwachung mit Frigate | Idee für ein späteres Raspberry-Pi-Projekt |
| Smarte Steckdosen und weitere Home-Assistant-Steuerungen | Geplant |
| PC- und Smartphone-Fernsteuerung über das Smart Home | Geplant |
| Lautsprecher in der Küche und Tablet als Wandpanel bzw. zusätzlicher Bildschirm | Geplant |
| Weitere eigene Minecraft-Bots und Automatisierungen | Geplant |
| Minecraft-Ressourcenpaket | In Planung |
| U-Bahn-Netzwerk und Backrooms-Projekt in Minecraft | Erste Ideen, noch nicht in Planung |

## Technologien und Werkzeuge

**Server und Container:** Docker, Portainer, Nginx, Raspberry Pi

**Smart Home:** Home Assistant

**Netzwerk und Web:** Cloudflare DNS, Zero Trust, Tunnels, Workers, Turnstile, Dynamic DNS, GitHub Pages

**Minecraft:** Paper, FastLoginPlus, Axiom, BlueMap, EssentialsX, ImageFrame, LuckPerms, Sit and Lay

**SDR:** OpenWebRX+, SDRplay RSPduo

**Webentwicklung und Verwaltung:** HTML, CSS, Visual Studio Code, Git

---

*Diese Übersicht beschreibt den aktuellen Stand meiner Projekte. Laufende Dienste, geplante Erweiterungen und erste Ideen sind bewusst voneinander getrennt.*

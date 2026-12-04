# Docker containers laten communiceren via een extern netwerk

Handleiding voor containers in **verschillende compose-files** (bijvoorbeeld Sonarr, Radarr en SABnzbd) die elkaar via de containernaam moeten vinden.

## Inhoud

- [Hoe het werkt](#hoe-het-werkt)
- [Stap 1: het netwerk eenmalig aanmaken](#stap-1-het-netwerk-eenmalig-aanmaken)
- [Stap 2: elke compose-file aanpassen](#stap-2-elke-compose-file-aanpassen)
- [Stap 3: starten](#stap-3-starten)
- [Stap 4: testen welke containers zijn gekoppeld](#stap-4-testen-welke-containers-zijn-gekoppeld)
- [Stap 5: de applicaties instellen](#stap-5-de-applicaties-instellen)
- [Handige extra's](#handige-extras)
- [Problemen oplossen](#problemen-oplossen)
- [Netwerk opruimen](#netwerk-opruimen)
- [Tip voor volumes](#tip-voor-volumes)

## Hoe het werkt

Elke compose-file (project) maakt standaard zijn eigen netwerk aan, zoals `sonarr_default`. Containers in verschillende netwerken kunnen elkaar niet bereiken. Door één gedeeld netwerk aan te maken en alle stacks daaraan te koppelen, kunnen ze elkaar vinden via de ingebouwde Docker DNS (`127.0.0.11`).

Die lookup gebeurt lokaal in de Docker daemon en raakt je router of externe DNS niet. mDNS is dus niet nodig.

```mermaid
flowchart LR
    subgraph media["Docker netwerk: media"]
        sonarr["sonarr:8989"]
        radarr["radarr:7878"]
        sabnzbd["sabnzbd:8080"]
    end
    sonarr -- "sabnzbd:8080" --> sabnzbd
    radarr -- "sabnzbd:8080" --> sabnzbd
```

## Stap 1: het netwerk eenmalig aanmaken

Dit doe je één keer per Docker-host, buiten compose om:

```bash
docker network create media
```

Controleer of het netwerk bestaat:

```bash
docker network ls
```

Je ziet `media` in de lijst met driver `bridge`. Het netwerk blijft bestaan bij `docker compose down` en bij een reboot.

## Stap 2: elke compose-file aanpassen

Voeg in elke stack twee dingen toe:

1. de service koppelen aan het netwerk
2. onderaan het netwerk als extern declareren

```yaml
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    networks:
      - media
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Amsterdam
    volumes:
      - /opt/docker/sonarr/config:/config
      - /mnt/multimedia/data:/data
    ports:
      - 8989:8989
    restart: unless-stopped

networks:
  media:
    external: true
```

Herhaal dit voor Radarr en SABnzbd. Alleen `container_name`, de image en de poorten verschillen.

## Stap 3: starten

```bash
docker compose up -d
```

> [!NOTE]
> Na een netwerkwijziging moet de container opnieuw aangemaakt worden. `docker compose up -d` doet dat automatisch, een simpele `restart` volstaat niet.

## Stap 4: testen welke containers zijn gekoppeld

Toon alle containers op het netwerk:

```bash
docker network inspect media
```

De sectie `Containers` toont naam en IP-adres per container. Voor een compactere weergave:

```bash
docker network inspect media --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
```

Test of naamresolutie werkt vanuit een container:

```bash
docker exec -it sonarr getent hosts sabnzbd
```

Je krijgt een IP-adres terug als het werkt. Als `ping` in de image zit, kan ook:

```bash
docker exec -it sonarr ping -c 2 sabnzbd
```

Test ook of de poort bereikbaar is (als `curl` aanwezig is):

```bash
docker exec -it sonarr curl -sI http://sabnzbd:8080
```

## Stap 5: de applicaties instellen

Gebruik de containernaam als hostnaam en de **interne** poort van de container, niet de poort uit `ports:`.

| Van | Naar | Host | Poort |
|---|---|---|---|
| Sonarr / Radarr | SABnzbd | `sabnzbd` | `8080` |
| SABnzbd / Prowlarr | Sonarr | `sonarr` | `8989` |
| SABnzbd / Prowlarr | Radarr | `radarr` | `7878` |

## Handige extra's

### Een alias toevoegen

Extra naam voor dezelfde container:

```yaml
services:
  sabnzbd:
    networks:
      media:
        aliases:
          - usenet
```

### Naast het gedeelde netwerk ook een eigen netwerk houden

Bijvoorbeeld voor een database. Zodra je `networks:` opgeeft, wordt `default` niet meer automatisch toegevoegd:

```yaml
services:
  sonarr:
    networks:
      - media
      - default
```

### Poorten niet publiceren

Voor services die alleen intern bereikt worden is de `ports:` mapping niet nodig. Die is alleen bedoeld voor toegang van buiten Docker, bijvoorbeeld voor de webinterface.

## Problemen oplossen

| Melding of symptoom | Oorzaak en oplossing |
|---|---|
| `network media declared as external, but could not be found` | Netwerk bestaat nog niet. Voer `docker network create media` uit. |
| Hostnaam wordt niet gevonden | Container hangt niet aan `media`. Controleer met `docker network inspect media` en maak de container opnieuw aan met `docker compose up -d`. |
| Verbinding geweigerd | Verkeerde poort. Gebruik de interne containerpoort, niet de host-poort. |
| Namen conflicteren | Namen moeten uniek zijn over alle stacks. Gebruik een unieke `container_name` of een alias. |
| Naamresolutie werkt helemaal niet | Controleer dat het een user-defined netwerk is. Het standaard `bridge` netwerk ondersteunt geen naamresolutie. |

## Netwerk opruimen

Verwijderen kan pas als geen enkele container er nog aan gekoppeld is:

```bash
docker network rm media
```

## Tip voor volumes

Mount `/mnt/multimedia/data:/data` identiek in Sonarr, Radarr en SABnzbd. Zo kunnen ze hardlinken en bestanden atomisch verplaatsen zonder te kopiëren.

Gebruik voor configmappen bij voorkeur absolute paden in plaats van `.config`, zodat je config niet kwijtraakt als je de compose-file verplaatst.

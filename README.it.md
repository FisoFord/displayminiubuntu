<p align="center">
  <a href="README.md">Español</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.fr.md">Français</a> ·
  <b>Italiano</b>
</p>

<h1 align="center">MiniDisplay Web</h1>

<p align="center">
  <b>Monitora il tuo server Linux su un display USB da 3,5" e gestiscilo dal browser.</b><br>
  Quattro layout, sfondi rotanti, metriche CPU/RAM/GPU/disco e stato di servizi e container.
</p>

<p align="center">
  <img src="docs/web-diseno.png" alt="Editor di MiniDisplay Web" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/licenza-MIT-22c55e" alt="MIT">
</p>

---

## Cosa fa

MiniDisplay Web trasforma un display USB da 3,5" in un pannello di stato per il
tuo server, senza dipendere da software Windows:

- **Quattro layout** pronti (Minimal, Proxmox, Neon e Classico), scelti con una
  spunta dall'interfaccia web.
- **Sfondi decorativi**: carica più immagini, attiva la rotazione e regola
  opacità, sfocatura, tinta e sfumatura per mantenere i dati leggibili.
- **Metriche in tempo reale**: CPU, RAM, swap, GPU (uso, VRAM e temperatura),
  disco (capacità, tipo, attività e I/O), rete, temperatura, load, processi,
  frequenza, uptime, servizi in errore e container.
- **GPU solo se esiste**: appare nell'intestazione, in Classico e in Servizi; se
  non c'è GPU non occupa spazio.
- **Disco intelligente**: rileva HDD/SSD/NVMe e mostra la % libera con colore
  (rosso <10%, giallo 10–30%, verde >30%) insieme alle prestazioni.
- **Interfaccia in 5 lingue**: spagnolo, inglese, portoghese, francese e italiano.
- **Vista stile Proxmox**: stato di systemd e Docker, CPU/RAM per servizio e
  azioni opzionali di avvio, arresto o riavvio.
- **Anteprima in tempo reale** del display nel browser.
- **Avvio automatico** con systemd e riconnessione automatica se l'USB si
  scollega.
- Funziona su **Ubuntu Server senza ambiente grafico**.

## Lo schermo

| Voce | Valore |
|---|---|
| Modello | Turing Smart Screen **Rev A** / clone `UsbPCMonitor 3.5"` |
| USB | `1a86:5722` (WCH CH340 in modalità CDC-ACM) |
| Numero di serie | `USB35INCHIPSV2` |
| Risoluzione | 320 × 480 (verticale), RGB565 |
| Driver | Nessuno: il kernel usa `cdc_acm` (`/dev/ttyACM0`) |

Su Linux non servono driver. L'installer crea anche il link stabile
`/dev/turing-screen` e i permessi per il gruppo `dialout`.

## Quattro layout

| Minimal | Proxmox | Neon | Classico |
|:---:|:---:|:---:|:---:|
| <img src="docs/panel-minimal.png" width="160" alt="Layout Minimal"> | <img src="docs/panel-proxmox.png" width="160" alt="Layout Proxmox"> | <img src="docs/panel-neon.png" width="160" alt="Layout Neon"> | <img src="docs/panel-classic.png" width="160" alt="Layout Classico"> |
| CPU, RAM, rete, temperatura, disco e colonne servizi/container (GPU nell'intestazione) | Anelli CPU/RAM, rete, disco con libero/attività e servizi | Anelli CPU/temperatura, storici e disco | Barre, rete e riepilogo con GPU |

Una nuova installazione parte con **Minimal**. Le miniature dell'editor sono
generate con il tuo sfondo e i dati attuali. Il disco mostra il tipo
(HDD/SSD/NVMe) e la % libera; la GPU appare solo se esiste.

## Pannello web

- **Layout**: scegli uno dei quattro stili con una spunta.
- **Sfondo**: galleria con caricamento multiplo, rotazione, opacità, sfocatura,
  tinta, sfumatura e adattamento.
- **Schermo**: luminosità (20–50% consigliato) e aggiornamento (0,5–3 fps).
- **Lingua**: selettore ES/EN/PT/FR/IT nell'intestazione, salvato nel browser.
- **Servizi**: riepilogo del nodo, tabella systemd, tabella Docker e filtri.
- **Impostazioni**: diagnostica, esporta/importa configurazione e log.

### Lingue

L'interfaccia è disponibile in **spagnolo, inglese, portoghese, francese e
italiano**. Il selettore è nell'intestazione, la scelta è salvata per browser e la
lingua predefinita è lo spagnolo.

### Servizi e container

<img src="docs/web-servicios.png" alt="Vista di servizi e container" width="100%">

Nella colonna **Pannello** scegli quali unità mostrare nel widget dei servizi sul
display.

Il pannello elenca i container con una regola `sudoers` limitata a `docker ps`
(sola lettura), quindi **non serve aggiungere il tuo utente al gruppo `docker`**,
che equivale a root. Le azioni (start/stop/restart) richiedono l'installazione con
`--actions`, che aggiunge solo quei sottocomandi alla regola.

## Sfondi predefiniti

Il progetto include cinque **immagini originali** generate per MiniDisplay Web in
`webapp/defaults/backgrounds/`:

- `velero-estrellas.jpg` — veliero sotto la Via Lattea.
- `circuito.jpg` — scheda elettronica in blu e ambra.
- `botes-playa.jpg` — barche arenate su una spiaggia di sassi.
- `luna-fantasia.jpg` — valle fantastica sotto una luna rossa.
- `playa-atardecer.jpg` — spiaggia rocciosa al tramonto.

In una nuova installazione vengono copiate in
`/var/lib/minidisplay-web/backgrounds/` e attivate nella rotazione. Non serve
caricare nulla e non ci sono immagini di terze parti.

Per aggiungere altri sfondi predefiniti, inseriscili in quella cartella e
aggiorna `webapp/defaults/backgrounds.json` (oppure elimina il JSON per elencare
tutti i file).

## Installazione

### Installazione rapida (consigliata)

Su Ubuntu, un solo comando:

```bash
curl -fsSL https://raw.githubusercontent.com/FisoFord/displayminiubuntu/main/install.sh | sudo bash
```

Fa tutto: dipendenze, regola udev, copia in `/opt/minidisplay-web`, ambiente
virtuale, servizio systemd e avvio. Poi apri `http://IP_DEL_SERVER:8080` ed esci
e rientra per il gruppo `dialout`.

Opzioni:

```bash
# un'altra porta
curl -fsSL https://raw.githubusercontent.com/FisoFord/displayminiubuntu/main/install.sh | sudo bash -s -- --port 9000

# sola lettura, senza azioni sui servizi
curl -fsSL https://raw.githubusercontent.com/FisoFord/displayminiubuntu/main/install.sh | sudo bash -s -- --no-actions
```

Esegui di nuovo lo stesso comando per aggiornare; i dati in
`/var/lib/minidisplay-web` vengono conservati.

### Installazione manuale (alternativa)

```bash
sudo apt update && sudo apt install -y git
git clone https://github.com/FisoFord/displayminiubuntu.git ~/driverMiniDisplay
cd ~/driverMiniDisplay/webapp
chmod +x install.sh
sudo ./install.sh --actions
```

Apri `http://IP_DEL_SERVER:8080`. Se usi un firewall:

```bash
sudo ufw allow 8080/tcp
```

Al termine, **esci e rientra** per ottenere il gruppo `dialout` (oppure esegui
`newgrp dialout`).

### Cosa fa l'installer

1. Installa Python, `venv` e le dipendenze di sistema.
2. Copia l'app in `/opt/minidisplay-web` e crea l'ambiente virtuale.
3. Prepara i dati in `/var/lib/minidisplay-web`.
4. Crea la regola udev e il link `/dev/turing-screen`.
5. Disattiva `brltty` se presente (occupa i chip CH340).
6. Ferma `turing-smart-screen` se era attivo (condividono la porta seriale).
7. Autorizza in `sudoers` solo `docker ps` per elencare i container (e le azioni
   di servizio se usi `--actions`).
8. Crea e avvia il servizio `minidisplay-web`.

### Aggiornamento

Se hai usato il comando rapido, eseguilo di nuovo:

```bash
curl -fsSL https://raw.githubusercontent.com/FisoFord/displayminiubuntu/main/install.sh | sudo bash
```

Per un'installazione manuale:

```bash
cd ~/driverMiniDisplay
git pull
sudo ./webapp/install.sh --actions
```

La configurazione, gli sfondi e i log in `/var/lib/minidisplay-web` vengono
conservati.

Se vuoi aggiornare solo la regola dei permessi (senza reinstallare):
`sudo ./webapp/install.sh --perms --actions`.

### Monitor classico (opzionale)

Il repository include anche `linux/install.sh`, il monitor da console basato su
`turing-smart-screen-python`. Non eseguirlo insieme al pannello web: entrambi
scrivono sulla stessa porta seriale.

## Utilizzo

- `http://IP:8080/#design` — editor di layout e sfondi.
- `http://IP:8080/#services` — servizi e container.
- `http://IP:8080/#settings` — diagnostica e log.
- `http://IP:8080/?demo=1#services` — vista servizi con dati di esempio (utile
  per provare l'interfaccia senza systemd/Docker).
- Il selettore nell'intestazione cambia l'interfaccia tra **ES/EN/PT/FR/IT**.

### Autenticazione opzionale

Modifica `/etc/default/minidisplay-web`:

```ini
WEBAPP_USER=admin
WEBAPP_PASSWORD=una-password-lunga
```

e riavvia:

```bash
sudo systemctl restart minidisplay-web
```

## API

| Metodo | Percorso | Descrizione |
|---|---|---|
| `GET` | `/api/config` | Configurazione attuale |
| `PUT` | `/api/config` | Salva la configurazione |
| `GET` | `/api/state` | Metriche + stato del display |
| `GET` | `/api/preview.png` | Frame attuale del display |
| `POST` | `/api/display/push` | Forza l'invio |
| `GET` | `/api/backgrounds` | Sfondi caricati |
| `POST` | `/api/backgrounds` | Carica sfondi (`files`) |
| `DELETE` | `/api/backgrounds/<file>` | Elimina uno sfondo |
| `GET` | `/api/services` | systemd + Docker |
| `POST` | `/api/services/action` | `{scope,name,action}` |
| `GET` | `/api/presets` | Layout disponibili |
| `POST` | `/api/presets/<nome>` | Applica un layout |
| `GET` | `/api/presets/<nome>/preview.png` | Miniatura di un layout |
| `GET` | `/api/health` | Diagnostica |
| `GET` | `/api/logs?lines=150` | Ultime righe del log |

## Dati e log

| Percorso | Contenuto |
|---|---|
| `/opt/minidisplay-web` | Codice e ambiente virtuale |
| `/var/lib/minidisplay-web` | `config.json`, `backgrounds/`, `webapp.log` |
| `/etc/default/minidisplay-web` | Variabili d'ambiente |
| `/etc/systemd/system/minidisplay-web.service` | Servizio systemd |

```bash
systemctl status minidisplay-web
systemctl restart minidisplay-web
journalctl -u minidisplay-web -f
tail -f /var/lib/minidisplay-web/webapp.log
```

## Risoluzione dei problemi

**`/dev/turing-screen` non appare**

```bash
lsusb | grep 1a86
dmesg | grep -i cdc_acm
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Prova un altro cavo USB (molti caricano soltanto) e una porta diretta, senza hub.

**La porta esiste ma mancano i permessi**

```bash
sudo usermod -aG dialout "$USER"   # Arch: uucp
# poi esci e rientra
```

**Il display resta nero o `brltty` lo blocca**

```bash
sudo systemctl stop brltty-udev.service brltty.service
sudo systemctl mask brltty-udev.service brltty.service brltty@.service
# oppure rimuovilo se non usi un lettore Braille:
sudo apt remove brltty
```

**Il servizio non parte**

```bash
journalctl -u minidisplay-web -n 80
```

Controlla che `minidisplay-web` sia l'unico processo sulla porta seriale.

**Il display si scollega da solo**

Di solito è il cavo o la porta USB. L'interfaccia web riprova automaticamente; se
non torna, scollega il display per 10 secondi e ricollegalo.

**Si scalda**

È normale nella revisione A. Tieni la luminosità tra 20 e 50%.

**Non appare la temperatura o la GPU**

Su Linux la temperatura della CPU viene da `hwmon`: installa `lm-sensors` ed
esegui `sensors-detect --auto`. NVIDIA si legge con `nvidia-smi`; AMD con
`amdgpu`/sysfs. Le iGPU Intel di solito non espongono uso né temperatura. Se la
GPU esiste ma non fornisce dati, il pannello mostra `GPU n/d` e Servizi indica la
fonte. I sensori generici di Windows non sono disponibili.

**Il disco non mostra attività o latenza**

Su Linux sono calcolate da `/proc/diskstats`; su Windows mancano i tempi di I/O,
quindi si vedono solo capacità e lettura/scrittura. Il tipo (HDD/SSD/NVMe) viene
rilevato con `lsblk`/`sysfs`; in un container può apparire `ARCHIVIAZIONE`.

**WSL**

WSL2 non condivide l'USB seriale in modo affidabile. Usa Linux nativo o una VM con
l'USB passato alla macchina virtuale.

## Struttura

```
driverMiniDisplay/
├── install.sh              # installer rapido (curl | sudo bash)
├── minidisplay.py          # driver e CLI del display (Linux/Windows/macOS)
├── linux/                  # monitor classico da console (opzionale)
│   ├── install.sh
│   └── 99-turing-smart-screen.rules
├── webapp/                 # pannello web
│   ├── app.py              # Flask: API e pagine
│   ├── config.py           # impostazioni, layout e widget
│   ├── collect.py          # metriche con psutil
│   ├── render.py           # composizione del frame 320x480
│   ├── services.py         # systemd + Docker
│   ├── engine.py           # thread di rendering
│   ├── display.py          # thread di invio al display
│   ├── templates/          # interfaccia
│   ├── static/             # CSS, JS e i18n
│   ├── defaults/           # 5 sfondi originali
│   ├── requirements.txt
│   └── install.sh
├── docs/                   # screenshot del README
├── README.md               # spagnolo
├── README.en.md            # inglese
├── README.pt.md            # portoghese
├── README.fr.md            # francese
├── README.it.md            # italiano
└── LICENSE
```

## Sviluppo

```bash
cd webapp
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python app.py --no-display --port 8080
```

- `--no-display` avvia solo la web (senza display).
- `?demo=1` mostra la vista servizi con dati di esempio.
- Test rapidi del display: `python minidisplay.py --info`, `--test`.

## Autore

Sviluppato da **Fiso**.

## Crediti

- Il protocollo della revisione A è documentato dalla community
  ([Hackaday](https://hackaday.com/2023/09/11/cheap-lcd-uses-usb-serial/),
  [CNX Software](https://www.cnx-software.com/2022/04/29/turing-smart-screen-a-low-cost-3-5-inch-usb-type-c-information-display/)).
- [`turing-smart-screen-python`](https://github.com/mathoudebine/turing-smart-screen-python)
  è servito come riferimento per validare il protocollo; questo progetto è
  un'implementazione indipendente.
- I cinque sfondi predefiniti sono immagini originali generate per questo progetto.

## Licenza

MIT © 2026 Fiso. Vedi [LICENSE](LICENSE).

# TurricanRecomp — Turrican (Amiga 500) Static Recompilation [WIP]

> ⚠️ **Work in Progress:** This project is currently in active development. No playable binary releases are available yet.

**TurricanRecomp** is an experimental static recompilation project aimed at bringing the original Commodore Amiga 500 version of **Turrican** (1990) natively to modern Windows PCs without requiring a traditional Amiga emulator or Kickstart ROMs.

*(Versione italiana più in basso / Italian version below)*

---

## 📊 Current Progress & Roadmap

- [x] Boot sequence & Intro
- [x] Title screen & Menu navigation
- [x] Asset extraction pipeline (via Python script from official Factor 5 archive)
- [x] First level loading screen
- [x] 16:9 Support
- [x] In-game gameplay & collision logic (Current focus) (99%)
- [x] Sound effects & TFMX music playback (80%)
- [x] **In-game gameplay, power-up pickups & enemy AI (Current focus)**
- [x] Playable from start to finish (100%)
- [ ] Automated asset extractor & user-friendly launcher

## 📸 Development Screenshots

- Intro
![Intro](docs/screenshots/laser.png)

- Title Screen
![Title Screen](docs/screenshots/intro.png)

- Level 1
![Level 1](docs/screenshots/level1.png)

- 16:9 Support
![169](docs/screenshots/169.png)

- Save State
![savestate](docs/screenshots/Comandi_SaveState.png)

- Menù
![menu](docs/screenshots/Menu.png)

---

## 🇮🇹 Stato dei Lavori (Italiano)

> ⚠️ **Lavori in corso:** Il progetto è attualmente in fase di sviluppo attivo, è disponibile una versione alpha eseguibile pronta per il pubblico.

**TurricanRecomp** è un progetto di ricompilazione statica per portare la versione originale Commodore Amiga 500 di **Turrican** (1990) nativamente su PC Windows senza emulatori.

### Avanzamento attuale
* **Traguardo raggiunto:** Il codice ricompilato gestisce l'avvio, i menu e arriva fino al **caricamento del primo livello**.
* **Traguardo raggiunto:** Completare la logica di gioco in-level, integrare il comparto audio e automatizzare lo script Python che attualmente estrae manualmente le risorse dal pacchetto originale distribuito da Factor 5.
* **Prossimi passi:** Modernizzare la grafica, rendere i nemici random e molto più IA focused contro il giocatore.

---

## ⚖️ Disclaimer & License
This project does **not** include any copyrighted assets, ROMs, or game data. Once released, it will require the user to supply their own legal copy of the game files (such as the free backup archive distributed on the [Factor 5 website](http://factor5.com)).  
Licensed under the **GNU General Public License v3.0** (`GPL-3.0`).

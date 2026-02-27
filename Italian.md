# MeshStation (Italiano)

![Piattaforme](https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20windows-blue)
![Arch](https://img.shields.io/badge/arch-x86__64%20%7C%20ARM64-success)
![Installazione](https://img.shields.io/badge/install-portable-orange)
![Licenza](https://img.shields.io/badge/license-GPL--3.0-lightgrey)

## Benvenuto

MeshStation è un **Analizzatore Meshtastic SDR & Interfaccia Desktop**. Ascolta passivamente lo spettro RF, decodifica il traffico Meshtastic direttamente dall’etere (senza bisogno di un nodo Meshtastic) e visualizza la rete mesh in tempo reale.

> **Consigliato:** usa i **binari portabili** nelle GitHub Releases. Non serve compilare.

---

## Avvio rapido (Portable)

1) Scarica l’archivio corretto per il tuo OS / CPU  
2) Estrai l’archivio **in una cartella** (mantieni tutti i file insieme)  
3) Avvia l’eseguibile MeshStation

✅ **Completamente portable**: nessun installer, nessuna dipendenza di sistema  
✅ Nelle release è incluso anche l’engine/runtime SDR (basato su GNU Radio), già **ottimizzato**

---

## Download ultima release.

Questi link puntano sempre all’**ultima** release stabile disponibile.

### Linux
- **ARM64 (aarch64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_linux_aarch64.tar.gz
- **x86_64**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_linux_x86_64.tar.gz

### macOS
- **Apple Silicon (arm64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_macos_arm64.tar.gz
- **Intel (x86_64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_macos_x86_64.tar.gz

### Windows
- **x86_64**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_win_x86_64.zip

---

## Note d’uso

- Estrai l’archivio **completamente** prima di avviare (non avviare dall’archivio compresso).
- Mantieni l’eseguibile e i file dell’engine/runtime nella **stessa struttura di cartelle**.
- Puoi spostare la cartella dove vuoi: continuerà a funzionare (portable).

---

## Note per sviluppatori (Sorgente / Ambiente)

### Clonare la repo
```bash
git clone https://github.com/IronGiu/MeshStation.git
cd MeshStation
```

### Compilazione
La compilazione **non è necessaria** per l’uso normale.

Lo script di build per le release (`build.py`) è **privato** e viene usato solo per generare i binari portabili ufficiali.

### Engine / runtime (GNU Radio)
Se vuoi ricreare l’ambiente runtime in locale (sviluppo, ricerca, packaging), consulta le istruzioni specifiche per OS dentro la repo:

- `engine/` (how-to Linux / macOS / Windows)

> Nota: in ogni cartella dell'os specifico è contenuto uno script che auto genera e ottimizza l'ambiente runtime gnuradio, non è stato caricato già pronto per via della grandezza e della quantità di file che contiene.

---
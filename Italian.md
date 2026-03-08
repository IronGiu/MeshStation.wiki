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

## Installazione Driver RTL-SDR Linux

### 1. Installazione Rapida (Metodo Consigliato)

Nella maggior parte delle distribuzioni Linux (Ubuntu, Debian, Linux
Mint, Raspberry Pi OS), apri il terminale ed esegui:

``` bash
sudo apt update && sudo apt install rtl-sdr
```

Questo comando installa le utility necessarie per utilizzare la
chiavetta RTL-SDR.

------------------------------------------------------------------------

### 2. Test del Dispositivo

Collega la chiavetta RTL-SDR e verifica che venga riconosciuta
correttamente:

``` bash
rtl_test
```

Possibili risultati:

**Successo**

    Found 1 device(s)

Vengono mostrati messaggi con il tuner e il chip rilevati. Il
dispositivo è pronto all'uso.

**Errore: "Kernel driver is active"**\
Il sistema ha caricato i driver DVB-T invece di quelli SDR. Procedi con
il passo 3.

**Errore: "Permission denied"**\
L'utente non ha i permessi per accedere al dispositivo USB. Procedi con
il passo 4.

------------------------------------------------------------------------

### 3. Blacklist dei Driver TV (Se Necessario)

Alcuni sistemi caricano automaticamente i driver per ricevitori DVB-T
impedendo l'utilizzo in modalità SDR.

Crea il file:

``` bash
sudo nano /etc/modprobe.d/blacklist-rtl.conf
```

Inserisci:

    blacklist dvb_usb_rtl28xxu

Salva (`Ctrl+O`) ed esci (`Ctrl+X`), quindi riavvia il sistema.

------------------------------------------------------------------------

### 4. Regole Udev (Permessi per Utenti Non Root)

Se ricevi errori di permessi, aggiungi una regola udev per consentire
agli utenti normali di accedere al dispositivo:

``` bash
sudo wget -O /etc/udev/rules.d/20-rtlsdr.rules https://raw.githubusercontent.com/rtlsdrblog/rtl-sdr-blog/master/rtl-sdr.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Scollega e ricollega la chiavetta oppure riavvia il sistema per
applicare le modifiche.

------------------------------------------------------------------------

## Installazione Driver RTL-SDR Windows

### 1. Scaricare gli Strumenti Necessari

Scarica l'ultima **release RTL-SDR per Windows** da:

https://ftp.osmocom.org/binaries/windows/rtl-sdr/rtl-sdr-64bit-20260308.zip

Estrai l'archivio in una cartella, ad esempio:

    C:\rtl-sdr

------------------------------------------------------------------------

### 2. Installare il Driver USB (Zadig)

Windows installa automaticamente un **driver DVB-T per TV digitale**,
che non funziona per l'uso SDR.\
Devi sostituirlo con il **driver WinUSB**.

1.  Scarica **Zadig**: https://zadig.akeo.ie/
2.  Collega la chiavetta RTL-SDR
3.  Avvia `zadig.exe` come amministratore
4.  Vai su **Options → List All Devices**
5.  Seleziona il dispositivo RTL-SDR (di solito **Bulk-In, Interface
    0**)
6.  Scegli **WinUSB**
7.  Clicca **Install Driver**

Attendi il completamento dell'installazione.

------------------------------------------------------------------------

### 3. Test del Dispositivo

Apri il **Prompt dei comandi** nella cartella dove hai estratto gli
strumenti.

Esempio:

    cd C:\rtl-sdr

Esegui il programma di test:

    rtl_test.exe

Se tutto funziona correttamente vedrai un output simile a:

    Found 1 device(s)

Verranno mostrate anche informazioni sul tuner e sulle frequenze
supportate.

------------------------------------------------------------------------

### 4. Risoluzione dei Problemi

**Dispositivo non rilevato**

-   Verifica che la chiavetta sia collegata
-   Reinstalla il driver usando Zadig
-   Assicurati di selezionare **Bulk-In Interface 0**

**Errori o crash**

-   Chiudi eventuali software SDR già aperti
-   Scollega e ricollega la chiavetta

Se `rtl_test.exe` funziona senza errori, il dispositivo RTL-SDR è pronto
per l'uso.

------------------------------------------------------------------------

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
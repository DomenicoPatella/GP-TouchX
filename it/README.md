# GP-TouchX

🌐 [English](../README.md) · Italiano

**Superficie di controllo touch per Gig Performer** · Firmware 5.13

<p align="center"><img src="../images/Display.jpg" alt="GP-TouchX sul display rotondo Waveshare" width="480"></p>

**Indice** · [Installazione](INSTALLATION.md) · [Primo avvio](QUICK_START.md) · [Guida all'uso](USER_GUIDE.md) · [Aggiornamento](FIRMWARE_UPDATE.md) · [Ripristino](RECOVERY.md)

---

GP-TouchX trasforma la board [**Waveshare ESP32-S3-Touch-LCD-2.8C**](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C) in un controller touch rotondo per **Gig Performer**. Il dispositivo crea una propria rete Wi-Fi e comunica con Gig Performer tramite OSC: niente cavi verso il computer durante l'uso, niente mouse sul palco.


## Cosa puoi fare

- Vedere Rackspace e Variation attivi e passare al precedente o al successivo.
- Vedere Setlist, Song e Song Part attive e muoverti tra Song e Part.
- Aprire gli elenchi di Setlist, Song, Rackspace e Variation e selezionare una voce con un tocco.
- Cercare una Song per nome con la tastiera sullo schermo.
- Avviare e fermare la riproduzione.
- Regolare il tempo (BPM, anche con TAP), il Transpose globale e gli snapshot delle Part.
- Configurare rete e OSC e aggiornare il firmware dal browser, senza cavi.

## Cosa serve

- La board Waveshare ESP32-S3-Touch-LCD-2.8C ([documentazione ufficiale](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C)).
- Un cavo USB-C **per dati** (non solo ricarica), solo per la prima installazione.
- Per la prima installazione, un computer (Windows, macOS o Linux) con Google Chrome o Microsoft Edge.
- Il computer con Gig Performer, dotato di Wi-Fi.

## File della release

Scarica i file dall'[ultima release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).

| File | A cosa serve |
|---|---|
| `GP-TouchX-USB.bin` | **Prima installazione** via cavo USB. Contiene il firmware completo. Si usa anche per il ripristino. |
| `GP-TouchX-OTA.bin` | **Aggiornamento** dal browser, senza cavo, per chi ha già GP-TouchX installato. Conserva le impostazioni. |
| `SHA256SUMS.txt` | Codici di controllo per verificare che i file scaricati siano integri. |

Servono due file perché i due modi di caricare il firmware sono diversi. Il file USB contiene tutto quello che serve per partire da una board nuova; il file OTA contiene solo l'applicazione e aggiorna il dispositivo mantenendo rete, OSC e password.

## Da dove iniziare

1. [Installazione](INSTALLATION.md): carica il firmware sulla board.
2. [Primo avvio](QUICK_START.md): collega GP-TouchX al computer e a Gig Performer.
3. [Guida all'uso](USER_GUIDE.md): tutte le schermate e i comandi.

## Altri documenti

- [Aggiornamento del firmware](FIRMWARE_UPDATE.md)
- [Ripristino](RECOVERY.md) (password dimenticata o dispositivo che non funziona)
- [Novità della versione](CHANGELOG.md)
- [Licenze di terze parti](THIRD_PARTY_NOTICES.md)

## Licenza

GP-TouchX è di uso libero. Il firmware è distribuito solo come file binari; vedi [LICENSE](../LICENSE) (in inglese).

GP-TouchX è un progetto indipendente, non affiliato né approvato dai produttori di Gig Performer, Waveshare o Espressif.

---

**Indice** · [Installazione →](INSTALLATION.md)

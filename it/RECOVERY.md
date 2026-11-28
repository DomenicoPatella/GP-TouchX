# Ripristino

🌐 [English](../RECOVERY.md) · Italiano

[Indice](README.md) · [Installazione](INSTALLATION.md) · [Primo avvio](QUICK_START.md) · [Guida all'uso](USER_GUIDE.md) · [Aggiornamento](FIRMWARE_UPDATE.md) · **Ripristino**

---

## Password della pagina web dimenticata

Per tornare alla password iniziale occorre cancellare completamente la memoria della board e reinstallare il firmware. Si perdono tutte le impostazioni: rete, OSC e password.

Segui l'[installazione](INSTALLATION.md) con il metodo che preferisci, aggiungendo la cancellazione completa:

- **A. Dal browser:** seleziona **Erase all** prima di premere **Program**.

  ![esptool-js con Erase all selezionato](../images/esptool-js-erase-all.png)

- **B. Flash Download Tool:** premi **ERASE** e attendi **FINISH**, poi premi **START**.
- **C. esptool:** aggiungi `--erase-all` al comando, per esempio:
  ```
  esptool --chip esp32s3 --port PORTA --baud 921600 write-flash --erase-all 0x0 GP-TouchX-USB.bin
  ```

Poi ripeti il [primo avvio](QUICK_START.md): la password della pagina web torna quella iniziale.

La reinstallazione senza cancellazione completa azzera rete e OSC ma conserva la password che avevi impostato.

## Dispositivo che non si avvia

Se il display resta nero o il dispositivo si riavvia di continuo, reinstalla il firmware seguendo [Installazione](INSTALLATION.md). Non serve la cancellazione completa. Dopo la reinstallazione ripeti la configurazione di rete e OSC dal [primo avvio](QUICK_START.md#3-apri-la-pagina-di-configurazione).

## Il computer non vede la board

- Prova un altro cavo USB-C: deve essere un cavo dati.
- Metti la board in modalità di programmazione: tieni premuto **BOOT**, premi e rilascia **RESET**, poi rilascia **BOOT**.

---

[← Aggiornamento](FIRMWARE_UPDATE.md) · [Indice](README.md)

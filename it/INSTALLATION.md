# Installazione

🌐 [English](../INSTALLATION.md) · Italiano

[Indice](README.md) · **Installazione** · [Primo avvio](QUICK_START.md) · [Guida all'uso](USER_GUIDE.md) · [Aggiornamento](FIRMWARE_UPDATE.md) · [Ripristino](RECOVERY.md)

---

Questa procedura carica GP-TouchX su una board tramite cavo USB. Serve la prima volta; per le versioni successive usa l'[aggiornamento dal browser](FIRMWARE_UPDATE.md).

Scegli uno dei tre metodi:

- [A. Dal browser](#a-dal-browser) — Windows, macOS e Linux, senza installare nulla. **Consigliato.**
- [B. Flash Download Tool](#b-flash-download-tool) — solo Windows.
- [C. esptool da riga di comando](#c-esptool-da-riga-di-comando) — per chi usa il terminale.

## Prima di iniziare

- Scarica il file `GP-TouchX-USB.bin` dall'[ultima release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).
- Usa un cavo USB-C **per dati**: molti cavi USB-C servono solo per la ricarica.
- La prima installazione azzera le impostazioni di rete e OSC eventualmente presenti sulla board.

## A. Dal browser

Serve **Google Chrome** o **Microsoft Edge** sul computer. Safari e Firefox non sono supportati.

1. Collega la board al computer con il cavo USB-C.
2. Apri [espressif.github.io/esptool-js](https://espressif.github.io/esptool-js/).
3. Nella sezione **Program** imposta **Baudrate** su `921600` e premi **Connect**.
4. Nella finestra che si apre seleziona la porta della board e conferma. La pagina mostra il chip collegato (ESP32-S3).
5. Lascia **Flash Mode**, **Flash Frequency** e **Flash Size** su `keep` e lascia **Erase all** non selezionato.
6. Imposta **Flash Address** su `0x0` e scegli il file `GP-TouchX-USB.bin` (premi **Add File** se non compare il selettore del file). Tieni una sola riga di file.

   > **Importante:** la pagina propone `0x1000` come valore predefinito. Cambialo in `0x0`: con `0x1000` la board non si avvia.
7. Premi **Program** e attendi che nella console compaia **Hash of data verified**. La scrittura dura circa 20 secondi; con **Erase all** selezionato, la cancellazione che la precede può richiedere qualche minuto.
8. Premi **Disconnect**, poi premi il tasto **RESET** della board oppure scollega e ricollega il cavo.

   > Finché la pagina è collegata, **RESET** non avvia il firmware e il display resta nero. Premi sempre prima **Disconnect**.

## B. Flash Download Tool

1. Scarica lo strumento **Flash Download Tool** di Espressif per Windows. Il link si trova nella [documentazione Waveshare della board ESP32-S3-Touch-LCD-2.8C](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C) oppure sul sito Espressif.
2. Collega la board e avvia lo strumento. Scegli:
   - **ChipType:** `ESP32-S3`
   - **WorkMode:** `Develop`
   - **LoadMode:** `USB`
3. Nella prima riga scegli `GP-TouchX-USB.bin`, attiva la casella accanto al file e scrivi l'indirizzo `0x0`. Le altre righe devono restare vuote o disattivate.
4. Imposta **SPI SPEED** `80MHz`, **SPI MODE** `DIO` e **FLASH SIZE** `128Mbit` (16 MB).
5. Scegli la porta **COM** della board e una velocità (**BAUD**) di `921600`.
6. Premi **START** e attendi la scritta **FINISH**.
7. Premi il tasto **RESET** della board, oppure scollega e ricollega il cavo.

## C. esptool da riga di comando

Richiede Python 3.

1. Installa esptool:
   ```
   pip install esptool
   ```
2. Trova la porta della board:
   - **macOS:** `ls /dev/cu.*` (di solito la porta è `/dev/cu.usbmodem…`)
   - **Linux:** `ls /dev/ttyACM*`
   - **Windows:** Gestione dispositivi → Porte (COM e LPT)
3. Scrivi il firmware, sostituendo `PORTA` con la porta trovata:
   ```
   esptool --chip esp32s3 --port PORTA --baud 921600 write-flash 0x0 GP-TouchX-USB.bin
   ```
   Le versioni meno recenti di esptool usano `esptool.py` e `write_flash`.
4. Premi il tasto **RESET** della board.

## Se il computer non si collega alla board

Metti la board in modalità di programmazione e riprova:

1. Tieni premuto il tasto **BOOT**.
2. Premi e rilascia il tasto **RESET**.
3. Rilascia **BOOT**.

Se non compare nessuna porta, prova un altro cavo.

## Verifica

Dopo il riavvio compare la vista **RACK**. Sotto l'icona Wi-Fi in alto è indicata la versione `v5.13`.

Ora puoi passare al [primo avvio](QUICK_START.md).

---

[← Indice](README.md) · [Primo avvio →](QUICK_START.md)

# Aggiornamento del firmware

🌐 [English](../FIRMWARE_UPDATE.md) · Italiano

[Indice](README.md) · [Installazione](INSTALLATION.md) · [Primo avvio](QUICK_START.md) · [Guida all'uso](USER_GUIDE.md) · **Aggiornamento** · [Ripristino](RECOVERY.md)

---

Se GP-TouchX è già installato, puoi aggiornarlo dal browser senza cavo. Rete, impostazioni OSC e password vengono conservate.

## Procedura

1. Scarica il file `GP-TouchX-OTA.bin` dall'[ultima release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).
2. Collega il computer alla rete Wi-Fi di GP-TouchX.
3. Apri `http://192.168.4.1/update`, oppure apri `http://192.168.4.1` e scegli **Firmware Update**.
4. Accedi con utente `ota` e la tua password.
5. Premi **Scegli file** (o **Browse**) e seleziona `GP-TouchX-OTA.bin`.
6. Premi **Upload firmware** e attendi che la barra arrivi in fondo e compaia la conferma.
7. GP-TouchX si riavvia da solo. Controlla la nuova versione sul display, sotto l'icona Wi-Fi.

![Pagina Firmware Update](../images/web-update.png)

Durante l'aggiornamento non spegnere GP-TouchX e non chiudere la pagina.

## Se qualcosa va storto

- **L'invio si interrompe o compare un errore:** GP-TouchX continua a funzionare con la versione precedente. Ripeti la procedura.
- **File da usare:** per l'aggiornamento dal browser usa sempre `GP-TouchX-OTA.bin`. Il file `GP-TouchX-USB.bin` serve solo per l'installazione via cavo.
- **Il dispositivo non si avvia più:** esegui la [reinstallazione via USB](RECOVERY.md#dispositivo-che-non-si-avvia).

---

[← Guida all'uso](USER_GUIDE.md) · [Indice](README.md) · [Ripristino →](RECOVERY.md)

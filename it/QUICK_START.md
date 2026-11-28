# Primo avvio

🌐 [English](../QUICK_START.md) · Italiano

[Indice](README.md) · [Installazione](INSTALLATION.md) · **Primo avvio** · [Guida all'uso](USER_GUIDE.md) · [Aggiornamento](FIRMWARE_UPDATE.md) · [Ripristino](RECOVERY.md)

---

GP-TouchX crea una propria rete Wi-Fi. Il computer con Gig Performer si collega a questa rete e i due si scambiano i messaggi OSC.

## Dati predefiniti

| Voce | Valore |
|---|---|
| Rete Wi-Fi (SSID) | `ESP32_TOUCH_OSC` |
| Password Wi-Fi | `12345678` |
| Indirizzo di GP-TouchX | `192.168.4.1` |
| Pagina di configurazione | `http://192.168.4.1` |
| Utente pagina web | `ota` |
| Password pagina web (iniziale) | `gptouchuix-281270` |
| Indirizzo del computer con Gig Performer | `192.168.4.2` |
| Porta su cui GP-TouchX invia a Gig Performer | `11000` |
| Porta su cui GP-TouchX riceve da Gig Performer | `11001` |

La password iniziale della pagina web è uguale per tutti i dispositivi. Cambiala al primo accesso (passo 5).

## 1. Collega il computer a GP-TouchX

Accendi GP-TouchX. Sul computer con Gig Performer apri le reti Wi-Fi e collegati a `ESP32_TOUCH_OSC` con la password `12345678`.

Mentre è collegato a GP-TouchX il computer non ha accesso a Internet tramite Wi-Fi.

## 2. Controlla l'indirizzo del computer

GP-TouchX invia i comandi a `192.168.4.2`, l'indirizzo assegnato di solito al primo computer che si collega alla sua rete. Controlla l'indirizzo del tuo computer:

- **Windows:** apri il Prompt dei comandi, digita `ipconfig` e leggi la voce **Indirizzo IPv4** della scheda Wi-Fi.
- **macOS:** Impostazioni di Sistema → Wi-Fi → Dettagli della rete `ESP32_TOUCH_OSC` → **Indirizzo IP**.

Se è `192.168.4.2` puoi saltare il passo 4. Un indirizzo diverso è possibile se altri dispositivi si sono collegati prima alla rete.

## 3. Apri la pagina di configurazione

Nel browser apri `http://192.168.4.1`. Inserisci utente `ota` e la password iniziale indicata sopra.

![Pagina di configurazione](../images/web-config.png)

## 4. Imposta l'indirizzo di Gig Performer (solo se diverso)

Solo se l'indirizzo del computer non è `192.168.4.2`. Nella sezione **OSC**:

- **Gig Performer IP:** l'indirizzo del computer trovato al passo 2.
- **Remote TX port:** `11000`
- **Local RX port:** `11001`

Nella sezione **Access Point** lascia **Address mode** su `DHCP/default`.

Premi **Save and reboot**. GP-TouchX si riavvia: ricollega il computer alla rete `ESP32_TOUCH_OSC` se necessario.

## 5. Cambia la password della pagina web

Riapri `http://192.168.4.1`. Nella sezione **Change Web Password**:

1. **Current password:** la password iniziale.
2. **New password** e **Confirm new password:** una nuova password da 12 a 64 caratteri.
3. Premi **Change password**.

Il browser può chiederti di accedere di nuovo: usa utente `ota` e la nuova password. Conservala: se la dimentichi, devi eseguire il [ripristino](RECOVERY.md).

## 6. Configura Gig Performer

Apri le impostazioni OSC di Gig Performer e imposta:

| Impostazione di Gig Performer | Valore |
|---|---|
| OSC | Attivato |
| Porta di ascolto di Gig Performer | `11000` |
| Indirizzo IP del client remoto | `192.168.4.1` |
| Porta del client remoto | `11001` |

## 7. Controlla il collegamento

Guarda l'icona Wi-Fi in alto sul display di GP-TouchX:

| Colore | Significato |
|---|---|
| Grigio | Nessun computer collegato |
| Arancione | Computer collegato, nessun dato da Gig Performer |
| Verde | Collegamento con Gig Performer attivo |

Quando l'icona è verde, sul display compaiono i nomi del Rackspace e della Variation attivi. Continua con la [guida all'uso](USER_GUIDE.md).

## Se non funziona

- **Icona grigia:** il computer non è collegato alla rete `ESP32_TOUCH_OSC`.
- **Icona arancione:** controlla che **Gig Performer IP** sia l'indirizzo attuale del computer e che le porte in Gig Performer corrispondano alla tabella del passo 6. Se un firewall è attivo, consenti a Gig Performer di ricevere sulla porta `11000`.
- **La pagina web non si apre:** verifica di essere collegato a `ESP32_TOUCH_OSC` e di aver scritto `http://` e non `https://`.

La pagina di configurazione non usa una connessione cifrata: usala solo sulla rete di GP-TouchX.

---

[← Installazione](INSTALLATION.md) · [Indice](README.md) · [Guida all'uso →](USER_GUIDE.md)

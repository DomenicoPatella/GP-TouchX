# Guida all'uso

🌐 [English](../USER_GUIDE.md) · Italiano

[Indice](README.md) · [Installazione](INSTALLATION.md) · [Primo avvio](QUICK_START.md) · **Guida all'uso** · [Aggiornamento](FIRMWARE_UPDATE.md) · [Ripristino](RECOVERY.md)

---

GP-TouchX mostra sempre ciò che Gig Performer comunica come attivo. Quando tocchi un comando, il display si aggiorna appena Gig Performer conferma il cambiamento.

**Schermate:** [Rack](#vista-rack) · [Song](#vista-song) · [Song info](#song-info) · [Hub](#hub) · [Elenchi](#elenchi) · [Ricerca Song](#ricerca-song) · [Control](#control) · [Set BPM](#set-bpm)

## Elementi comuni

In alto, nelle viste RACK e SONG:

- **RACK** e **SONG** passano da una vista all'altra e portano Gig Performer nella vista corrispondente. La vista attiva è quella con la scritta piena; l'altra è attenuata.
- **Icona Wi-Fi:** stato del collegamento (grigio: nessun computer; arancione: computer collegato; verde: Gig Performer collegato).
- **Versione** del firmware, sotto l'icona Wi-Fi.

In basso:

- **PLAY / STOP** avvia o ferma la riproduzione.
- **HUB** apre la scelta degli elenchi.
- **CTRL** apre i controlli di tempo, Transpose e snapshot.

I nomi troppo lunghi scorrono automaticamente. Sotto ogni nome è indicata la posizione nell'elenco, per esempio `#2`. Se un dato non è disponibile compare `Unavailable` o `N/A`.

## Vista RACK

![Vista RACK](../images/rack.png)

- **Nome grande:** Rackspace attivo. Le frecce **‹** e **›** ai lati passano al Rackspace precedente o successivo.
- **Nome più piccolo:** Variation attiva. Le frecce ai lati passano alla Variation precedente o successiva.

## Vista SONG

![Vista SONG](../images/song.png)

- **In alto, in arancione:** Setlist corrente.
- **Nome grande:** Song attiva, con le frecce per la Song precedente o successiva. Tocca il nome per aprire [Song info](#song-info).
- **Nome più piccolo:** Song Part attiva, con le frecce per la Part precedente o successiva.

## Song info

![Song info](../images/song-info.png)

Mostra i dati della Song attiva ricevuti da Gig Performer: artista, tonalità, Transpose, BPM e tempo in chiave. **CLOSE** chiude la finestra.

## HUB

![HUB](../images/hub.png)

Scegli l'elenco da aprire: **SETLIST**, **SONG**, **RACKSPACE** o **VARIATION**. **BACK** torna alla vista da cui sei partito.

## Elenchi

| Setlist | Song | Rackspace | Variation |
|:---:|:---:|:---:|:---:|
| ![Elenco Setlist](../images/list-setlist.png) | ![Elenco Song](../images/list.png) | ![Elenco Rackspace](../images/list-rackspace.png) | ![Elenco Variation](../images/list-variation.png) |

- Trascina in verticale per scorrere: lo scorrimento non cambia nulla in Gig Performer.
- **Tocca una voce** per selezionarla in Gig Performer.
- La voce con il **bordo spesso** è quella attiva in Gig Performer. La voce **evidenziata** è quella che hai appena toccato, in attesa di conferma.
- Se scegli un Rackspace o una Variation, GP-TouchX porta prima Gig Performer nella vista Rackspace; se scegli una Song, nella vista Setlist. L'elenco resta aperto, così puoi continuare a scegliere.
- **SETLIST:** tutte le Setlist. Toccane una per renderla la Setlist corrente.
- **SONG:** le Song della Setlist corrente.
- **RACKSPACE:** tutti i Rackspace del gig.
- **VARIATION:** le Variation del Rackspace attivo.
- Nell'elenco **SONG** la **lente** in alto apre la [ricerca](#ricerca-song).
- **BACK TO HUB** torna all'HUB.

## Ricerca Song

![Ricerca Song](../images/search.png)

1. Scrivi parte del nome con la tastiera: l'elenco si filtra mentre scrivi.
2. Tocca un risultato per selezionare quella Song in Gig Performer.

Altri comandi:

- **✕** accanto al campo cancella il testo.
- **Icona tastiera** nasconde o mostra la tastiera, per vedere più risultati.
- **‹** in alto a sinistra torna all'elenco Song.

La ricerca riguarda le Song della Setlist corrente.

## CONTROL

![CONTROL](../images/control.png)

- **BPM:** il valore al centro è il tempo attuale. **−** e **+** lo diminuiscono o aumentano di 1 BPM. **TAP** batte il tempo: toccalo a ritmo. Tocca il valore per inserirlo con il [tastierino](#set-bpm).
- **TRANS.:** Transpose globale. **−** e **+** abbassano o alzano di un semitono, **RESET** torna a 0.
- **PART SNAPSHOT:** **TAKE** salva lo snapshot della Part corrente, **CLEAR** lo cancella.
- **BACK** torna alla vista RACK o SONG.

Sotto i pulsanti compare un breve messaggio sull'ultima richiesta inviata.

## Set BPM

![Set BPM](../images/set-bpm.png)

1. Inserisci il valore con il tastierino (puoi usare il punto per i decimali).
2. Premi **✓** per inviarlo a Gig Performer.

Altri comandi:

- **CANC** cancella il valore inserito.
- **SYNC** chiede a Gig Performer il tempo attuale.
- **✕** in alto chiude la finestra senza modificare il tempo.

---

[← Primo avvio](QUICK_START.md) · [Indice](README.md) · [Aggiornamento →](FIRMWARE_UPDATE.md)

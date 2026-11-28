# GP-TouchX

**Touch control surface for Gig Performer** · Firmware 5.13

<p align="center"><img src="images/Display.jpg" alt="GP-TouchX on the Waveshare round display" width="480"></p>

🌐 English · [Italiano](it/README.md)

**Index** · [Installation](INSTALLATION.md) · [First setup](QUICK_START.md) · [User guide](USER_GUIDE.md) · [Update](FIRMWARE_UPDATE.md) · [Recovery](RECOVERY.md)

---

GP-TouchX turns the [**Waveshare ESP32-S3-Touch-LCD-2.8C**](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C) board into a round touch controller for **Gig Performer**. The device creates its own Wi-Fi network and talks to Gig Performer over OSC: no cables to the computer while playing, no mouse on stage.


## What you can do

- See the active Rackspace and Variation and step to the previous or next one.
- See the active Setlist, Song and Song Part and move between Songs and Parts.
- Open the Setlist, Song, Rackspace and Variation lists and select an item with one tap.
- Search a Song by name with the on-screen keyboard.
- Start and stop playback.
- Adjust tempo (BPM, including TAP), global Transpose and Part snapshots.
- Configure network and OSC and update the firmware from your browser, without cables.

## What you need

- The Waveshare ESP32-S3-Touch-LCD-2.8C board ([official documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C)).
- A USB-C **data** cable (not charge-only), for the first installation only.
- For the first installation, a computer (Windows, macOS or Linux) with Google Chrome or Microsoft Edge.
- The computer running Gig Performer, with Wi-Fi.

## Release files

Download the files from the [latest release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).

| File | Purpose |
|---|---|
| `GP-TouchX-USB.bin` | **First installation** over USB. Contains the complete firmware. Also used for recovery. |
| `GP-TouchX-OTA.bin` | **Update** from the browser, without cables, when GP-TouchX is already installed. Keeps your settings. |
| `SHA256SUMS.txt` | Checksums to verify that the downloaded files are intact. |

There are two files because the two ways of loading the firmware are different. The USB file contains everything needed to start from a new board; the OTA file contains only the application and updates the device while keeping network, OSC and password.

## Getting started

1. [Installation](INSTALLATION.md): load the firmware onto the board.
2. [First setup](QUICK_START.md): connect GP-TouchX to your computer and to Gig Performer.
3. [User guide](USER_GUIDE.md): all screens and controls.

## Other documents

- [Firmware update](FIRMWARE_UPDATE.md)
- [Recovery](RECOVERY.md) (forgotten password or device not working)
- [What's new](CHANGELOG.md)
- [Third-party licenses](THIRD_PARTY_NOTICES.md)

## License

GP-TouchX is free to use. The firmware is distributed as binary files only; see [LICENSE](LICENSE).

GP-TouchX is an independent project and is not affiliated with or endorsed by the makers of Gig Performer, Waveshare or Espressif.

---

**Index** · [Installation →](INSTALLATION.md)

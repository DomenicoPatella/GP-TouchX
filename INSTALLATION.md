# Installation

🌐 English · [Italiano](it/INSTALLATION.md)

[Index](README.md) · **Installation** · [First setup](QUICK_START.md) · [User guide](USER_GUIDE.md) · [Update](FIRMWARE_UPDATE.md) · [Recovery](RECOVERY.md)

---

This procedure loads GP-TouchX onto a board over a USB cable. You need it the first time; for later versions use the [browser update](FIRMWARE_UPDATE.md).

Choose one of the three methods:

- [A. From the browser](#a-from-the-browser) — Windows, macOS and Linux, nothing to install. **Recommended.**
- [B. Flash Download Tool](#b-flash-download-tool) — Windows only.
- [C. esptool from the command line](#c-esptool-from-the-command-line) — for users familiar with the terminal.

## Before you start

- Download `GP-TouchX-USB.bin` from the [latest release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).
- Use a USB-C **data** cable: many USB-C cables are charge-only.
- The first installation resets any network and OSC settings already on the board.

## A. From the browser

You need **Google Chrome** or **Microsoft Edge** on a computer. Safari and Firefox are not supported.

1. Connect the board to the computer with the USB-C cable.
2. Open [espressif.github.io/esptool-js](https://espressif.github.io/esptool-js/).
3. In the **Program** section set **Baudrate** to `921600` and press **Connect**.
4. In the window that opens, select the board's port and confirm. The page shows the connected chip (ESP32-S3).
5. Leave **Flash Mode**, **Flash Frequency** and **Flash Size** on `keep` and leave **Erase all** unticked.
6. Set **Flash Address** to `0x0` and choose `GP-TouchX-USB.bin` as the file (press **Add File** if no file selector is shown). Keep only one file row.

   > **Important:** the page proposes `0x1000` by default. Change it to `0x0`: with `0x1000` the board does not start.
7. Press **Program** and wait until the console shows **Hash of data verified**. Writing takes about 20 seconds; with **Erase all** ticked, the erase before it can take a few minutes.
8. Press **Disconnect**, then press the board's **RESET** button or unplug and reconnect the cable.

   > While the page is still connected, **RESET** does not start the firmware and the display stays black. Always press **Disconnect** first.

## B. Flash Download Tool

1. Download the Espressif **Flash Download Tool** for Windows. You can find the link in the [Waveshare documentation for the ESP32-S3-Touch-LCD-2.8C board](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8C) or on the Espressif website.
2. Connect the board and start the tool. Choose:
   - **ChipType:** `ESP32-S3`
   - **WorkMode:** `Develop`
   - **LoadMode:** `USB`
3. In the first row choose `GP-TouchX-USB.bin`, tick the checkbox next to the file and enter the address `0x0`. Leave the other rows empty or unticked.
4. Set **SPI SPEED** `80MHz`, **SPI MODE** `DIO` and **FLASH SIZE** `128Mbit` (16 MB).
5. Choose the board's **COM** port and a **BAUD** rate of `921600`.
6. Press **START** and wait for **FINISH**.
7. Press the board's **RESET** button, or unplug and reconnect the cable.

## C. esptool from the command line

Requires Python 3.

1. Install esptool:
   ```
   pip install esptool
   ```
2. Find the board's port:
   - **macOS:** `ls /dev/cu.*` (the port is usually `/dev/cu.usbmodem…`)
   - **Linux:** `ls /dev/ttyACM*`
   - **Windows:** Device Manager → Ports (COM and LPT)
3. Write the firmware, replacing `PORT` with the port found:
   ```
   esptool --chip esp32s3 --port PORT --baud 921600 write-flash 0x0 GP-TouchX-USB.bin
   ```
   Older esptool versions use `esptool.py` and `write_flash`.
4. Press the board's **RESET** button.

## If the computer cannot connect to the board

Put the board into download mode, then retry:

1. Hold down the **BOOT** button.
2. Press and release **RESET**.
3. Release **BOOT**.

If no port appears, try another cable.

## Check

After the restart the **RACK** view appears. The version `v5.13` is shown under the Wi-Fi icon at the top.

You can now continue with the [first setup](QUICK_START.md).

---

[← Index](README.md) · [First setup →](QUICK_START.md)

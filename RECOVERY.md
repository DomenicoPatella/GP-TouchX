# Recovery

🌐 English · [Italiano](it/RECOVERY.md)

[Index](README.md) · [Installation](INSTALLATION.md) · [First setup](QUICK_START.md) · [User guide](USER_GUIDE.md) · [Update](FIRMWARE_UPDATE.md) · **Recovery**

---

## Forgotten web page password

To go back to the initial password you must completely erase the board memory and reinstall the firmware. All settings are lost: network, OSC and password.

Follow the [installation](INSTALLATION.md) with the method you prefer, adding a full erase:

- **A. From the browser:** tick **Erase all** before pressing **Program**.

  ![esptool-js with Erase all ticked](images/esptool-js-erase-all.png)

- **B. Flash Download Tool:** press **ERASE** and wait for **FINISH**, then press **START**.
- **C. esptool:** add `--erase-all` to the command, for example:
  ```
  esptool --chip esp32s3 --port PORT --baud 921600 write-flash --erase-all 0x0 GP-TouchX-USB.bin
  ```

Then repeat the [first setup](QUICK_START.md): the web page password is back to the initial one.

Reinstalling without a full erase resets network and OSC but keeps the password you had set.

## Device does not start

If the display stays black or the device keeps restarting, reinstall the firmware following [Installation](INSTALLATION.md). A full erase is not needed. After reinstalling, repeat the network and OSC setup from the [first setup](QUICK_START.md#3-open-the-configuration-page).

## The computer does not see the board

- Try another USB-C cable: it must be a data cable.
- Put the board into download mode: hold **BOOT**, press and release **RESET**, then release **BOOT**.

---

[← Update](FIRMWARE_UPDATE.md) · [Index](README.md)

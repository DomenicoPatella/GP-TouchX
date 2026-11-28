# Firmware update

🌐 English · [Italiano](it/FIRMWARE_UPDATE.md)

[Index](README.md) · [Installation](INSTALLATION.md) · [First setup](QUICK_START.md) · [User guide](USER_GUIDE.md) · **Update** · [Recovery](RECOVERY.md)

---

If GP-TouchX is already installed, you can update it from your browser without a cable. Network, OSC settings and password are kept.

## Procedure

1. Download `GP-TouchX-OTA.bin` from the [latest release](https://github.com/DomenicoPatella/GP-TouchX/releases/latest).
2. Connect the computer to the GP-TouchX Wi-Fi network.
3. Open `http://192.168.4.1/update`, or open `http://192.168.4.1` and choose **Firmware Update**.
4. Log in with user `ota` and your password.
5. Press **Choose File** (or **Browse**) and select `GP-TouchX-OTA.bin`.
6. Press **Upload firmware** and wait for the bar to complete and the confirmation to appear.
7. GP-TouchX restarts by itself. Check the new version on the display, under the Wi-Fi icon.

![Firmware Update page](images/web-update.png)

Do not power off GP-TouchX or close the page during the update.

## If something goes wrong

- **The upload stops or an error appears:** GP-TouchX keeps running the previous version. Repeat the procedure.
- **Which file to use:** for the browser update always use `GP-TouchX-OTA.bin`. The `GP-TouchX-USB.bin` file is only for installation over a cable.
- **The device no longer starts:** perform the [USB reinstallation](RECOVERY.md#device-does-not-start).

---

[← User guide](USER_GUIDE.md) · [Index](README.md) · [Recovery →](RECOVERY.md)

# First setup

🌐 English · [Italiano](it/QUICK_START.md)

[Index](README.md) · [Installation](INSTALLATION.md) · **First setup** · [User guide](USER_GUIDE.md) · [Update](FIRMWARE_UPDATE.md) · [Recovery](RECOVERY.md)

---

GP-TouchX creates its own Wi-Fi network. The computer running Gig Performer joins this network and the two exchange OSC messages.

## Default settings

| Item | Value |
|---|---|
| Wi-Fi network (SSID) | `ESP32_TOUCH_OSC` |
| Wi-Fi password | `12345678` |
| GP-TouchX address | `192.168.4.1` |
| Configuration page | `http://192.168.4.1` |
| Web page user | `ota` |
| Web page password (initial) | `gptouchuix-281270` |
| Gig Performer computer address | `192.168.4.2` |
| Port GP-TouchX sends to Gig Performer on | `11000` |
| Port GP-TouchX receives from Gig Performer on | `11001` |

The initial web page password is the same on every device. Change it at first login (step 5).

## 1. Connect the computer to GP-TouchX

Power on GP-TouchX. On the computer running Gig Performer, open the Wi-Fi networks and join `ESP32_TOUCH_OSC` with the password `12345678`.

While connected to GP-TouchX, the computer has no Internet access over Wi-Fi.

## 2. Check the computer's address

GP-TouchX sends its commands to `192.168.4.2`, the address normally given to the first computer that joins its network. Check the address of your computer:

- **Windows:** open Command Prompt, type `ipconfig` and read the **IPv4 Address** of the Wi-Fi adapter.
- **macOS:** System Settings → Wi-Fi → Details of the `ESP32_TOUCH_OSC` network → **IP address**.

If it is `192.168.4.2`, you can skip step 4. A different address is possible when other devices joined the network first.

## 3. Open the configuration page

In your browser open `http://192.168.4.1`. Enter user `ota` and the initial password shown above.

![Configuration page](images/web-config.png)

## 4. Set the Gig Performer address (only if different)

Only if your computer's address is not `192.168.4.2`. In the **OSC** section:

- **Gig Performer IP:** the computer address found in step 2.
- **Remote TX port:** `11000`
- **Local RX port:** `11001`

In the **Access Point** section leave **Address mode** on `DHCP/default`.

Press **Save and reboot**. GP-TouchX restarts: reconnect the computer to the `ESP32_TOUCH_OSC` network if needed.

## 5. Change the web page password

Open `http://192.168.4.1` again. In the **Change Web Password** section:

1. **Current password:** the initial password.
2. **New password** and **Confirm new password:** a new password of 12 to 64 characters.
3. Press **Change password**.

Your browser may ask you to log in again: use user `ota` and the new password. Keep it safe: if you forget it, you need to perform a [recovery](RECOVERY.md).

## 6. Configure Gig Performer

Open the OSC settings in Gig Performer and set:

| Gig Performer setting | Value |
|---|---|
| OSC | Enabled |
| Gig Performer listening port | `11000` |
| Remote client IP address | `192.168.4.1` |
| Remote client port | `11001` |

## 7. Check the connection

Look at the Wi-Fi icon at the top of the GP-TouchX display:

| Color | Meaning |
|---|---|
| Grey | No computer connected |
| Orange | Computer connected, no data from Gig Performer |
| Green | Connection with Gig Performer active |

When the icon is green, the display shows the names of the active Rackspace and Variation. Continue with the [user guide](USER_GUIDE.md).

## Troubleshooting

- **Grey icon:** the computer is not connected to the `ESP32_TOUCH_OSC` network.
- **Orange icon:** check that **Gig Performer IP** is the computer's current address and that the ports in Gig Performer match the table in step 6. If a firewall is active, allow Gig Performer to receive on port `11000`.
- **The web page does not open:** check that you are connected to `ESP32_TOUCH_OSC` and that you typed `http://`, not `https://`.

The configuration page does not use an encrypted connection: use it only on the GP-TouchX network.

---

[← Installation](INSTALLATION.md) · [Index](README.md) · [User guide →](USER_GUIDE.md)

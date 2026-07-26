## Requirements
* **Linux PC:** `python-evdev` installed.
* **Network:** Both devices must be on the same Wi-Fi network.

## Tested On

| PC | Phone |
| :--- | :--- |
| Arch Linux | Samsung Galaxy A50 (SM-A505FN) |
| Fedora 44 KDE | Samsung F15 5G |

## How to Run

1. **Install the Client:** Install the provided `.apk` on your Android phone.
2. **Setup the Server:** Download the Python receiver script to your Linux PC.
3. **Connect to Wi-Fi:** Connect both devices to the same network.
   > **Pro-Tip:** For maximum performance and lowest latency, connect your PC directly to your phone's mobile hotspot. Be sure to enable the **5GHz band** in your phone's hotspot settings!
4. **Launch:** Run the Python receiver on your PC with root privileges:
   `sudo python3 python-receiver/android_gamepad.py`
5. **Pair & Play:** Enter the PIN on your phone, and you are done! You can now use your phone as a gamepad.

---

## Attribution / starting base

The initial commit of this repository is the full source of
[AMN-D/ANDROID_TO_GAMEPAD](https://github.com/AMN-D/ANDROID_TO_GAMEPAD)
used as a starting base. Subsequent commits are my own changes and maintenance.

---

## Backstory
No money to buy a gamepad, soooo yeah let's just do something and this is it.

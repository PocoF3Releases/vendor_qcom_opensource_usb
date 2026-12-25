# Qualcomm USB

Qualcomm's USB services for Android, with fixes for the POCO F3 (alioth). They switch between charging, file transfer, tethering and debugging, and tell Android what is connected to the USB-C port.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates)

## What is different here

- **USB comes back after a reset.** Android can ask for a reset of the USB connection. The service used to disconnect the phone and leave it that way unless something else reconnected it. Now it waits briefly and connects again (`UsbGadget::reset`).
- **Android hears about a failed reset.** Errors are reported instead of leaving the request without an answer.
- **The port starts with a known state.** The service reports whether USB data is off or power is limited. These values were not set at startup, so a port could show restrictions that nobody chose.
- **Startup does not get in Android's way.** The USB settings folder is mounted by Android itself, so our script no longer mounts it again.
- **No unsupported network mode.** The hardware version of USB networking (NCM) is set up only on phones that select it. Older USB drivers do not have it.

## Use it

Evolution X already has a checkout at this path. Switch it to our branch after syncing:

```sh
cd vendor/qcom/opensource/usb
git fetch https://github.com/PocoF3Releases/vendor_qcom_opensource_usb aosp-17
git checkout FETCH_HEAD
```

Use it together with our [common device tree](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common), which tells the service the name of the USB controller. Full steps: [organization page](https://github.com/PocoF3Releases).

## Layout

| Path | What it holds |
| --- | --- |
| `hal/Usb.cpp` | The state of the port and of connected devices |
| `hal/UsbGadget.cpp` | The USB mode of the phone |
| `etc/` | Startup scripts that prepare the modes |

## Credits

Based on [LineageOS/android_vendor_qcom_opensource_usb](https://github.com/LineageOS/android_vendor_qcom_opensource_usb), which comes from Qualcomm and The Linux Foundation. Most files are under BSD 3-Clause Clear, some under other BSD-style licenses or the Apache License 2.0; see the header of each file.

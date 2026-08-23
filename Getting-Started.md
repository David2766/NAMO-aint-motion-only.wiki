# Getting Started

This guide installs a prebuilt NAMO firmware image, connects one device to Wi-Fi, and opens its local dashboard. It does not cover building the hardware, compiling firmware, floorplan setup, or multi-device pairing.

[한국어로 보기](Getting-Started-ko)

## Before You Begin

Prepare the following:

- A completed NAMO device using a Seeed Studio XIAO ESP32S3 with 8 MB Flash and 8 MB PSRAM
- An LD2450-series radar connected to the reference pins
- A data-capable USB cable
- Chrome or Edge on a computer that can use Web Serial
- A password-protected 2.4 GHz Wi-Fi network
- A phone or computer that can connect to the temporary NAMO setup network

The LD2410C, PIR, light, temperature, and humidity sensors are optional. NAMO can be set up without them, but the features provided by missing sensors will not be available.

| Seeed Studio XIAO ESP32S3 | Current dual-radar PCB |
| --- | --- |
| ![Seeed Studio XIAO ESP32S3](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/hardware/7.jpg) | ![NAMO dual-radar PCB](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/hardware/1-1.jpg) |
| Initial enclosure assembly before fitting the bottom | Completed dual-radar enclosure |
| ![NAMO dual-radar assembly before fitting the enclosure bottom](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/hardware/5-1.jpg) | ![Completed NAMO dual-radar enclosure](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/hardware/6-1.jpg) |

## 1. Download the Firmware

Open [NAMO Releases](https://github.com/David2766/NAMO-aint-motion-only/releases) and download:

```text
namo-v<version>-factory.bin
```

Use the `factory` image only for the first USB installation. The `ota` image is for updating a NAMO device that is already running.

When checksums are provided with the release, compare the downloaded file with `checksums.txt` before installing it.

## 2. Install over USB

1. Connect the XIAO ESP32S3 to the computer with a data-capable USB cable.
2. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge.
3. Select **Connect** and choose the XIAO serial port.
4. Select **Install**.
5. Choose the downloaded `namo-v<version>-factory.bin` file.
6. Wait until writing and verification finish.
7. Disconnect and reconnect USB power if the device does not restart automatically.

Do not unplug the device while the firmware is being written.

![Selecting a NAMO firmware image in ESPHome Web](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/08.esphome.png)

## 3. Join the Setup Network

After the first boot, NAMO starts a temporary setup Wi-Fi network. Its name begins with `presence-sensor` or is shown as a Presence Sensor setup network.

Connect your phone or computer to that network with this password:

```text
psensor7777
```

The setup network does not provide internet access. If the operating system suggests disconnecting or switching networks, choose to remain connected.

Open this address in a browser:

```text
http://192.168.4.1/setup
```

![NAMO initial Wi-Fi setup page](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/09.wifi_setup.png)

## 4. Connect NAMO to Your Wi-Fi

1. Wait for the nearby Wi-Fi list to appear.
2. Select your Wi-Fi network, or enter its name manually if it is not listed.
3. Enter the Wi-Fi password.
4. Select **Connect**.

Open Wi-Fi networks are not supported. The password must contain between 8 and 63 characters.

NAMO checks the connection before storing it. Keep the setup page open while this is in progress. A normal connection may take several seconds, and the setup network can briefly become unstable while NAMO scans or changes Wi-Fi state.

## 5. Save the ESPHome API Key

During initial setup, NAMO creates a device-specific ESPHome API security key. Copy it when the setup page displays it and store it in a secure place.

You will need this key when adding the device to Home Assistant. The key is not your Wi-Fi password and should not be posted in screenshots, issue reports, or public configuration files.

If the device already has an API key, the setup page keeps the existing key instead of replacing it.

![ESPHome API encryption key shown after Wi-Fi setup](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/10.API_Key.png)

## 6. Open the Dashboard

When Wi-Fi setup succeeds, the setup page displays the device IP address.

1. Reconnect your phone or computer to the same home Wi-Fi network used by NAMO.
2. Select **Open dashboard**, or enter the displayed address in a browser.

The dashboard address uses this form:

```text
http://<device-ip>/dashboard
```

The device also advertises an mDNS name similar to `presence-sensor-aabbcc.local`. `.local` addresses generally work most consistently on macOS and iOS, but may fail on Windows or some Android devices, browsers, and networks. This does not indicate a device fault; use the IP address shown by the setup page or router instead.

If the dashboard asks how the device will be integrated, choose the option that matches your installation and follow the on-screen handoff. Home Assistant users should keep the API key copied in the previous step.

![NAMO dashboard after initial setup](https://raw.githubusercontent.com/David2766/NAMO-aint-motion-only/main/docs/img/11.initial_dashboard.png)

## Setup Is Complete When

- The dashboard shows the device as connected.
- Firmware and dashboard versions are visible.
- Wi-Fi signal information appears under device status.
- The radar map responds when the LD2450 detects a target.

A floorplan is not required for standalone radar detection. You can create or upload one later to use rooms, shared coordinates, and multi-device fusion.

## If Setup Does Not Finish

### The setup page does not open

Confirm that the phone or computer is still connected to the NAMO setup network, then open `http://192.168.4.1/setup` again. Disable mobile-data auto-switching temporarily if the phone keeps leaving the network because it has no internet access.

### No Wi-Fi networks appear

Select **Refresh**. The setup connection may briefly drop during a new scan; reconnect to the NAMO setup network if prompted.

### Wi-Fi connection fails

Check the network name and password, then try again. NAMO supports password-protected 2.4 GHz Wi-Fi and rejects open networks.

### The device connected, but the dashboard does not open

Reconnect the phone or computer to the home Wi-Fi first. Use the IP address shown by the setup page, or find the `presence-sensor` device in the router's client list.

### The serial port is missing in ESPHome Web

Confirm that the USB cable supports data, try another USB port, and close programs that may already be using the serial port.

## Security Notes

> [!CAUTION]
> **Never expose a NAMO device directly to the public internet.** Do not publish the NAMO dashboard or API through router port forwarding, DMZ, a public IP address, a public reverse proxy, or an internet tunnel. Adding HTTPS does not make direct device exposure safe. For remote access, keep every NAMO address private and use a VPN that connects to the trusted local network.
> See [Network and security](Network-Security) for the complete configuration policy.

- Use a different ESPHome API key for every NAMO device.
- Keep NAMO on a trusted local network.
- Do not redistribute firmware built with personal Wi-Fi information or private signing keys.

## Next Steps

- [Check the hardware and wiring](Hardware-Wiring)
- [Learn the dashboard](Dashboard-Guide)
- [Connect Home Assistant](Home-Assistant)
- [Update, back up, or recover the device](Firmware-Backup-Recovery)
- [Troubleshoot a problem](Troubleshooting)
- [Network and security](Network-Security)

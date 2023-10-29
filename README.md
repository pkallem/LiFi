<p align="center">
  <img src="docs/media/banner.svg" alt="Li-Fi: sending text with light" width="100%">
</p>

<p align="center">
  <a href="https://hacknc-2023.devpost.com/"><img alt="HackNC 2023" src="https://img.shields.io/badge/HackNC_2023-4B9CD3?style=for-the-badge"></a>
  <img alt="Best Communications & Community Hack" src="https://img.shields.io/badge/Best_Communications_&_Community_Hack-d97706?style=for-the-badge">
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white">
  <img alt="Web Serial" src="https://img.shields.io/badge/Web_Serial-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white">
</p>

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="https://devpost.com/software/li-fi-lbrafw">Devpost</a>
</p>

Type a message in the browser and it crosses the gap as flashes of light. One Arduino blinks an LED,
a second one reads a small solar panel and turns the flashes back into text. No Wi-Fi or radio involved.

## Demo

<!-- VIDEO: replace the link and thumbnail below to change the demo -->
<p align="center">
  <a href="https://youtu.be/ap04gaHu0u4"><img src="docs/media/video.jpg" alt="Watch the demo on YouTube" width="720"></a>
  <br><sub><a href="https://youtu.be/ap04gaHu0u4">▶ Watch the demo on YouTube</a></sub>
</p>

## Awards

- **Bandwidth: Best Communications & Community Hack**, HackNC 2023

## The prototype

<img src="docs/media/rig.jpg" alt="LED and solar panel inside the enclosure" width="100%">



<table>
<tr>
<td width="25%" valign="top"><img src="docs/media/transmitter.jpg" alt="Transmitter" width="100%"><br><sub>Transmitter</sub></td>
<td width="25%" valign="top"><img src="docs/media/transmitter-schematic.jpg" alt="Transmitter circuit" width="100%"><br><sub>Transmitter circuit</sub></td>
<td width="25%" valign="top"><img src="docs/media/receiver.jpg" alt="Receiver" width="100%"><br><sub>Receiver</sub></td>
<td width="25%" valign="top"><img src="docs/media/receiver-schematic.jpg" alt="Receiver circuit" width="100%"><br><sub>Receiver circuit</sub></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    B[Browser textbox] -- Web Serial --> T[Transmitter Arduino]
    T -- LED on pin 13 --> S((Light))
    S -- solar panel on A0 --> R[Receiver Arduino]
    R --> M[Serial monitor]
```

Each character is sent as 8 bits, 25 ms per bit, followed by a 50 ms gap. ASCII needs only 7 bits,
so the first bit is forced on and tells the receiver that a character has started. Messages are limited to 20 characters.

## Project layout

| Path | What is in it |
|---|---|
| `arduino/transmit.ino` | Encodes text and drives the LED |
| `arduino/recieve.ino` | Samples the solar panel and decodes |
| `frontend/` | The page you type into |
| `backend/` | An alternative Node serial bridge, not used by the page |

## Run it

1. Upload `arduino/transmit.ino` and `arduino/recieve.ino` to two Arduino Unos.
2. Serve the page and open it in Chrome or Edge:

```bash
npx serve frontend
```

3. Open the receiver's serial monitor at 9600 baud, type a message, press **Send** and pick the transmitter's port.

## Known limitations

- The receiver samples every 29 ms while the transmitter sends every 25 ms. The values were tuned for this setup and light level (`MINIMUM_THRESHOLD`).
- `backend/server.js` ignores the request body and always sends `TESTING!`. Its serial port path is hard-coded.

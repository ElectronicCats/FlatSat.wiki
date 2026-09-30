# FlatSat

<p align=center>
 <img width=60% src="https://github.com/user-attachments/assets/c0883c17-046c-4819-b3c2-2ec70a0c5052" />
 <img width=60% src="https://github.com/user-attachments/assets/b0d02a22-de6a-4608-b9fd-89cbee803495" />
</p>
<p align=center>
<a href="https://electroniccats.com/store/flatsat1/">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/44976441/0c617467-052b-4ab1-a3b9-ba36e1f55a91" width="200" height="104" />
 </a>
</p>

## Features

FlatSat is an outstanding satellite hardware simulator designed for educational and security research. Additionally, FlatSat is engineered as the physical hardware companion to the **PwnSat course** framework, allowing you to bridge the gap between theoretical space-system concepts and hands-on hardware interaction.

Developed as a community-driven project for satellite cybersecurity training, firmware prototyping, and aerospace CTFs (Capture The Flag), FlatSat provides a hands-on, un-sanitized environment for discovering, exploiting, and mitigating vulnerabilities in space systems.

FlatSat features utilize the RP2040 and LoRa communication modules' capabilities for space-themed security testing to identify and address vulnerabilities, especially on spacecraft nodes and live orbital operation scenarios. Additionally, you can use its accessible hardware array, including I2C, UART, and digital pins, to write, deploy, and benchmark your own telemetry collection, flight logic, or external modules.

FlatSat has a preloaded vulnerable firmware that includes features that mimic real-world spacecraft systems, offering a secure playground to analyze binary exploitation and reverse engineering vectors. However, you can build your own custom firmware or payload injection routines directly on the board.

Compatible with **ISM band frequencies** (typically 433 MHz or 915 MHz, depending on your region), reading and fuzzing the RF signal data is safer than ever. FlatSat completely avoids restricted space communication bands like **X-band**, **Ka-band**, or **S-band**, ensuring you can practice protocol analysis without interfering with production space systems or critical ground infrastructure.

> [!WARNING]
> **RF Compliance & Safety Notice**
> FlatSat operates within standard license-free ISM bands (433 MHz / 915 MHz). Users must strictly adhere to local amateur radio and telecommunications regulations regarding transmission power, duty cycles, and frequency allocation.

## What can I do with my FlatSat?

- **Hands-on Learning:** Use Flatsat as the hardware companion to the PwnSat course, with structured lessons on binary exploitation, secure communication, reverse engineering, and space protocols.

- **Hack Real Vulnerabilities:** Explore and exploit firmware designed to simulate real-world satellite systems and vulnerabilities. It’s a safe playground for learning and discovery.

- **Join the Mission CTF:** Participate in space-themed capture-the-flag challenges that simulate real satellite operation scenarios.

- **Prototype Your Payloads:** Use the onboard components to develop and test your own payload logic, radio communication, or telemetry systems before launching bigger projects.

## Technical Specifications

>[!IMPORTANT]
> The microcontroller on this board runs at 3.3V. Ensure that you never apply more than 3.3V to its Digital and Analog pins to avoid permanent damage.

<table><thead>
  <tr>
    <th colspan="3">Board</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Name</td>
    <td colspan="2">FlatSat</td>
  </tr>
  <tr>
    <td colspan="3"><b>Microcontroller</b></td>
  </tr>
  <tr>
    <td colspan="3"><a href="https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-1-rp2040-datasheet.pdf?disposition=inline">RP2040 (Dual-core ARM Cortex M0+)</td>
  </tr>
  <tr>
    <td colspan="3"><b>RF Communication (C&DH)</b></td>
  </tr>
  <tr>
    <td colspan="1">2x <a href="https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/RQ000008nKCH/hp2iKwMDKWl34g1D3LBf_zC7TGBRIo2ff5LMnS8r19s">SX1262 LoRa Transceivers</td>
    <td colspan="2">SPI0, NSS pin 17 for Radio 0 (Uplink) & NSS pin 5  for Radio1 (Downlink)</td>
  </tr>
  <tr>
    <td colspan="3"><b>Sensors & Components</b></td>
  </tr>
  <tr>
    <td colspan="1">Environment</td>
    <td colspan="1"><a href="https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf">BME280 (Pressure, Humidity, Temp)</td>
    <td colspan="1">I2C (SDA 20, SCL 21)</td>
  </tr>
  <tr>
    <td colspan="1">IMU</td>
    <td colspan="1"><a href="https://www.st.com/en/mems-and-sensors/lis2dh12.html">LIS2DH12</td>
    <td colspan="1">I2C (SDA 20, SCL 21)</td>
  </tr>
   <tr>
    <td colspan="1">Status</td>
    <td colspan="1">WS2812B NeoPixel</td>
    <td colspan="1">GPIO 15</td>
  </tr>
  <tr>
    <td colspan="3"><b>Communication</b></td>
  </tr>
  <tr>
    <td colspan="1">UART</td>
    <td colspan="2">Yes (Exposed pins)</td>
  </tr>
  <tr>
    <td colspan="1">I2C</td>
    <td colspan="2">Yes (Exposed pins)</td>
  </tr>
  <tr>
    <td colspan="1">SWD</td>
    <td colspan="2">Yes (Exposed pins)</td>
  </tr>
  <tr>
    <td colspan="3"><b>Power & Logic</b></td>
  </tr>
  <tr>
    <td colspan="1">I/O Voltage</td>
    <td colspan="2">3.3V</td>
  </tr>
  <tr>
    <td colspan="3"><b>Dimensions</b></td>
  </tr>
  <tr>
    <td colspan="1">Width</td>
    <td colspan="2">41 mm</td>
  </tr>
  <tr>
    <td colspan="1">Length</td>
    <td colspan="2">78 mm</td>
  </tr>
</tbody></table>

## Downloadable resources

<table>
  <thead>
    <tr>
      <td style="padding-right: 20px;"><a href="https://github.com/ElectronicCats/FlatSat/tree/main/Hw/flat-sat"><b>CAD Files</b></a></td>
    </tr>
  </thead>
</table>


## Reference Links

* **Sibling Repository:** [Pwnsat/FlatSat](https://github.com/Pwnsat/FlatSat)
* **Firmware Core:** [ElectronicCats/FlatSat_Firmware](https://github.com/ElectronicCats/flatsat-ground-station)

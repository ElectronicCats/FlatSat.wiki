# FlatSat

<p align=center>
 <img width=70% src="https://github.com/user-attachments/assets/c0883c17-046c-4819-b3c2-2ec70a0c5052" />
 <img width=70% src="https://github.com/user-attachments/assets/b0d02a22-de6a-4608-b9fd-89cbee803495" />
</p>
<p align=center>
<a href="https://electroniccats.com/store/flatsat1/">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/44976441/0c617467-052b-4ab1-a3b9-ba36e1f55a91" width="200" height="104" />
 </a>
</p>

## Fatures

FlatSat is designed as a satellite hardware simulator for educational and security research purposes.

* **PwnSat Course Integration:** Engineered as the physical hardware companion to the PwnSat course framework, allowing users to bridge the gap between theoretical space-system concepts and hands-on hardware interaction.
* **Satellite Firmware Emulation:** Preloaded with vulnerable firmware environments that mimic real-world spacecraft systems, offering a secure playground to analyze binary exploitation and reverse engineering vectors.
* **Mission-Driven CTF Environment:** Acts as a deployable spacecraft node for space-themed Capture The Flag (CTF) challenges, letting you practice live orbital operation scenarios and payload injection.
* **Custom Payload Prototyping:** Features an accessible hardware array where developers can write, deploy, and benchmark their own telemetry collection, flight logic, and radio communication modules.

### Safe RF Exploration

FlatSat uses **ISM (Industrial, Scientific, and Medical)** band frequencies for all RF communication, typically **433 MHz** or **915 MHz**, depending on your region. 

>[!WARNING]
>FlatSat **does not** use sensitive or restricted space communication bands such as **X-band**, **Ka-band**, or **S-band**. This ensures it does not interfere with production space systems or critical ground infrastructure while you gain skills in RF signal analysis and protocol fuzzing.

## Technical Specifications

>[!IMPORTANT]
> The microcontroller on this board runs at 3.3V. Ensure that you never apply more than 3.3V to its Digital and Analog pins to avoid permanent damage.

<table><thead>
  <tr>
    <th colspan="4">Board</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Name</td>
    <td colspan="3">FlatSat</td>
  </tr>
  <tr>
    <td colspan="4"><b>Microcontroller</b></td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-1-rp2040-datasheet.pdf?disposition=inline">RP2040 (Dual-core ARM Cortex M0+)</td>
  </tr>
  <tr>
    <td colspan="4"><b>RF Communication (C&DH)</b></td>
  </tr>
  <tr>
    <td colspan="4">2x <a href="https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/RQ000008nKCH/hp2iKwMDKWl34g1D3LBf_zC7TGBRIo2ff5LMnS8r19s">SX1262 LoRa Transceivers</td>
  </tr>
  <tr>
    <td colspan="4"><b>Sensors (Telemetry & Position)</b></td>
  </tr>
  <tr>
    <td>Environment</td>
    <td colspan="3"><a href="https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf">BME280 (Pressure, Humidity, Temp)</td>
  </tr>
  <tr>
    <td>Accelerometer</td>
    <td colspan="3"><a href="https://www.st.com/en/mems-and-sensors/lis2dh12.html">LIS2DH12</td>
  </tr>
  <tr>
    <td colspan="4"><b>Communication</b></td>
  </tr>
  <tr>
    <td>UART</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td>I2C</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td>SWD</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td colspan="4"><b>Power & Logic</b></td>
  </tr>
  <tr>
    <td>I/O Voltage</td>
    <td colspan="3">3.3V</td>
  </tr>
  <tr>
    <td colspan="4"><b>Dimensions</b></td>
  </tr>
  <tr>
    <td>Width</td>
    <td colspan="3">41 mm</td>
  </tr>
  <tr>
    <td>Length</td>
    <td colspan="3">78 mm</td>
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

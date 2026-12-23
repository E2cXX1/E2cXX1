# Eduardo Carvalho

> *I must design.*

Mechatronics Engineering student at UTFPR (Federal University of Technology – Paraná). I design, build and document hardware end to end — CAD, PCB, manufacturing and firmware. These are the projects I've published so far.

## Projects

<table>
  <tr>
    <td width="42%" align="center">
      <a href="https://github.com/E2cXX1/3d-printer-cantilever-capi">
        <img src="assets/capi-printer.jpg" alt="Capi — cantilever 3D printer, built and printing" width="360" />
      </a>
    </td>
    <td width="58%">
      <h3>01 · Capi — Cantilever 3D Printer</h3>
      <p>A cantilever FDM printer I designed in SolidWorks, built and documented end to end, from the frame and linear rails to the firmware and calibration.</p>
      <ul>
        <li>180 × 180 × 180 mm build volume, 24 V heated bed</li>
        <li>3 × MGN9H linear rails (X/Y/Z), T8 lead screw on Z</li>
        <li>MKS SBase V1.3 running Smoothieware</li>
        <li>STLs, SolidWorks sources, BOM and step-by-step build guide</li>
      </ul>
      <p><code>SolidWorks</code> <code>3D Printing</code> <code>Smoothieware</code> <code>Electronics</code></p>
      <p><a href="https://github.com/E2cXX1/3d-printer-cantilever-capi"><b>View project →</b></a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="58%">
      <h3>02 · SmartMed — Automatic Medication Dispenser</h3>
      <p>A portable, battery-powered device that stores and releases medication doses on schedule, helping patients stick to their treatment. It has 16 internal compartments, a magnetic lid and a display, and it is configured and monitored remotely through Telegram.</p>
      <p>Team project for Integrator Project 1 (Mechatronics Engineering, UTFPR).</p>
      <p><b>My role:</b></p>
      <ul>
        <li>Project manager — planning and team coordination</li>
        <li>CAD design — enclosure and mechanism modelled in SolidWorks</li>
        <li>Fabrication — 3D printing and assembly of the prototype</li>
      </ul>
      <p><code>Project Management</code> <code>SolidWorks</code> <code>3D Printing</code> <code>Prototyping</code></p>
      <p>
        <a href="https://youtu.be/jA7E77p_Ico">
          <img src="assets/smartmed-video.jpg" alt="Watch the SmartMed demo video on YouTube" width="320" />
        </a>
        <br />
        <a href="https://youtu.be/jA7E77p_Ico"><b>▶ Watch the demo video</b></a>
      </p>
      <p><a href="https://github.com/E2cXX1/smartmed-medication-dispenser"><b>View project →</b></a></p>
    </td>
    <td width="42%" align="center">
      <a href="https://github.com/E2cXX1/smartmed-medication-dispenser">
        <img src="assets/smartmed.jpg" alt="SmartMed — final prototype" width="300" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="45%" align="center">
      <a href="https://github.com/E2cXX1/dc-dc-boost-converter">
        <img src="assets/boost-v2-pcb.png" alt="Boost converter — version 2 PCB layout in KiCad" width="400" />
      </a>
      <br /><sub>Version 2 PCB layout (KiCad)</sub>
    </td>
    <td width="55%">
      <h3>03 · DC-DC Boost Converter with Closed-Loop Control</h3>
      <p>A 5 V → 12 V boost converter I sized, designed and built, with closed-loop voltage control from an ESP32, used to drive a 12 V fan from a 5 V USB-C input.</p>
      <ul>
        <li>312.5 kHz switching, 47 µH inductor, SS35 Schottky, 33 µF output (~5.7 mV calculated ripple)</li>
        <li>TC4420 gate driver; AON6426 MOSFET on v1, D4184 on v2</li>
        <li>Digital PI loop at 1 kHz with 8-bit PWM and a 5 s soft-start ramp</li>
        <li>SMD board; v2 redesigned to fix the v1 issues (floating gate, MOSFET failure on load disconnect)</li>
        <li>Validated: holds the fan at its target voltage, silent, below 40 °C</li>
      </ul>
      <p><code>Power Electronics</code> <code>KiCad</code> <code>ESP32</code> <code>Control</code> <code>SMD Soldering</code></p>
      <p><a href="https://github.com/E2cXX1/dc-dc-boost-converter"><b>View project →</b></a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>04 · OpenCore EFI — i5-12500H + RX 6600M</h3>
      <p>Working OpenCore EFI for an Erying B660M board with an Alder Lake i5-12500H and a Radeon RX 6600M, running macOS Sonoma.</p>
      <ul>
        <li>Metal 3 acceleration on the RX 6600M</li>
        <li>Native Wi-Fi/Bluetooth (BCM94360), AirDrop and Handoff</li>
        <li>P-core + E-core power management</li>
      </ul>
      <p><code>OpenCore</code> <code>macOS</code> <code>ACPI</code></p>
      <p><a href="https://github.com/E2cXX1/EFI-i7-12500H-RX-6600m-Erying"><b>View project →</b></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>05 · OpenCore EFI — i7-12700H + RX 580</h3>
      <p>Working OpenCore EFI for an Erying B660M board with an Alder Lake i7-12700H and a Radeon RX 580, running macOS Sonoma.</p>
      <ul>
        <li>Native RX 580 acceleration (Metal 3 / DRM)</li>
        <li>Native Wi-Fi/Bluetooth (BCM94360), AirDrop and Handoff</li>
        <li>Sleep/wake and native NVRAM</li>
      </ul>
      <p><code>OpenCore</code> <code>macOS</code> <code>ACPI</code></p>
      <p><a href="https://github.com/E2cXX1/EFI-i7-12700H-RX-580-Erying"><b>View project →</b></a></p>
    </td>
  </tr>
</table>

## Toolbox

`SolidWorks` · `Fusion 360` · `KiCad` · `Python` · `C/C++` · `ESP32` · `Arduino` · `Ladder` · `ST` · `MATLAB` · `LabVIEW` · `CNC` · `SMD/THT Soldering` · `3D Printing` · `OpenCore` · `Linux`

## Contact

[educarvalllho@gmail.com](mailto:educarvalllho@gmail.com)

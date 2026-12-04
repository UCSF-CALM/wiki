---
layout: default
title: CSU-W1 Spinning Disk/High Speed Widefield
author: Delaine Larsen
---

# CSU-W1 Spinning Disk/High Speed Widefield

**Contents**

- [FPbase](#fpbase)
- [Objectives](#objectives)
- [Filter Turret (top)](#filter-turret-top)
- [Filter Turret (bottom)](#filter-turret-bottom)
- [Emission Wheel (for Widefield)](#emission-wheel-for-widefield)
- [Emission Wheel (for W1)](#emission-wheel-for-w1)
- [Dichroics in the W1](#dichroics-in-the-w1)
- [Lasers](#lasers)
- [Hardware](#hardware)
- [Hardware Documentation](#hardware-documentation)
- [Firmware / Software](#firmware--software)
- [PC](#pc)
- [Photobleaching](#photobleaching)
- [Quickstart Guide](#quickstart-guide)
- [Power Measurements](#power-measurements)

## FPbase

Use the interactive viewer below to check fluorophore compatibility with this microscope's laser lines and filter sets.

<iframe
  src="https://www.fpbase.org/embedscope/rEXNDBCjfs9NtpVz8Z9dfj/"
  style="width: 100%; height: 1200px; border: none;"
  title="CSU-W1 Spinning Disk/High Speed Widefield Fluorescence Spectra Viewer (FPbase)"
  loading="lazy">
</iframe>


## Objectives

| Objective | Zyla nm/pixel | EMCCD HighRes nm/pixel | EMCCD LOV nm/pixel |
|---|---|---|---|
| 1. Plan Apo λ 10x / 0.45 | 649.3 | 667.1 | 1029 |
| 2. Plan Apo λ 20x / 0.75 | 325.1 | 334.1 | 649.2 |
| 3. Apo LWD 40x / 1.15 WI | 163.9 | 169.1 | 328.6 |
| 4. Plan Flour 60x / 1.3 Oil | 108.3 | 111.9 | 328.6 |
| 5. Plan Apo VC 60x / 1.4 Oil | 108.3 | 111.9 | 217.5 |
| 6. Apo TIRF 100x / 1.49 Oil | 64.6 | 66.8 | 130.0 |


(only 10x and 20x are installed on Microscope; others are in cabinet)

Note: EMCCD "High Res" has a 2X magnifier to make it a simular pixel size as the Zyla

## Filter Turret (top)

5. Photobleaching / photactivation cube (has an OD2 excitation filter
and a TB 355-405-473 dichroic mirror)

## Filter Turret (bottom)

1. Sedat Quad ([Semrock](http://www.semrock.com/SetDetails.aspx?id=2929))
2. CFP/YFP([Semrock](http://www.semrock.com/SetDetails.aspx?id=2926))
3. Empty
4. Empty
5. Empty
6. Analyzer

## Emission Wheel (for Widefield)

1. Open
2. 440/521/607/700 Multipass
3. 440/40
4. 525/30
5. 607/36
6. 684/34
7. 472/30
8. 542/27
9. 464/547 Multipass

## Emission Wheel (for W1)

1. 447/60
2. 525/50
3. 607/36
4. 685/40
5. 5FF01-835/70-25
6. empty
7. empty
8. empty
9. empty
10. empty


## Dichroics in the W1

1. CSU-W1 Quad Dichroic 405/445/514/785
2. CSU-W1 Penta Dichroic 405/488/561/640/755

## Lasers

- 405 nm 100mW
- 488 nm 150 mW
- 561 100 mW
- 639 160mW
- 785 150mW


## Hardware

- Andor Zyla 5.2 (Right Camera Port)
- Andor Zyla 4.2 (USB3, CSU-W1 left port)
- Andor iXon Ultra DU888 1k x 1k EMCCD (CSU-W1 back port)
- Nikon Ti with PFS3, Stage up with two turrets
- ASI XYZ stage (150 um travel piezo Z; COM8 Baud 115200)
- Lumencor Spectra-X (COM4, Baud 9600) with ESIO AOTF controller (COM5, Baud 57600)
- Sutter Emission Wheel and Lambda 10-B controller (COM9, Baud 128000)
- Sutter TLED, White
- Rapp Optoelectronic UGA-40 photobleaching system (COM6)
- Vortran 405 and 473 nm lasers for photoactivation and photobleaching
- Arduino (BF shutter/Zoom encoder; COM3)
- W1 Spinning Disk with Borealis upgrade (Left Camera Port; COM7, Baud 115200)
- Vortran VersaLase (8) - 5 line laser launch (405-100, 488-150,
 561-100, 639-160 and 785-150 installed, MM 50μm core with 2m fiber and
 FC/PC output)
- TriggerScope (COM10)

## Hardware Documentation

<details>
<summary><strong>📄 Triggering a Device from Multiple Cameras (Arduino Setup)</strong></summary>
<div class="embed-container">
<iframe src="{{ '/assets/pdf/microscope/W1/W1 set up-arduino.pdf' | relative_url }}" width="100%" height="600px" style="border: none;" loading="lazy"></iframe>
</div>
<p style="margin-top: 0.5em;">
  <a href="{{ '/assets/pdf/microscope/W1/W1 set up-arduino.pdf' | relative_url }}" target="_blank"><strong>↗ Open PDF in new tab</strong></a>
  &nbsp;|&nbsp; <a href="{{ '/assets/pdf/microscope/W1/W1 set up-arduino.pdf' | relative_url }}" download><strong>⬇ Download PDF</strong></a>
</p>
</details>

<details>
<summary><strong>📄 Interlocking Multiple Devices on a Microscope</strong></summary>
<div class="embed-container">
<iframe src="{{ '/assets/pdf/microscope/W1/W1-interlocking-multiple devices.pdf' | relative_url }}" width="100%" height="600px" style="border: none;" loading="lazy"></iframe>
</div>
<p style="margin-top: 0.5em;">
  <a href="{{ '/assets/pdf/microscope/W1/W1-interlocking-multiple devices.pdf' | relative_url }}" target="_blank"><strong>↗ Open PDF in new tab</strong></a>
  &nbsp;|&nbsp; <a href="{{ '/assets/pdf/microscope/W1/W1-interlocking-multiple devices.pdf' | relative_url }}" download><strong>⬇ Download PDF</strong></a>
</p>
</details>

<details>
<summary><strong>📄 BNC Breakout Board Images</strong></summary>
<div class="embed-container">
<iframe src="{{ '/assets/pdf/microscope/W1/w1-board-wiringpicitre.pdf' | relative_url }}" width="100%" height="600px" style="border: none;" loading="lazy"></iframe>
</div>
<p style="margin-top: 0.5em;">
  <a href="{{ '/assets/pdf/microscope/W1/w1-board-wiringpicitre.pdf' | relative_url }}" target="_blank"><strong>↗ Open PDF in new tab</strong></a>
  &nbsp;|&nbsp; <a href="{{ '/assets/pdf/microscope/W1/w1-board-wiringpicitre.pdf' | relative_url }}" download><strong>⬇ Download PDF</strong></a>
</p>
</details>

<details>
<summary><strong>📄 BNC Breakout Board Wiring Diagram</strong></summary>
<div class="embed-container">
<iframe src="{{ '/assets/pdf/microscope/W1/W1 board wiring copy.pdf' | relative_url }}" width="100%" height="600px" style="border: none;" loading="lazy"></iframe>
</div>
<p style="margin-top: 0.5em;">
  <a href="{{ '/assets/pdf/microscope/W1/W1 board wiring copy.pdf' | relative_url }}" target="_blank"><strong>↗ Open PDF in new tab</strong></a>
  &nbsp;|&nbsp; <a href="{{ '/assets/pdf/microscope/W1/W1 board wiring copy.pdf' | relative_url }}" download><strong>⬇ Download PDF</strong></a>
</p>
</details>

## Firmware / Software

- Ti firmware v5.0 (Combination N)
- Ti Driver v2.0.5.1
- TiControl v4.4.1
- Micro Manager 2.0 (how to cite Micro
 Manager: https://micro-manager.org/Citing_Micro-Manager)
 - Current build Nightly build: 2025-06-10

## PC

- Asus Prime X299-A
- Windows 10 64-bit
- Core i9 3.3GHz
- 64 GB RAM
- NVidia GeForce RTX2080
- Samsung 970 EVO Plus 2000Gb M.2 NVMe x 4 22x80 SSD (Fast Data)
- HGST 0F27452 DC HC510 ISE 10,000gb 7200rpm 256mb Cache SATA 6.0Gb/s
 (Data)

- Micron 5300 PRO 960gb SSD


## Photobleaching

Open the Projector plugin in Micro-mananger to control the
photobleaching system. Instructions on using the Projector plugin [are
here](https://www.micro-manager.org/wiki/Projector "https://www.micro-manager.org/wiki/Projector"). To control the laser powers, open the Vortran control
panel. To calibrate either laser, you can use an 0.01 mg/ml fluorescein
solution, imaged in the FITC channel. A bottle of this solution is in
the cabinet. Right now there is no way to save the calibration, so if
you switch lasers you\'ll need to recalibrate.

For photoconverting mEos2, using the correct laser power is critical. If
the laser power is too high, the protein will bleach instead of
photoconverting. With the current OD2 filter, a 405 nm power of 50 mW
works well (once we switch to an OD1 filter, use 5 mW). The Rapp unit
ignores the spot dwell time parameter; to control how long the area is
converted, adjust the loop parameter. For the laser power above, 10
loops gives good photoconversion and is still relatively rapid (\~1s for
areas of a few μm^2^ at 100x). For bleaching GFP you\'ll need to use
higher power.

Laser powers measured out of 10x objective, each laser at 50 mW power
(no ND filter in)



## Quickstart Guide

<details>
<summary><strong>📄 FRAP Guide</strong></summary>
<div class="embed-container">
<iframe src="{{ '/assets/pdf/microscope/W1/FRAP Set up W1-v2.pdf' | relative_url }}" width="100%" height="600px" style="border: none;" loading="lazy"></iframe>
</div>
<p style="margin-top: 0.5em;">
  <a href="{{ '/assets/pdf/microscope/W1/FRAP Set up W1-v2.pdf' | relative_url }}" target="_blank"><strong>↗ Open PDF in new tab</strong></a>
  &nbsp;|&nbsp; <a href="{{ '/assets/pdf/microscope/W1/FRAP Set up W1-v2.pdf' | relative_url }}" download><strong>⬇ Download PDF</strong></a>
</p>
</details>


<!-- POWER:START (generated by microscope_power importer — do not edit) -->
## Power Measurements

Most recent measurement: **2026-12-01 12:20**

<img id="combined-plot" src="{{ '/assets/power/CSU-W1/261201_1220/powerMeasurement_CSUW1_261201_1220_combined.png' | relative_url }}" alt="Combined power plot — 2026-12-01 12:20" style="max-width:100%;height:auto;" />

<p><a id="csv-link" href="{{ '/assets/power/CSU-W1/261201_1220/powerMeasurement_CSUW1_261201_1220.csv' | relative_url }}" download>Download CSV data</a></p>

**Browse measurements:**

<select class="measurement-picker" data-img-target="combined-plot" data-csv-target="csv-link">
  <option data-img="{{ '/assets/power/CSU-W1/261201_1220/powerMeasurement_CSUW1_261201_1220_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/261201_1220/powerMeasurement_CSUW1_261201_1220.csv' | relative_url }}">2026-12-01 12:20</option>
  <option data-img="{{ '/assets/power/CSU-W1/261118_0929/powerMeasurement_CSUW1_261118_0929_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/261118_0929/powerMeasurement_CSUW1_261118_0929.csv' | relative_url }}">2026-11-18 09:29</option>
  <option data-img="{{ '/assets/power/CSU-W1/261020_1255/powerMeasurement_CSUW1_261020_1255_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/261020_1255/powerMeasurement_CSUW1_261020_1255.csv' | relative_url }}">2026-10-20 12:55</option>
  <option data-img="{{ '/assets/power/CSU-W1/261007_1030/powerMeasurement_CSUW1_261007_1030_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/261007_1030/powerMeasurement_CSUW1_261007_1030.csv' | relative_url }}">2026-10-07 10:30</option>
  <option data-img="{{ '/assets/power/CSU-W1/260806_1505/powerMeasurement_CSUW1_260806_1505_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/260806_1505/powerMeasurement_CSUW1_260806_1505.csv' | relative_url }}">2026-08-06 15:05</option>
  <option data-img="{{ '/assets/power/CSU-W1/260805_1451/powerMeasurement_CSUW1_260805_1451_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/260805_1451/powerMeasurement_CSUW1_260805_1451.csv' | relative_url }}">2026-08-05 14:51</option>
  <option data-img="{{ '/assets/power/CSU-W1/260225_1212/powerMeasurement_CSUW1_260225_1212_combined.png' | relative_url }}" data-csv="{{ '/assets/power/CSU-W1/260225_1212/powerMeasurement_CSUW1_260225_1212.csv' | relative_url }}">2026-02-25 12:12</option>
</select>

### Maximum power over time

Power at the highest voltage of each sweep, per channel. Hover over (or tap) a point for its values.

<object type="image/svg+xml" data="{{ '/assets/power/CSU-W1/power_history.svg' | relative_url }}" aria-label="Historical maximum power per channel — CSU-W1" style="display:block;width:100%;max-width:820px;aspect-ratio:820/486;">
<img src="{{ '/assets/power/CSU-W1/power_history.svg' | relative_url }}" alt="Historical maximum power per channel — CSU-W1" style="max-width:100%;height:auto;" />
</object>

<p><a href="{{ '/assets/power/CSU-W1/power_history.csv' | relative_url }}" download>Download historical data (CSV)</a></p>

<script src="{{ '/assets/js/measurement-switch.js' | relative_url }}"></script>
<!-- POWER:END -->

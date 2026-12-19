# A Comparative Study of Shannon and Nyquist Channel Capacity Models

A course project for the **Networks and Data Communications** module at Griffith College Dublin.
**Programme:** BSc Computing Science  
**Stage:** 3  
**Module:** Networks and Data Communications  
**Institution:** Griffith College Dublin  
**Assignment Grade:** 82/100

## Overview

This project explores the theoretical transmission limits of communication channels by comparing the Nyquist and Shannon models.

It examines how bandwidth, signal levels, and signal-to-noise ratio (SNR) affect the maximum data rate and channel capacity through mathematical calculations and graphical analysis.

## Objectives

- Study the Nyquist maximum data rate model.
- Analyse Shannon channel capacity under different SNR conditions.
- Investigate the effects of bandwidth and signal levels on transmission rates.
- Visualize theoretical results using two-dimensional line charts.
- Compare the assumptions and characteristics of both models.

## Methodology

**Nyquist Model**
- Bandwidth: 1,000–10,000 Hz
- Signal levels: 2, 4, 8, 16, and 32

**Shannon Model**
- Bandwidth: 1,000–10,000 Hz
- SNR: 0–40 dB

Numerical calculations were performed using the mathematical formulas. The results were organized in Microsoft Excel and visualized using OriginPro 2024b.

## Results

- Nyquist data rate increases linearly with bandwidth.
- Increasing the number of signal levels increases the theoretical data rate logarithmically.
- Shannon channel capacity increases linearly with bandwidth at a fixed SNR.
- Shannon channel capacity increases logarithmically with the linear SNR ratio.

The results illustrate the different theoretical assumptions and transmission limits of the two models.

## Visualizations

### Nyquist Model

**3D Visualization**

![Nyquist 3D Graph](graphs/Nyquist_3D_Graph.png)

**2D Line Chart**

![Nyquist 2D Line Chart](graphs/figure1_Nyquist_2D_Line_Chart.png)

### Shannon Model

**3D Visualization**

![Shannon 3D Graph](graphs/Shannon_3D_Graph.png)

**2D Line Chart**

![Shannon 2D Line Chart](graphs/figure2_Shannon_2D_Line_Chart.png)

## Repository Structure

```text
School-Course-Project/
├── Data/
├── Technical Report/
├── graphs/
│   ├── Nyquist_3D_Graph.png
│   ├── Shannon_3D_Graph.png
│   ├── Nyquist_2D_Line_Chart.png
│   └── Shannon_2D_Line_Chart.png
├── OriginPro_2024b/
└── README.md

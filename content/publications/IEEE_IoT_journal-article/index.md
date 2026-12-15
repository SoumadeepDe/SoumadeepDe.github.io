---
title: "Interleaved Reception in LoRa Using IFT: A Hardware-Efficient Architecture for Fast and Low-Power Image Transmission"
authors:
  - me
  - Obeng Lydia Dede
  - Santhosh Adhinarayanan
  - Harikrishnan Muraleedharan Jalajamony
  - Adem Ibrahim
  - Isaac Osunmakinde
  - Renny Edwin Fernandez
date: '2025-07-14'
publication_types:
  - article-journal
publication:
  name: "IEEE Internet of Things Journal"
  short_name: "IEEE IoT-J"
  volume: 12
  issue: 19
  pages: "39777-39787"
  publisher: "IEEE"
peer_reviewed: true
open_access: false
funding:
  - funder: National Science Foundation
    grant: '2318546'
  - funder: Division of Research, Innovation, Synergies, and Education (RISE)
    grant: '2209139'
abstract: >-
  Long-range (LoRa) communication has emerged as a preferred low-power protocol
  for Internet of Things (IoT) applications in remote or infrastructure-limited
  environments. However, its constrained data rate poses significant challenges
  for transmitting high-volume data, such as images. This article presents a
  novel interleaved frequency transmission (IFT) framework that employs a
  dual-receiver architecture to significantly reduce transmission time and energy
  consumption for LoRa-based image communication. By alternating packet
  transmissions between two frequencies (915 and 914.5 MHz), the system
  effectively bypasses receiver-side processing delays and enables pseudo-parallel
  data reception. Experimental results demonstrate that IFT achieves up to 50%
  reduction in image transmission time and up to 59% energy savings on the
  transmitter side compared to traditional single frequency transmission (SFT),
  without requiring changes to the physical layer. Field tests across diverse
  environments on a Norfolk State University campus further validate the
  robustness of IFT, showing consistent improvements in packet reception rate,
  signal-to-noise ratio, and received signal strength indicator, especially in
  semi-obstructed areas. The proposed IFT architecture is implemented using
  Raspberry Pi Zero W and SX1276 LoRa modules and is evaluated under real-world
  deployment conditions. The findings suggest that IFT is an energy-efficient
  solution for visual IoT applications in agriculture, environmental monitoring,
  and remote sensing. Future work will explore ultralow-power microcontroller
  integration to further enhance system viability for long-term deployments.
summary: >-
  Interleaved frequency transmission (IFT) uses a dual-receiver LoRa architecture
  to reduce image transmission time by up to 50% and transmitter energy consumption
  by up to 59%.
tags:
  - LoRa
  - interleaved frequency transmission
  - dual-receiver architecture
  - image transmission
  - energy efficiency
  - Internet of Things
featured: true
hugoblox:
  ids:
    doi: 10.1109/JIOT.2025.3588064
links:
  - type: pdf
    url: https://doi.org/10.1109/JIOT.2025.3588064
  - type: code
    url: https://github.com/SoumadeepDe/LoRa-Peer-To-Peer-Communication---Image-transmission
image:
  caption: 'IEEE Internet of Things Journal (2025).'
  focal_point: Top
  preview_only: false
projects: []
slides: ''
---

Published online on July 14, 2025, in *IEEE Internet of Things Journal*, volume 12,
issue 19 (October 1, 2025), pages 39777–39787.

This study introduces a dual-receiver architecture using interleaved frequency
transmission (IFT) to overcome receiver-side processing delays in LoRa image
communication. Implemented using Raspberry Pi Zero W and SX1276 modules, the
system achieves up to 50% reduction in transmission time and up to 59% savings
in transmitter energy consumption. Outdoor field tests at Norfolk State
University evaluate link performance across varying environmental conditions.

Supplementary material is available with the
[published article](https://doi.org/10.1109/JIOT.2025.3588064).

---
title: "Scalable Parallel Transmission in LoRa Networks: A Regulatory-Aware Analysis"
authors:
  - me
  - Santosh Joshi
  - Himanshu Upadhyay
  - Renny Fernandez
date: '2026-03-30'
publication_types:
  - article-journal
publication:
  name: "IEEE Open Journal of the Communications Society"
  short_name: "IEEE OJCOMS"
  volume: 7
  pages: "3155-3167"
  publisher: "IEEE"
peer_reviewed: true
open_access: true
license: CC-BY-4.0
funding:
  - funder: National Science Foundation
    grant: '2318546'
  - funder: Division of Research, Innovation, Synergies, and Education (RISE)
    grant: '2209139'
  - funder: Battelle Savannah River Alliance (BSRA)
    grant: '800002031'
abstract: >-
  Low-Power Wide-Area Network technologies such as LoRa offer long-range
  connectivity at extremely low data rates, making the transmission of large
  payloads, such as images, prohibitively slow when using a single transceiver.
  Beyond compression and protocol-level optimizations, a natural approach to
  increasing throughput is to partition the payload and transmit it concurrently
  over multiple LoRa radios operating on distinct frequencies. This paper
  investigates the scalability of such hardware-level parallelism under FCC
  dwell-time regulations in the US902–928 MHz ISM band. We develop a
  regulatory-aware analytical model that captures the interaction between packet
  time-on-air, frequency hopping, and the FCC 20 s channel-occupancy constraint,
  and use it to characterize how transmission latency scale with the number of
  parallel radios. To validate the model, we implement a multi-radio LoRa system
  using synchronized transceivers. The experimental results closely match the
  analytical predictions, with less than 2% deviation, and further reveal how
  energy consumption scales with the degree of parallelism. These findings
  highlight how FCC dwell-time limits fundamentally shape the scalability of
  parallel LoRa transmission and provide practical design guidance for
  regulation-compliant, high-throughput LoRa systems.
summary: >-
  A regulatory-aware analysis of parallel LoRa transmission in the US902–928 MHz
  band, showing how FCC dwell-time constraints limit scalability and validating
  the analytical model with less than 2% experimental deviation.
tags:
  - LoRa
  - parallel transmission
  - scalability limits
  - FCC dwell-time regulation
  - frequency hopping
  - low-power wide-area networks
featured: true
hugoblox:
  ids:
    doi: 10.1109/OJCOMS.2026.3679178
links:
  - type: pdf
    url: paper.pdf
  - type: code
    url: https://github.com/SoumadeepDe/SX1276_LoRa
image:
  caption: 'Published article, IEEE Open Journal of the Communications Society (2026). CC BY 4.0.'
  focal_point: Top
  preview_only: false
projects: []
slides: ''
---

Published in *IEEE Open Journal of the Communications Society*, volume 7,
pages 3155–3167, on March 30, 2026.

This study combines a regulatory-aware analytical model with a synchronized
multi-radio LoRa implementation to examine transmission latency, energy
consumption, and the practical limits of hardware parallelism under FCC
channel-occupancy constraints.

The [source code, firmware, and experimental scripts](https://github.com/SoumadeepDe/SX1276_LoRa)
are publicly available. Supplementary material is available with the
[published article](https://doi.org/10.1109/OJCOMS.2026.3679178/mm1).

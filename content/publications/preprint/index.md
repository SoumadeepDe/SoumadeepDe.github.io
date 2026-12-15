---
title: "Scalable Parallel Transmission in LoRa Networks: A Regulatory-Aware Analysis"
authors:
  - me
  - Santosh Joshi
  - Himanshu Upadhyay
  - Renny Fernandez
date: 2026-03-30
publishDate: 2017-01-01T00:00:00Z
publication_types:
  - article
peer_reviewed: true
open_access: true
license: CC-BY-4.0
funding:
  - funder: National Science Foundation (NSF)
    grant: 2318546, 2209139
  - funder: Battelle Savannah River Alliance (BSRA) 
    grant: 800002031
abstract: Low-Power Wide-Area Network technologies such as LoRa offer long-range connectivity at extremely low data rates, making the transmission of large payloads, such as images, prohibitively slow when using a single transceiver. Beyond compression and protocol-level optimizations, a natural approach to increasing throughput is to partition the payload and transmit it concurrently over multiple LoRa radios operating on distinct frequencies. This paper investigates the scalability of such hardware-level parallelism under FCC dwell-time regulations in the US902–928 MHz ISM band. We develop a regulatory-aware analytical model that captures the interaction between packet time-on-air, frequency hopping, and the FCC 20 s channel-occupancy constraint, and use it to characterize how transmission latency scale with the number of parallel radios. To validate the model, we implement a multi-radio LoRa system using synchronized transceivers. The experimental results closely match the analytical predictions, with less than 2% deviation, and further reveal how energy consumption scales with the degree of parallelism. These findings highlight how FCC dwell-time limits fundamentally shape the scalability of parallel LoRa transmission and provide practical design guidance for regulation-compliant, high-throughput LoRa systems.
summary: This study investigates the scalability, latency, and energy
  consumption of parallel LoRa transmissions under FCC dwell-time constraints,
  validating an analytical model with less than 2% deviation.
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
    arxiv: 1512.04133v1
links:
  - type: preprint
    provider: arxiv
    id: 1512.04133v1
  - type: code
    url: https://github.com/HugoBlox/kit
  - type: slides
    url: https://www.slideshare.net/
  - type: dataset
    url: "#"
  - type: poster
    url: "#"
  - type: source
    url: "#"
  - type: video
    url: https://youtube.com
  - type: custom
    label: Custom Link
    url: http://example.org
image:
  caption: "Image credit: [**Unsplash**](https://unsplash.com/photos/s9CC2SKySJM)"
  focal_point: ""
  preview_only: false
projects:
  - internal-project
slides: ""

---

This work is driven by the results in my [previous paper](/publications/conference-paper/) on LLMs.

> [!NOTE]
> Create your slides in Markdown - click the *Slides* button to check out the example.

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/).

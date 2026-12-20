---
title: Sending images over low-power LoRa networks
weight: 2
summary: Two receivers take turns processing image packets. A second study asks how much faster a system can get by adding more radios.
show_date: false
---
A sensor reading can fit in a short radio message. A photograph takes many packets, and the time a receiver spends processing each one adds up.

## Alternating between receivers

We alternated packets between 915 and 914.5 MHz so that one receiver could accept a packet while the other processed the previous one. We built the system with SX1276 radios and a Raspberry Pi Zero W and tested it around the Norfolk State campus.

Compared with single-frequency transmission, we measured **up to 50% less transmission time and 59% less transmitter energy use**. The [IEEE Internet of Things Journal paper](/publications/ieee_iot_journal-article/) and [implementation](https://github.com/SoumadeepDe/LoRa-Peer-To-Peer-Communication---Image-transmission) describe the setup.

## How many radios help?

In a follow-up study, we split the data across synchronized radios. We modeled how frequency hopping and channel occupancy limits affect transmission time in the US 902–928 MHz band. Our measurements differed from the model’s predictions by less than 2%.

Read the [parallel transmission study](/publications/ieee_ojcoms_journal-article/), explore the [firmware and experiments](https://github.com/SoumadeepDe/SX1276_LoRa), or start with our [survey of multimedia over LoRa](/publications/mdpi_journal-article/).

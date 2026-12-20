---
title: Smart bandages for wound monitoring
weight: 1
summary: A network of bandages shares measurements over Bluetooth Low Energy and checks for unusual readings on the device.
show_date: false
---
A wearable sensor can collect measurements all day, but what happens when its connection to a phone or computer drops? For my master’s research at Norfolk State University, I built and tested a network of smart bandages that can coordinate with one another over Bluetooth Low Energy.

## Detecting changes on the bandage

I implemented an anomaly detector on an STM32F411 microcontroller. Running at 84 MHz, the chip took about **1.3 milliseconds** to evaluate a reading. The implementation used about 1.6 kB of RAM and 22.4 kB of flash memory. That small footprint lets the bandage check for unusual readings locally.

I presented the [anomaly detector at IECON 2024](/publications/anomaly-detection/). Our [IEEE Sensors Journal paper](/publications/smart-bandages/) describes how the bandages work together.

## Exploring use outside the lab

Through NSF I-Corps, our team conducted 108 customer discovery interviews to explore how wearable monitoring might fit into healthcare settings. My related work on [batteryless protective equipment](/publications/nfc-ppe/) explores how sensors can operate using power from an NFC reader.

---
title: ''
type: landing
sections:
  - block: resume-biography-3
    content:
      username: me
      button:
        text: Download CV
        url: /uploads/resume.pdf
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: markdown
    id: research
    content:
      title: Research
      text: |-
        **[Smart bandages](/projects/smart-bandages/)** · How much can a bandage do on its own? I built a network of bandages that exchange sensor readings over Bluetooth Low Energy and tested an anomaly detector that runs directly on a microcontroller.

        **[Long-range wireless sensing](/projects/lora/)** · Sending a single image over LoRa can tie up a battery-powered sensor for a long time. My collaborators and I cut transmission time by up to half by alternating between two receivers.

        **[Printing wearable sensors](/projects/plasma-printing/)** · My doctoral work starts at the printhead. I study how the electronics that drive a piezoelectric atomizer affect the quality of conductive patterns printed on flexible surfaces.
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Selected publications
      filters:
        folders: [publications]
        featured_only: true
      archive:
        text: All publications
        link: /publications/
    design:
      view: citation
  - block: markdown
    id: contact
    content:
      title: Get in touch
      text: |-
        For research questions or collaborations, email me at [s.de@spartans.nsu.edu](mailto:s.de@spartans.nsu.edu) or explore my [code on GitHub](https://github.com/SoumadeepDe).
    design:
      columns: '1'
---

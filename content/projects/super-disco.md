+++
title = "ESP32 AC Wall Panel"
description = "An ESP32 air conditioner control panel in rust"
weight = 20
template = "page.html"

[taxonomies]
tags = ["rust", "embedded", "esp32", "home-assistant"]

+++

My journey into learning embedded rust coding for ESP32 devices.

Since I have adopted my air conditioner into home assistant and am now managing
it via [Versatile Thermostat](https://www.versatile-thermostat.org/) I wanted
some physical control panels that replicate the functionality of a traditional
wall panel.

The project is a work in progress and will ultimately result in 2 kinds of panels,
the first being an always powered panel with backlit buttons showing the active mode
and active zone(s). The other would be a battery powered model which would pair a
POE powered S3 with the wall panel's C6 communicating over ESP-NOW. Both models
would display current state information on screen, and the battery powered option
would not have the backlit buttons.

The project integrates with Home Assistant via MQTT.

#### [View Source](https://github.com/narthollis/super-disco){.centered-text}

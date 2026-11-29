---
title: A dew heater for the price of a pizza
description: Nichrome wire, a cheap controller and a few lines of code keep the optics clear all night.
date: 2026-04-28
author: teo
categories: Gear
tags:
- diy
- electronics
- astrophotography
---

Dew is the silent killer of observing sessions. Around two in the morning the air cools past the dew point, and moisture condenses on whatever is coldest, which is always your objective lens.

## Parts

- 2 m of resistance wire (about 7 ohms per metre)
- A strip of neoprene and some aluminium tape
- A small microcontroller board and a MOSFET module
- A temperature and humidity sensor
- A 12 V battery you already own

## The idea

Commercial controllers run the heater at a fixed duty cycle. Ours reads the air temperature and humidity, works out the dew point, and only heats the strap enough to stay a few degrees above it. That saves battery, and it avoids heating the tube so much that it ruins the seeing.

```c
float dewPoint(float tempC, float humidity) {
    const float a = 17.62, b = 243.12;
    float gamma = log(humidity / 100.0) + (a * tempC) / (b + tempC);
    return (b * gamma) / (a - gamma);
}

void loop() {
    float t = sensor.readTemperature();
    float h = sensor.readHumidity();
    float margin = t - dewPoint(t, h);

    // Full power when we are within 1 degree of the dew point, off above 5.
    int duty = constrain(map(margin * 10, 10, 50, 255, 0), 0, 255);
    analogWrite(HEATER_PIN, duty);
    delay(5000);
}
```

## Results

On a night that fogged my unheated finder in forty minutes, the main scope stayed clear for seven hours and the battery still had 60% left. The whole build came to about the cost of a large pizza, if you skip the toppings.

Wiring diagrams and the full sketch are pinned on the clubhouse noticeboard.

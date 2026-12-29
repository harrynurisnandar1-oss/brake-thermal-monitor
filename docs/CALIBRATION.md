# Sensor Calibration Guide

The MLX90614 reading depends on the target's **emissivity**, the distance and the viewing angle. Brake discs are often shiny metal, which has low emissivity, so the raw readings can be off. The firmware corrects for this with a **linear calibration**.

## Current model

```
T_calibrated = a × T_raw + b
```

| Coefficient | Value | Meaning |
|---|---|---|
| `a` | `1.02` | Gain (slope) |
| `b` | `0.3` | Offset (°C) |

The same coefficients are applied to the ambient and object temperatures.

## How to find your own coefficients

You will need a **reference thermometer**, for example a K-type thermocouple probe or a calibrated IR gun.

1. Mount the MLX90614 exactly as it will be used: same distance and angle to the disc.
2. Heat the disc to several different temperatures (for example ambient, 40, 60, 80 and 100 °C).
3. At each temperature, write down:
   - `T_raw`: the "Object raw" value on the Serial Monitor
   - `T_ref`: the reference thermometer reading
4. Fit a straight line through the points. You can use the spreadsheet `SLOPE`/`INTERCEPT` functions or a linear regression:
   ```
   a = SLOPE(T_ref, T_raw)
   b = INTERCEPT(T_ref, T_raw)
   ```
5. Put the new values in the sketch:
   ```cpp
   const float a = 1.02;
   const float b = 0.3;
   ```

### Example data sheet

| Point | T_raw (°C) | T_ref (°C) |
|:---:|:---:|:---:|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

## Tips for accurate readings

- **Field of view:** the standard MLX90614 has a wide FOV of about 90°. Keep the sensor close to the disc so it doesn't also measure the surroundings.
- **Emissivity:** a small patch of high-temperature matte black paint on the disc surface makes the readings much more consistent.
- **Heat soak:** keep the sensor body away from the caliper. A hot sensor housing affects the ambient reading.
- **Sensor range:** the MLX90614 measures objects from −70 °C to +380 °C, which covers normal brake disc temperatures.

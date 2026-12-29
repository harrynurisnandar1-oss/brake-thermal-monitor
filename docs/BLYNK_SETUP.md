# Blynk IoT Setup Guide

This guide sets up the Blynk IoT cloud and mobile app for the brake disc heat monitor.

## 1. Create an account

Sign up at [blynk.cloud](https://blynk.cloud) and install the **Blynk IoT** app on your phone.

## 2. Create a template

1. Open **Developer Zone → My Templates → New Template**.
2. Fill in the template details:
   - **Name:** `Sensor Suhu Infrared MLX90614`
   - **Hardware:** `ESP8266`
   - **Connection type:** `WiFi`
3. Save it, then copy the `BLYNK_TEMPLATE_ID` and `BLYNK_TEMPLATE_NAME` values into the sketch.

## 3. Create the datastreams

Go to **Datastreams → New Datastream → Virtual Pin** and create these four:

| Name | Pin | Data Type | Units | Min | Max | Decimals |
|---|:---:|---|:---:|:---:|:---:|:---:|
| Ambient Raw | V1 | Double | °C | -40 | 125 | #.## |
| Disc Raw | V2 | Double | °C | 0 | 300 | #.## |
| Ambient Calibrated | V3 | Double | °C | -40 | 125 | #.## |
| Disc Calibrated | V4 | Double | °C | 0 | 300 | #.## |

> Turn on **Enable history data** for each datastream so the chart widgets can show trends.

## 4. Build the dashboards

### Web dashboard
- **Gauge** → V4 (Disc Calibrated). Set a colour band that turns red above 80 °C.
- **Chart** → V2 and V4, to compare the raw and calibrated disc temperature.
- **Label** → V3 (Ambient Calibrated).

### Mobile dashboard
Add the same widgets in the app's **Developer Mode**.

## 5. Add a device

1. Go to **Devices → New Device → From Template** and pick the template you created.
2. Open **Device Info** and copy the **Auth Token** into the sketch:
   ```cpp
   #define BLYNK_AUTH_TOKEN "YOUR_BLYNK_AUTH_TOKEN"
   ```

## 6. (Optional) Overheat notification

The firmware does not send Blynk events yet. You can still get alerts with an **Automation**:

1. Go to **Automations → New → Device State**.
2. Set the condition: `Disc Calibrated (V4)` **is greater than** `80`.
3. Set the action: **Send app notification** and/or **Send email**.

## 7. Verify

Power on the device. It should show as **Online** in Blynk, and the widgets should update about every 10 seconds.

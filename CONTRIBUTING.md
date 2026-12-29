# Contributing

Thanks for your interest in improving this project! 🎉

## How to contribute

1. **Fork** the repository and create your branch from `main`:
   ```bash
   git checkout -b feature/short-description
   ```
2. **Make your changes.** Keep each pull request focused on one change.
3. **Test on real hardware** (ESP8266 + MLX90614) whenever you can, and include Serial Monitor output in the PR.
4. **Commit** with a clear message, for example `feat: add BlynkTimer for non-blocking loop`.
5. **Open a pull request** that describes *what* changed and *why*.

## Guidelines

- **Never commit credentials.** Use placeholders such as `YOUR_WIFI_SSID` and `YOUR_BLYNK_AUTH_TOKEN`.
- Follow the existing code style: 2-space indentation, and comments for every hardware-related constant.
- If you change pins, thresholds or Blynk datastreams, update `README.md` and the files in `docs/` too.
- If you change the wiring, update `docs/images/wiring-diagram.png`.

## Reporting issues

When you open an issue, include:
- Your board model and ESP8266 core version
- Your library versions (Blynk, Adafruit MLX90614)
- Steps to reproduce the problem and the Serial Monitor output

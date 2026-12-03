# Security

Sticky can unlock a door and switch things in your home through Home Assistant, so please report problems privately.

- **Report a vulnerability:** use GitHub's "Report a vulnerability" button on the Security tab of this repository. Please do not open a public issue for it.
- **What is protected:** Wi-Fi password, API key and OTA password live only in `esphome/secrets.yaml`, which is git-ignored. The screen talks to Home Assistant over ESPHome's encrypted API.
- **Good to know:** never share a built firmware file (`.bin`): it contains your secrets. Use long random values for the API key and OTA password.

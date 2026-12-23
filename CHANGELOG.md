# Changelog

## 0.1.1
- Fix: charging on the reTerminal E1005 (GPIO39 is released from JTAG so the charger is enabled). New "Charge status" sensor and "Charge enable" switch.
- New Garden page: four lines from `input_text.sticky_garden_1` to `4` in Home Assistant; hidden while they are empty.

## 0.1.0 (first numbered release)
- Glance and Do sides: Today, Calendar, Weather, Forecast, Reminders, History, Year, World clock, Life in weeks, Biorhythm, Now playing, Kitchen timer, Guest Wi-Fi, GitHub, Markets. Do tiles for AC per room, front door, vacuum, dishwasher and washer, each with a short wizard.
- Washer wizard (program, temperature and spin, start) with Start usual and Same as last.
- Live demo and screenshots from sample data.
- Setup note: `api_key` in `secrets.yaml` must be a valid base64 key (`openssl rand -base64 32`).

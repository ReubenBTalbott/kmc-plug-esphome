# KMC Mini smart plug – ESPHome

ESPHome config for the KMC Mini smart plug (Tuya CB2S / BK7231N, board `KT-30153-WIFI`).

- Relay: P26 · Button: P11 (inverted, pull-up) · Status LED: P8 (inverted)
- No Wi-Fi baked in. With no saved network the plug opens an open AP named after the device (`kmc-plug-<mac>`) with a captive portal.
- Home Assistant discovers it via mDNS; ESPHome Builder can adopt it from this repo.
- Hold the button for 10 s to clear saved Wi-Fi. API and OTA are unauthenticated.

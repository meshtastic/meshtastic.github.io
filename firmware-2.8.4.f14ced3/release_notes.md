## 🚀 Enhancements

- Build the T-Echo-Card for releases by @rcarteraz in https://github.com/meshtastic/firmware/pull/12824
- LimitPower: keep a very low tx_power from wrapping to full drive by @Kongduino in https://github.com/meshtastic/firmware/pull/12833

## 🐛 Bug fixes and maintenance

- Fix(NextHopRouter): don't use the pending record after a send re-enters the router by @h3lix1 in https://github.com/meshtastic/firmware/pull/11475
- Meshnology W15: drive the LR2021 TCXO at 2.2 V by @Kongduino in https://github.com/meshtastic/firmware/pull/12826
- Wio Tracker L1 Pro 1W: cap SX1262 drive at 12 dBm and correct PA gain by @Kongduino in https://github.com/meshtastic/firmware/pull/12827
- Web API: answer to the host in web_allowed_origin by @jamesarich in https://github.com/meshtastic/firmware/pull/12831
- Compile the SDL panel only when SDL2 is linked by @BKPepe in https://github.com/meshtastic/firmware/pull/12834
- LR11x0: reset the chip when its RX buffer pointer slips by @jp-bennett in https://github.com/meshtastic/firmware/pull/12842
- Fix(nrf52): use software AES-CTR above 240 bytes by @thebentern in https://github.com/meshtastic/firmware/pull/12850
- Fix(keyverification): add a confirmation step to first-contact verification by @thebentern in https://github.com/meshtastic/firmware/pull/12851
- Pin LovyanGFX to GitHub tag commits instead of the PlatformIO registry by @jp-bennett in https://github.com/meshtastic/firmware/pull/12855
- LR11x0: read frames without clearing the RX buffer by @jp-bennett in https://github.com/meshtastic/firmware/pull/12860
- MQTT downlink: check downlink_enabled on the channel a packet decodes on by @jp-bennett in https://github.com/meshtastic/firmware/pull/12861
- Web server: keep file handlers inside the web root and escape HTML output by @jp-bennett in https://github.com/meshtastic/firmware/pull/12868

**Full Changelog**: https://github.com/meshtastic/firmware/compare/v2.8.4.24904d0...v2.8.4.f14ced3

## 🚀 Enhancements

- Shared e-ink layer: working GDEQ031T10 driver, and a faster BaseUI adapter by @jp-bennett in https://github.com/meshtastic/firmware/pull/12499
- Mesh Pocket V2: build it in releases by @jp-bennett in https://github.com/meshtastic/firmware/pull/12571
- Make USB autoconf work on Windows. by @caveman99 in https://github.com/meshtastic/firmware/pull/12751

## 🐛 Bug fixes and maintenance

- T-Deck Pro keyboard: interrupt-driven reads, no lock-ups, no merged taps by @jp-bennett in https://github.com/meshtastic/firmware/pull/12498
- NRF52: give SPI1 a real "no MISO" pin, so the e-paper DC line stays a GPIO by @Kongduino in https://github.com/meshtastic/firmware/pull/12549
- Fix a log mutex self-deadlock on lines with invalid UTF-8 by @jp-bennett in https://github.com/meshtastic/firmware/pull/12555
- MUI: fix checkIsConnected() condition by @mverch67 in https://github.com/meshtastic/firmware/pull/12559
- Fix(mesh): clamp long names at UTF-8 boundaries by @sanketpatel32 in https://github.com/meshtastic/firmware/pull/12588
- Fix(mesh): answer a PKI DM from an unknown key by @mario7421 in https://github.com/meshtastic/firmware/pull/12612
- Telemetry: send a client-only reading while the to-phone queue has room by @oscgonfer in https://github.com/meshtastic/firmware/pull/12616
- Fix(router): clear next_hop when relaying an opaque packet by @thebentern in https://github.com/meshtastic/firmware/pull/12631
- Fix(router): clear the traffic-management hint when a next hop decays by @thebentern in https://github.com/meshtastic/firmware/pull/12636
- Fix(mesh): answer a PKI DM from a stale key with NO_CHANNEL by @jp-bennett in https://github.com/meshtastic/firmware/pull/12637
- Fix(nodeinfo): announce a new node number at once after the upgrade by @jp-bennett in https://github.com/meshtastic/firmware/pull/12642
- NRF52: give Mesh Pocket V2 SPI1 a real "no MISO" pin by @jp-bennett in https://github.com/meshtastic/firmware/pull/12648
- Fix(position): stop logging the sharing-off skip every 5 seconds by @jp-bennett in https://github.com/meshtastic/firmware/pull/12660
- T-Beam 1W: put the L76K in standby when the GPS is off by @wangzang in https://github.com/meshtastic/firmware/pull/12661
- Keep userPrefs telemetry opt-ins through the opt-in migration by @oscgonfer in https://github.com/meshtastic/firmware/pull/12662
- SenseCAP Indicator: read BaseUI touch through Wire, lock the panel's sleep/wake by @jp-bennett in https://github.com/meshtastic/firmware/pull/12664
- Fix(telemetry): don't store a device metrics request as the sender's metrics by @jamesarich in https://github.com/meshtastic/firmware/pull/12670
- Flag shared factory keypairs of Seeed XIAO nRF52840 kits as low entropy by @formiification in https://github.com/meshtastic/firmware/pull/12692
- Fix(telemetry): ignore empty power, air quality, and health requests by @dzienisz in https://github.com/meshtastic/firmware/pull/12695
- NRF52: repair a corrupt LittleFS directory and keep settings by @jp-bennett in https://github.com/meshtastic/firmware/pull/12712
- Fix(variants): use enum constants for heltec and link32 adc channel definitions by @NomDeTom in https://github.com/meshtastic/firmware/pull/12713
- T-Deck Pro: keep BOOT pulled up in deep sleep so the device stays off by @Xaositek in https://github.com/meshtastic/firmware/pull/12720
- KeyVerification: give clients the final code on both sides by @jp-bennett in https://github.com/meshtastic/firmware/pull/12725
- DMShell: refuse an OPEN that reuses a session id by @jp-bennett in https://github.com/meshtastic/firmware/pull/12726
- PhoneAPI: gate the MQTT proxy and NodeInfo ping on lockdown auth by @jp-bennett in https://github.com/meshtastic/firmware/pull/12727
- MQTT: accept a decoded PKI-topic packet only when it is addressed to us by @jp-bennett in https://github.com/meshtastic/firmware/pull/12728
- AdminModule: the legacy admin channel name only authorizes channel traffic by @jp-bennett in https://github.com/meshtastic/firmware/pull/12729
- NextHopRouter: only let an overheard reply cancel what its sender could by @jp-bennett in https://github.com/meshtastic/firmware/pull/12730
- Harden file handling: XModem, delete_file, Ethernet OTA, meshtasticd REST by @jp-bennett in https://github.com/meshtastic/firmware/pull/12731
- StoreForward: replay broadcasts only from the channel the request proved by @jp-bennett in https://github.com/meshtastic/firmware/pull/12732
- UDP multicast: decode received datagrams on the main loop by @jp-bennett in https://github.com/meshtastic/firmware/pull/12733
- Router: relay a packet whose signature fails against our key as opaque by @jp-bennett in https://github.com/meshtastic/firmware/pull/12734
- Web API: allow only the node's own pages and one configured origin by @jp-bennett in https://github.com/meshtastic/firmware/pull/12736
- MQTT: drop a PUBLISH whose topic length runs past the packet by @jp-bennett in https://github.com/meshtastic/firmware/pull/12737
- S&F: keep pki_encrypted when replaying history to the local phone by @jp-bennett in https://github.com/meshtastic/firmware/pull/12739
- NRF52: keep LE Secure Connections for a fixed Bluetooth PIN by @jp-bennett in https://github.com/meshtastic/firmware/pull/12742
- Router: limit the 'serial'/'gpio' PKC exemption to the modules that need it by @jp-bennett in https://github.com/meshtastic/firmware/pull/12743
- TAK tracker: don't answer position requests by @jp-bennett in https://github.com/meshtastic/firmware/pull/12744
- AdminModule: bind an unpinned admin response to its request's channel by @jp-bennett in https://github.com/meshtastic/firmware/pull/12746
- Admin: pass a remote admin response to the client only if we asked for it by @jp-bennett in https://github.com/meshtastic/firmware/pull/12748
- Fix(telemetry): reset DS248X search state per channel by @sanketpatel32 in https://github.com/meshtastic/firmware/pull/12752
- StoreForward: clear every channel proof on a channel change by @jp-bennett in https://github.com/meshtastic/firmware/pull/12754
- GetFiles: return the unused manifest reservation by @jp-bennett in https://github.com/meshtastic/firmware/pull/12760
- CLIENT_BASE: exclude favorited infrastructure and MQTT nodes from fill-in and early relay by @tylerpieper in https://github.com/meshtastic/firmware/pull/12761
- AdminModule: age the session passkey on the 64-bit uptime clock by @jp-bennett in https://github.com/meshtastic/firmware/pull/12762
- KeyVerification: mark only the key the security number was computed over by @jp-bennett in https://github.com/meshtastic/firmware/pull/12763
- MQTT: publish admin messages only as they went over the air by @jp-bennett in https://github.com/meshtastic/firmware/pull/12764
- Telemetry: DS248X and HM330X stay at 100kHz on a shared I2C bus by @oscgonfer in https://github.com/meshtastic/firmware/pull/12768
- Channels: restore a licensed node's primary without a key by @jamesarich in https://github.com/meshtastic/firmware/pull/12773
- TAK Tracker: send a PLI only at full precision by @jp-bennett in https://github.com/meshtastic/firmware/pull/12777
- Shorten and drop chatty log lines in ACK, admin, web and BLE paths by @jp-bennett in https://github.com/meshtastic/firmware/pull/12778
- LR20xx: clear the RX FIFO when standby cuts off a frame by @NomDeTom in https://github.com/meshtastic/firmware/pull/12784
- Test_device_telemetry_request: start each test from an empty node DB by @jp-bennett in https://github.com/meshtastic/firmware/pull/12788
- Radio: drop received frames whose LoRa header omits the CRC by @jp-bennett in https://github.com/meshtastic/firmware/pull/12790
- MeshModule: clear currentRequest when a module returns STOP by @jp-bennett in https://github.com/meshtastic/firmware/pull/12791
- LR2021: drop frames whose RX FIFO is short of the reported length by @jp-bennett in https://github.com/meshtastic/firmware/pull/12797

## ⚙️ Dependencies

- Update platformio/nordicnrf52 to v11.1.0 by @app/renovate in https://github.com/meshtastic/firmware/pull/12562
- Update device-ui to 71ec6f5: keep the screen on after a wake from blank by @jp-bennett in https://github.com/meshtastic/firmware/pull/12634

**Full Changelog**: https://github.com/meshtastic/firmware/compare/v2.8.3.65961e2...v2.8.4.24904d0

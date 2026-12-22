# richa

KiCad boards for the richa robot, built around the ESP32-C3 SuperMini.

![All board versions](boards_overview_2026-12-22.png)

| Board | Versions |
|---|---|
| 31_richa_c3_move | original, v2, v2_oled, v2_tp4056, v2_oled_tp4056, v2_ip5306, v2_oled_ip5306 |
| 32_richa_c3_keys | v1, v2, v2_oled, v2_tp4056, v2_oled_tp4056, v2_ip5306, v2_oled_ip5306 |
| 33_richa_c3_oled | v1, v2, v3 |
| 33_richa_c3_pannel | v1, v2, v2_oled, v2_tp4056, v2_oled_tp4056, v2_ip5306, v2_oled_ip5306 |
| 34_richa_c3_servo_sonar | v1, v2, v3 |
| 35_richa_c3_js | v1, v2 |
| 36_richa_c3_servo_sonar_batman | v1, v2, v2_oled, v2_tp4056, v2_oled_tp4056, v2_ip5306, v2_oled_ip5306 |
| 37_rich_light_move | v1, v2, v3 |
| 38_rich_light_move_chassis | |
| 39_richa_c3_move_l9110s | v1 (2x L9110S), v1_oled, v1_tp4056, v1_oled_tp4056, v1_ip5306, v1_oled_ip5306 |
| 40_richa_c3_vlx | v1 (VL53L0X), v1_oled, v1_tp4056, v1_oled_tp4056, v1_ip5306, v1_oled_ip5306 |
| 41_richa_c3_pot | v1 (RK09K pot), v1_oled, v1_tp4056, v1_oled_tp4056, v1_ip5306, v1_oled_ip5306 |
| 42_richa_c3_2oled | v1 (two OLED eyes + VL53L0X) |
| 43_richa_c3_relay | v1 (SRD-05VDC relay) |

## Version suffixes

- **LED version** (v2 / v3 / v1 of new boards): mounting tabs from board 37, red LED plus green LED (wifi connected).
- **_oled**: adds a right-angle 4-pin socket (GND VCC SCL SDA) on the edge opposite the power connector, for a debug OLED.
- **_tp4056**: TP4056 charger (no battery protection, use a protected cell) and AP2112K-3.3 regulator. The battery is VCC.
- **_ip5306**: IP5306 charger with 5V boost (VCC) and AP2112K-3.3 regulator. Press KEY to wake it.

Charger versions charge through the SuperMini's USB port.
Each new version folder has `render_top.png`, `schematic.pdf` and its ERC/DRC reports.

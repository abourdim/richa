# richa and micro:bit: 1S and 2S battery holder versions (25/12/2026)

Every board now has two new versions, each in its own new folder. The existing versions were not changed.

- **1S** (like board 111): one 18650 under the board, using the MYOUNG A1BJ033 or A1AJ006 holder (both footprints overlap). IP5306_I2C charges it from the SuperMini USB (I2C 0x75). ON/OFF slide switch, two rounded zip-tie notches, and the M3 middle hole where the board has room for it.
- **2S** (like board 112): two 18650s in series under a 56 mm wide board, charged outside the board. AO3401A protects against a reversed battery. A TPS565208 buck gives 5 V, with an AP2112K for 3.3 V.
- **Battery level:** every new version can read the battery. Most use a 100k/100k divider to a free ADC pin. 1S boards with no free ADC pin read it from the IP5306 over I2C; 2S boards with no free ADC pin use an MCP3021 on I2C.

Overview images: [1S](reports/overview_1s_18650.png), [2S](reports/overview_2s.png).

## Totals

| Family | Versions | ERC errors | Unrouted connections | Parity |
|---|---|---|---|---|
| richa 1S | 68 | 0 (except board 33: 4, from the original design) | 41 on 31 versions | logo only |
| richa 2S | 68 | 0 (except board 33: 7, from the original design) | 5 on 3 versions | logo only (74: 3) |
| micro:bit 1S | 57 | 0 | 0 | 0 |
| micro:bit 2S | 56 | 0 | 0 | 0 |

The micro:bit versions have 0 DRC errors.

## What still needs a hand in KiCad

- **Unrouted connections:** 102 1S (1), 103 1S (1), 103 2S (1), 33 1S (1), 36 2S (2), 39 1S (1), 40 2S (2), 42 1S (1), 43 1S (1), 44 1S (2), 47 1S (1), 48 1S (2), 49 1S (2), 50 1S (1), 53 1S (1), 57 1S (1), 58 1S (1), 59 1S (3), 64 1S (1), 67 1S (3), 68 1S (1), 69 1S (1), 73 1S (1), 80 1S (1), 82 1S (1), 84 1S (1), 88 1S (1), 89 1S (1), 91 1S (1), 93 1S (1), 94 1S (2), 96 1S (3), 98 1S (1), 99 1S (1). The autorouter could not fit these. Finish them by hand in KiCad: press X and follow the ratsnest line.
- **DRC errors that are expected or come from the original boards:**
  - courtyards_overlap: the two holders overlap on purpose, and the holders sit under the board.
  - zones_intersect.
  - starved_thermal and track_width: thin autorouted traces on GND pads.
  - clearance: board 103 (PCA9685 pin pitch, same as v1), the slide switch's own 0.25 mm pads, and board 69's header.
- **Copper too close to the board edge:** 15 versions still have a trace or pad within 0.3 mm of the edge. I moved the zip-tie notches away from the pads on 1S versions where they used to hit an LED resistor; on 42 of the 46 affected boards that cleared the edge error, routed more connections, or both.
- **Board 33 ERC:** the WS2812-style LED symbol has its GND pin typed as an output. This comes from the original board 33.
- **Boards 42 and 43, 1S:** rebuilt so the charger sits beside the holder and no longer overlaps U2/J7 (42) or R5/U3 (43). There are no shorts now.

## Boards 111 and 112 (the patterns for the others)

- [111_richa_c3_move_18650/v1](111_richa_c3_move_18650/v1): 5 unrouted connections, parity 0.
- [111_richa_c3_move_18650/v2_l9110s](111_richa_c3_move_18650/v2_l9110s): 2 unrouted connections, parity 0.
- [112_richa_c3_move_2s/v1](112_richa_c3_move_2s/v1): 2 unrouted connections, parity 0.

## All versions

ERC err and DRC err count errors only; warnings are left out. Unrouted connections are in bold.

| Board | 1S folder | 1S ERC err | 1S DRC err | 1S unrouted | 1S size mm | 2S folder | 2S ERC err | 2S DRC err | 2S unrouted | 2S size mm |
|---|---|---|---|---|---|---|---|---|---|---|
| 32_richa_c3_keys | [v2_oled_18650](32_richa_c3_keys/v2_oled_18650) | 0 | 18 | 0 | 32×87 | [v2_oled_2s](32_richa_c3_keys/v2_oled_2s) | 0 | 16 | 0 | 56×88 |
| 33_richa_c3_pannel | [v2_oled_18650](33_richa_c3_pannel/v2_oled_18650) | 4 | 21 | **1** | 32×87 | [v2_oled_2s](33_richa_c3_pannel/v2_oled_2s) | 7 | 17 | 0 | 56×88 |
| 36_richa_c3_servo_sonar_batman | [v2_oled_18650](36_richa_c3_servo_sonar_batman/v2_oled_18650) | 0 | 26 | 0 | 34×95 | [v2_oled_2s](36_richa_c3_servo_sonar_batman/v2_oled_2s) | 0 | 20 | **2** | 56×91 |
| 39_richa_c3_move_l9110s | [v1_oled_18650](39_richa_c3_move_l9110s/v1_oled_18650) | 0 | 22 | **1** | 32×87 | [v1_oled_2s](39_richa_c3_move_l9110s/v1_oled_2s) | 0 | 14 | 0 | 56×88 |
| 40_richa_c3_vlx | [v1_oled_18650](40_richa_c3_vlx/v1_oled_18650) | 0 | 21 | 0 | 34×95 | [v1_oled_2s](40_richa_c3_vlx/v1_oled_2s) | 0 | 23 | **2** | 56×91 |
| 41_richa_c3_pot | [v1_oled_18650](41_richa_c3_pot/v1_oled_18650) | 0 | 22 | 0 | 32×91 | [v1_oled_2s](41_richa_c3_pot/v1_oled_2s) | 0 | 20 | 0 | 56×88 |
| 42_richa_c3_2oled | [v1_18650](42_richa_c3_2oled/v1_18650) | 0 | 11 | **1** | 52×83 | [v1_2s](42_richa_c3_2oled/v1_2s) | 0 | 10 | 0 | 56×84 |
| 43_richa_c3_relay | [v1_18650](43_richa_c3_relay/v1_18650) | 0 | 14 | **1** | 32×115 | [v1_2s](43_richa_c3_relay/v1_2s) | 0 | 16 | 0 | 56×90 |
| 44_richa_c3_line | [v2_18650](44_richa_c3_line/v2_18650) | 0 | 15 | **2** | 32×87 | [v2_2s](44_richa_c3_line/v2_2s) | 0 | 13 | 0 | 56×88 |
| 45_richa_c3_imu | [v2_18650](45_richa_c3_imu/v2_18650) | 0 | 17 | 0 | 38×88 | [v2_2s](45_richa_c3_imu/v2_2s) | 0 | 13 | 0 | 56×89 |
| 46_richa_c3_env | [v2_18650](46_richa_c3_env/v2_18650) | 0 | 20 | 0 | 32×87 | [v2_2s](46_richa_c3_env/v2_2s) | 0 | 13 | 0 | 56×87 |
| 47_richa_c3_sound | [v2_18650](47_richa_c3_sound/v2_18650) | 0 | 17 | **1** | 32×87 | [v2_2s](47_richa_c3_sound/v2_2s) | 0 | 12 | 0 | 56×87 |
| 48_richa_c3_colour | [v2_18650](48_richa_c3_colour/v2_18650) | 0 | 15 | **2** | 32×87 | [v2_2s](48_richa_c3_colour/v2_2s) | 0 | 11 | 0 | 56×88 |
| 49_richa_c3_audio | [v2_18650](49_richa_c3_audio/v2_18650) | 0 | 20 | **2** | 32×87 | [v2_2s](49_richa_c3_audio/v2_2s) | 0 | 11 | 0 | 56×88 |
| 50_richa_c3_encoder | [v2_18650](50_richa_c3_encoder/v2_18650) | 0 | 18 | **1** | 32×95 | [v2_2s](50_richa_c3_encoder/v2_2s) | 0 | 11 | 0 | 56×87 |
| 51_richa_c3_touch | [v2_18650](51_richa_c3_touch/v2_18650) | 0 | 17 | 0 | 38×88 | [v2_2s](51_richa_c3_touch/v2_2s) | 0 | 13 | 0 | 56×89 |
| 52_richa_c3_ir | [v2_18650](52_richa_c3_ir/v2_18650) | 0 | 19 | 0 | 32×87 | [v2_2s](52_richa_c3_ir/v2_2s) | 0 | 13 | 0 | 56×87 |
| 53_richa_c3_stepper | [v2_18650](53_richa_c3_stepper/v2_18650) | 0 | 17 | **1** | 32×87 | [v2_2s](53_richa_c3_stepper/v2_2s) | 0 | 11 | 0 | 56×87 |
| 54_richa_c3_power | [v2_18650](54_richa_c3_power/v2_18650) | 0 | 23 | 0 | 38×88 | [v2_2s](54_richa_c3_power/v2_2s) | 0 | 15 | 0 | 56×89 |
| 55_richa_c3_wheels | [v2_18650](55_richa_c3_wheels/v2_18650) | 0 | 22 | 0 | 32×87 | [v2_2s](55_richa_c3_wheels/v2_2s) | 0 | 13 | 0 | 56×87 |
| 56_richa_c3_grove | [v2_18650](56_richa_c3_grove/v2_18650) | 0 | 27 | 0 | 38×88 | [v2_2s](56_richa_c3_grove/v2_2s) | 0 | 13 | 0 | 56×89 |
| 57_richa_c3_gps | [v2_18650](57_richa_c3_gps/v2_18650) | 0 | 19 | **1** | 32×87 | [v2_2s](57_richa_c3_gps/v2_2s) | 0 | 11 | 0 | 56×87 |
| 58_richa_c3_servo16 | [v2_18650](58_richa_c3_servo16/v2_18650) | 0 | 17 | **1** | 32×87 | [v2_2s](58_richa_c3_servo16/v2_2s) | 0 | 13 | 0 | 56×87 |
| 59_richa_c3_gpio16 | [v2_18650](59_richa_c3_gpio16/v2_18650) | 0 | 13 | **3** | 38×96 | [v2_2s](59_richa_c3_gpio16/v2_2s) | 0 | 14 | 0 | 56×89 |
| 60_richa_c3_keypad | [v2_18650](60_richa_c3_keypad/v2_18650) | 0 | 15 | 0 | 38×88 | [v2_2s](60_richa_c3_keypad/v2_2s) | 0 | 13 | 0 | 56×89 |
| 61_richa_c3_matrix | [v2_18650](61_richa_c3_matrix/v2_18650) | 0 | 17 | 0 | 32×87 | [v2_2s](61_richa_c3_matrix/v2_2s) | 0 | 11 | 0 | 56×87 |
| 62_richa_c3_score | [v2_18650](62_richa_c3_score/v2_18650) | 0 | 19 | 0 | 32×87 | [v2_2s](62_richa_c3_score/v2_2s) | 0 | 13 | 0 | 56×87 |
| 63_richa_c3_epaper | [v2_18650](63_richa_c3_epaper/v2_18650) | 0 | 17 | 0 | 38×88 | [v2_2s](63_richa_c3_epaper/v2_2s) | 0 | 13 | 0 | 56×89 |
| 64_richa_c3_gesture | [v2_18650](64_richa_c3_gesture/v2_18650) | 0 | 20 | **1** | 32×87 | [v2_2s](64_richa_c3_gesture/v2_2s) | 0 | 16 | 0 | 56×87 |
| 65_richa_c3_rfid | [v2_18650](65_richa_c3_rfid/v2_18650) | 0 | 17 | 0 | 32×87 | [v2_2s](65_richa_c3_rfid/v2_2s) | 0 | 13 | 0 | 56×87 |
| 66_richa_c3_weight | [v2_18650](66_richa_c3_weight/v2_18650) | 0 | 13 | 0 | 32×87 | [v2_2s](66_richa_c3_weight/v2_2s) | 0 | 13 | 0 | 56×87 |
| 67_richa_c3_heart | [v2_18650](67_richa_c3_heart/v2_18650) | 0 | 19 | **3** | 32×87 | [v2_2s](67_richa_c3_heart/v2_2s) | 0 | 14 | 0 | 56×88 |
| 68_richa_c3_gas | [v2_18650](68_richa_c3_gas/v2_18650) | 0 | 18 | **1** | 32×87 | [v2_2s](68_richa_c3_gas/v2_2s) | 0 | 12 | 0 | 56×87 |
| 69_richa_c3_magnet | [v2_18650](69_richa_c3_magnet/v2_18650) | 0 | 20 | **1** | 32×87 | [v2_2s](69_richa_c3_magnet/v2_2s) | 0 | 16 | 0 | 56×87 |
| 70_richa_c3_mosfet | [v2_18650](70_richa_c3_mosfet/v2_18650) | 0 | 18 | 0 | 38×88 | [v2_2s](70_richa_c3_mosfet/v2_2s) | 0 | 22 | 0 | 56×89 |
| 71_richa_c3_garden | [v2_18650](71_richa_c3_garden/v2_18650) | 0 | 16 | 0 | 36×88 | [v2_2s](71_richa_c3_garden/v2_2s) | 0 | 15 | 0 | 56×88 |
| 72_richa_c3_haptic | [v2_18650](72_richa_c3_haptic/v2_18650) | 0 | 18 | 0 | 32×87 | [v2_2s](72_richa_c3_haptic/v2_2s) | 0 | 14 | 0 | 56×87 |
| 73_richa_c3_sd | [v2_18650](73_richa_c3_sd/v2_18650) | 0 | 19 | **1** | 32×87 | [v2_2s](73_richa_c3_sd/v2_2s) | 0 | 13 | 0 | 56×87 |
| 74_richa_c3_servo | [v2_18650](74_richa_c3_servo/v2_18650) | 0 | 15 | 0 | 48×88 | [v2_2s](74_richa_c3_servo/v2_2s) | 0 | 14 | 0 | 56×88 |
| 75_richa_c3_n20 | [v2_18650](75_richa_c3_n20/v2_18650) | 0 | 11 | 0 | 38×88 | [v2_2s](75_richa_c3_n20/v2_2s) | 0 | 13 | 0 | 56×89 |
| 76_richa_c3_cservo | [v2_18650](76_richa_c3_cservo/v2_18650) | 0 | 16 | 0 | 38×88 | [v2_2s](76_richa_c3_cservo/v2_2s) | 0 | 12 | 0 | 56×89 |
| 77_richa_c3_pantilt | [v2_18650](77_richa_c3_pantilt/v2_18650) | 0 | 16 | 0 | 38×88 | [v2_2s](77_richa_c3_pantilt/v2_2s) | 0 | 12 | 0 | 56×89 |
| 78_richa_c3_gripper | [v2_18650](78_richa_c3_gripper/v2_18650) | 0 | 17 | 0 | 38×88 | [v2_2s](78_richa_c3_gripper/v2_2s) | 0 | 14 | 0 | 56×94 |
| 79_richa_c3_bumpers | [v2_18650](79_richa_c3_bumpers/v2_18650) | 0 | 18 | 0 | 38×88 | [v2_2s](79_richa_c3_bumpers/v2_2s) | 0 | 12 | 0 | 56×93 |
| 80_richa_c3_tofarray | [v2_18650](80_richa_c3_tofarray/v2_18650) | 0 | 15 | **1** | 32×87 | [v2_2s](80_richa_c3_tofarray/v2_2s) | 0 | 20 | 0 | 56×92 |
| 81_richa_c3_cliff | [v2_18650](81_richa_c3_cliff/v2_18650) | 0 | 17 | 0 | 38×88 | [v2_2s](81_richa_c3_cliff/v2_2s) | 0 | 11 | 0 | 56×88 |
| 82_richa_c3_thermal | [v2_18650](82_richa_c3_thermal/v2_18650) | 0 | 19 | **1** | 32×87 | [v2_2s](82_richa_c3_thermal/v2_2s) | 0 | 11 | 0 | 56×87 |
| 83_richa_c3_compass | [v2_18650](83_richa_c3_compass/v2_18650) | 0 | 19 | 0 | 32×87 | [v2_2s](83_richa_c3_compass/v2_2s) | 0 | 15 | 0 | 56×87 |
| 84_richa_c3_rain | [v2_18650](84_richa_c3_rain/v2_18650) | 0 | 14 | **1** | 32×87 | [v2_2s](84_richa_c3_rain/v2_2s) | 0 | 10 | 0 | 56×87 |
| 85_richa_c3_air | [v2_18650](85_richa_c3_air/v2_18650) | 0 | 20 | 0 | 32×87 | [v2_2s](85_richa_c3_air/v2_2s) | 0 | 12 | 0 | 56×87 |
| 86_richa_c3_lidar | [v2_18650](86_richa_c3_lidar/v2_18650) | 0 | 19 | 0 | 32×87 | [v2_2s](86_richa_c3_lidar/v2_2s) | 0 | 13 | 0 | 56×87 |
| 87_richa_c3_lora | [v2_18650](87_richa_c3_lora/v2_18650) | 0 | 15 | 0 | 38×88 | [v2_2s](87_richa_c3_lora/v2_2s) | 0 | 13 | 0 | 56×89 |
| 88_richa_c3_nrf24 | [v2_18650](88_richa_c3_nrf24/v2_18650) | 0 | 16 | **1** | 32×87 | [v2_2s](88_richa_c3_nrf24/v2_2s) | 0 | 15 | 0 | 56×87 |
| 89_richa_c3_rs485 | [v2_18650](89_richa_c3_rs485/v2_18650) | 0 | 19 | **1** | 32×87 | [v2_2s](89_richa_c3_rs485/v2_2s) | 0 | 11 | 0 | 56×87 |
| 90_richa_c3_buttons | [v2_18650](90_richa_c3_buttons/v2_18650) | 0 | 18 | 0 | 38×88 | [v2_2s](90_richa_c3_buttons/v2_2s) | 0 | 15 | 0 | 56×89 |
| 91_richa_c3_slider | [v2_18650](91_richa_c3_slider/v2_18650) | 0 | 19 | **1** | 32×87 | [v2_2s](91_richa_c3_slider/v2_2s) | 0 | 11 | 0 | 56×87 |
| 92_richa_c3_solar | [v2_18650](92_richa_c3_solar/v2_18650) | 0 | 15 | 0 | 38×96 | [v2_2s](92_richa_c3_solar/v2_2s) | 0 | 11 | 0 | 56×88 |
| 93_richa_c3_rtc | [v2_18650](93_richa_c3_rtc/v2_18650) | 0 | 17 | **1** | 32×87 | [v2_2s](93_richa_c3_rtc/v2_2s) | 0 | 13 | 0 | 56×87 |
| 94_richa_c3_tft | [v2_18650](94_richa_c3_tft/v2_18650) | 0 | 15 | **2** | 32×87 | [v2_2s](94_richa_c3_tft/v2_2s) | 0 | 13 | 0 | 56×88 |
| 95_richa_c3_cam | [v2_18650](95_richa_c3_cam/v2_18650) | 0 | 14 | 0 | 38×111 | [v2_2s](95_richa_c3_cam/v2_2s) | 0 | 14 | 0 | 56×88 |
| 96_richa_c3_voice | [v2_18650](96_richa_c3_voice/v2_18650) | 0 | 18 | **3** | 32×87 | [v2_2s](96_richa_c3_voice/v2_2s) | 0 | 16 | 0 | 56×88 |
| 97_richa_c3_can | [v2_18650](97_richa_c3_can/v2_18650) | 0 | 16 | 0 | 32×87 | [v2_2s](97_richa_c3_can/v2_2s) | 0 | 13 | 0 | 56×87 |
| 98_richa_c3_usbhost | [v2_18650](98_richa_c3_usbhost/v2_18650) | 0 | 16 | **1** | 32×87 | [v2_2s](98_richa_c3_usbhost/v2_2s) | 0 | 12 | 0 | 56×87 |
| 99_richa_c3_fuel | [v2_18650](99_richa_c3_fuel/v2_18650) | 0 | 18 | **1** | 32×87 | [v2_2s](99_richa_c3_fuel/v2_2s) | 0 | 13 | 0 | 56×87 |
| 100_richa_c3_fan | [v2_18650](100_richa_c3_fan/v2_18650) | 0 | 15 | 0 | 38×88 | [v2_2s](100_richa_c3_fan/v2_2s) | 0 | 14 | 0 | 56×89 |
| 101_richa_c3_laser | [v2_18650](101_richa_c3_laser/v2_18650) | 0 | 16 | 0 | 38×88 | [v2_2s](101_richa_c3_laser/v2_2s) | 0 | 11 | 0 | 56×88 |
| 102_richa_c3_sonar3 | [v2_18650](102_richa_c3_sonar3/v2_18650) | 0 | 19 | **1** | 38×88 | [v2_2s](102_richa_c3_sonar3/v2_2s) | 0 | 12 | 0 | 56×94 |
| 103_richa_c3_arm | [v2_18650](103_richa_c3_arm/v2_18650) | 0 | 44 | **1** | 38×156 | [v2_2s](103_richa_c3_arm/v2_2s) | 0 | 41 | **1** | 56×88 |


## Compact 1S versions (under 100 × 100 mm)

Only three 1S versions were longer than 100 mm. Each one now has a compact copy in a new folder, and the old folders are unchanged. Each group of parts keeps its own layout and moves as one piece: the SuperMini goes just below the holder's top pins, small groups move into the free space, and the relay and the switches can turn 90°. Every compact version still has the M3 hole at the centre of the holder; 95 and 43 get it back. Nothing sits in front of the SuperMini's USB-C port.

| Board | Before | Compact folder | Size (with tabs) | ERC errors | DRC errors | Unrouted connections |
|---|---|---|---|---|---|---|
| 103_richa_c3_arm | v2_18650, 38×156 | [v3_18650_compact](103_richa_c3_arm/v3_18650_compact) | 38×98 | 0 | 58 | 3 (GND) |
| 95_richa_c3_cam | v2_18650, 38×111 | [v3_18650_compact](95_richa_c3_cam/v3_18650_compact) | 36×98 | 0 | 24 | 1 (GND) |
| 43_richa_c3_relay | v1_18650, 32×115 | [v2_18650_compact](43_richa_c3_relay/v2_18650_compact) | 34×98 | 0 | 28 | 5 (4 GND, 1 vbat) |

- **More errors than before:** they are mostly starved thermals, where the denser routing leaves fewer thermal spokes on GND pads. Board 103's 20 clearance errors come from the PCA9685 footprint itself, the same as before.
- **Battery level:** these versions read it the same way as the other 1S versions, from the IP5306 level register over I2C.

![compact](reports/compact_3_boards.png)

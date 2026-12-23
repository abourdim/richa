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
| 44_richa_c3_line | v1 (5x TCRT5000 line sensors (digital)) |
| 45_richa_c3_imu | v1 (MPU6050 IMU) |
| 46_richa_c3_env | v1 (BME280 + BH1750) |
| 47_richa_c3_sound | v1 (MAX4466 microphone) |
| 48_richa_c3_colour | v1 (TCS34725 colour sensor) |
| 49_richa_c3_audio | v1 (MAX98357A I2S amplifier) |
| 50_richa_c3_encoder | v1 (EC11 rotary encoder) |
| 51_richa_c3_touch | v1 (4x TTP223 touch pads) |
| 52_richa_c3_ir | v1 (VS1838B IR receiver + IR LED) |
| 53_richa_c3_stepper | v1 (2x stepper driver sockets (no battery level)) |
| 54_richa_c3_power | v1 (2S battery hub: buck, INA219, switch (no TP4056)) |
| 55_richa_c3_wheels | v1 (2x wheel encoders) |
| 56_richa_c3_grove | v1 (4x Grove I2C ports) |
| 57_richa_c3_gps | v1 (GPS (UART)) |
| 58_richa_c3_servo16 | v1 (PCA9685 16 servos + servo power terminal) |
| 59_richa_c3_gpio16 | v1 (MCP23017 16-pin GPIO expander) |
| 60_richa_c3_keypad | v1 (PCF8574 keypad) |
| 61_richa_c3_matrix | v1 (WS2812 LED matrix) |
| 62_richa_c3_score | v1 (TM1637 score display) |
| 63_richa_c3_epaper | v1 (e-paper (SPI)) |
| 64_richa_c3_gesture | v1 (APDS-9960 gesture) |
| 65_richa_c3_rfid | v1 (PN532 RFID) |
| 66_richa_c3_weight | v1 (HX711 weight) |
| 67_richa_c3_heart | v1 (MAX30102 heart rate) |
| 68_richa_c3_gas | v1 (MQ gas sensor (heater needs 5V)) |
| 69_richa_c3_magnet | v1 (A3144 Hall + reed switch) |
| 70_richa_c3_mosfet | v1 (2x MOSFET load switches) |
| 71_richa_c3_garden | v1 (soil probe + pump switch) |
| 72_richa_c3_haptic | v1 (vibration motor) |
| 73_richa_c3_sd | v1 (microSD (3.3V module)) |
| 74_richa_c3_servo | v1 (one servo: SG90 cut-out + 2x M2 screw holes) |
| 75_richa_c3_n20 | v1 (DRV8833 + 2 N20 encoders (no battery level)) |
| 76_richa_c3_cservo | v1 (2 continuous-rotation servos) |
| 77_richa_c3_pantilt | v1 (pan-tilt servos) |
| 78_richa_c3_gripper | v1 (gripper servo + open/closed switches) |
| 79_richa_c3_bumpers | v1 (4 bumper microswitches (JST-PH)) |
| 80_richa_c3_tofarray | v1 (3x VL53L0X ToF array) |
| 81_richa_c3_cliff | v1 (3 cliff IR sensors) |
| 82_richa_c3_thermal | v1 (AMG8833 thermal camera) |
| 83_richa_c3_compass | v1 (QMC5883L compass) |
| 84_richa_c3_rain | v1 (rain sensor + water level (no battery level)) |
| 85_richa_c3_air | v1 (SGP30 / ENS160 air quality) |
| 86_richa_c3_lidar | v1 (VL53L1X lidar (4 m)) |
| 87_richa_c3_lora | v1 (LoRa SX1278 RA-02 (SPI)) |
| 88_richa_c3_nrf24 | v1 (nRF24L01 radio (SPI)) |
| 89_richa_c3_rs485 | v1 (RS485 auto-direction (UART)) |
| 90_richa_c3_buttons | v1 (4 arcade buttons (JST-XH)) |
| 91_richa_c3_slider | v1 (60 mm slide pot) |
| 92_richa_c3_solar | v1 (solar CN3791 + INA219) |
| 93_richa_c3_rtc | v1 (DS3231 real-time clock) |
| 94_richa_c3_tft | v1 (ST7789 240x240 colour TFT (SPI)) |
| 95_richa_c3_cam | v1 (ESP32-CAM link (UART)) |
| 96_richa_c3_voice | v1 (voice: INMP441 mic + MAX98357A amp (I2S)) |
| 97_richa_c3_can | v1 (CAN bus SN65HVD230 (TWAI)) |
| 98_richa_c3_usbhost | v1 (CH9350 USB host (UART)) |
| 99_richa_c3_fuel | v1 (MAX17048 fuel gauge) |
| 100_richa_c3_fan | v1 (fan / Peltier MOSFET + NTC) |
| 101_richa_c3_laser | v1 (laser + light sensor (tripwire)) |
| 102_richa_c3_sonar3 | v1 (3x HC-SR04 ultrasonic array) |
| 103_richa_c3_arm | v1 (robot arm: PCA9685 chip + 6 servo headers) |
| 104_richa_c3_move_i2c | v1 (31 move + IP5306_I2C charger) |
| 105_richa_c3_keys_i2c | v1 (32 keys + IP5306_I2C charger) |
| 106_richa_c3_pannel_i2c | v1 (33 pannel + IP5306_I2C charger) |
| 107_richa_c3_batman_i2c | v1 (36 servo sonar batman + IP5306_I2C charger) |
| 108_richa_c3_move_l9110s_i2c | v1 (39 move L9110S + IP5306_I2C charger) |
| 109_richa_c3_vlx_i2c | v1 (40 VL53L0X + IP5306_I2C charger) |
| 110_richa_c3_pot_i2c | v1 (41 potentiometer + IP5306_I2C charger) |

Boards 44-103 each have one full version: tabs, red/green LEDs, debug OLED socket, TP4056 charger and AP2112K-3.3 regulator (54 has a 2S battery instead).

![Boards 44-74](boards_44_74_overview_2026-12-23.png)

![Boards 75-103](boards_75_103_overview_2026-12-23.png)

Boards 104-110 copy the IP5306 versions of 31, 32, 33 pannel, 36, 39, 40 and 41 (LEDs, debug OLED socket) with the IP5306_I2C chip (LCSC C488349) and a 1S Li-ion / LiPo battery. The chip sits on the ESP32 I2C bus at address 0x75 (0xEA 8-bit): SCL pin 2 = GPIO9, SDA pin 3 = GPIO8, with 2k2 pull-ups to 3V3. 109 shares the VL53L0X bus (GPIO21/GPIO20) and its 4k7 pull-ups. IRQ (pin 4) is not connected. Firmware: set reg 0x00 bit 1 = 1 to keep the 5V boost on at light load.

![Boards 104-110](boards_104_110_overview_2026-12-23.png)

## Version suffixes

- **LED version** (v2 / v3 / v1 of new boards): mounting tabs from board 37, red LED plus green LED (wifi connected).
- **_oled**: adds a right-angle 4-pin socket (GND VCC SCL SDA) on the edge opposite the power connector, for a debug OLED.
- **_tp4056**: TP4056 charger (no battery protection, use a protected cell) and AP2112K-3.3 regulator. The battery is VCC.
- **_ip5306**: IP5306 charger with 5V boost (VCC) and AP2112K-3.3 regulator. Press KEY to wake it.
- **_i2c** (boards 104-110): IP5306_I2C instead of IP5306, so the ESP32 can read charge state and set the boost over I2C.

Charger versions charge through the SuperMini's USB port.
Each new version folder has `render_top.png`, `schematic.pdf` and its ERC/DRC reports.

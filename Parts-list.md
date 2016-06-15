Welcome to the OZ890-BMS wiki!

Parts list:

EcityPower/BMSBattery 'Smart BMS' 

[https://bmsbattery.com/bmspcm/330-smart-bms-513-cells-in-series-bms-pcm.html#/212-discharge_current-20_40a](https://bmsbattery.com/bmspcm/330-smart-bms-513-cells-in-series-bms-pcm.html#/212-discharge_current-20_40a)

`I've used`

`Arduino MEGA 2560`

LCD display: 
[http://www.dx.com/p/2-8-tft-lcd-touch-shield-module-for-arduino-silver-blue-black-223437#.V2BmBPl96Uk](http://www.dx.com/p/2-8-tft-lcd-touch-shield-module-for-arduino-silver-blue-black-223437#.V2BmBPl96Uk)

`and`

`Arduino NANO `

`plus`

`ESP8266`

`Esp8266 needs a level switcher to 3.3V, found that here: `
[http://www.dx.com/p/esp8266-serial-wi-fi-wireless-esp-01-adapter-module-3-3v-5v-compatible-for-arduino-403053#.V2BlIPl96Uk](http://www.dx.com/p/esp8266-serial-wi-fi-wireless-esp-01-adapter-module-3-3v-5v-compatible-for-arduino-403053#.V2BlIPl96Uk)

`The logic of ESP8266 is that if found, it connects to my home WIFI. Useful for charging and testing at home. Fill your own SSID+password in the beginning of the program`



`Please note that the BMS-Config is very experimental and not very user friendly, DONT run any of the menu functions until you've read, understood and tweaked the code.`

`The re-writing of the EEPROM to store calibration data works. But it's a very specific way to make it work:`

`-1. Dump EEPROM, store it somewhere`

`0. Check password, take note if it matches the one in the code (B8, 2C). If not, change code`

`1. Measure all your battery cells with something you trust, I used my Turnigy charger`

`2. Enter those measurements into the calibrated[12] array, in mV:`

`uint16_t calibrated[12] = {`

	`4180,`
	`4170,`
	`4170,`
	`4170,`
	`4170,`
	`4170, // 6`
	`4170,`
	`4170,`
	`4170,`
	`4160,`
	`4160,`
	`4160 };`

`3. Compile, upload`

`4. Start pwd authentication (6)`

`5. Set password`

`6. Show password, look for PWD_OK = true`

`7. If not PWD_OK, try reset password, then set password again`

`8. Do song and dance`

`9. Check calibrated values.`
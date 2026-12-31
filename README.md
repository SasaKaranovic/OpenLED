# OpenLED - Smart Home LED Controller

<img src="assets/img1.png" height="400" />
<img src="assets/an_pir.png" height="400" />
<img src="assets/an_rf.png" height="400" />
<img src="assets/an_usb.png" height="400" />
<img src="assets/an_wled.png" height="400" />
<img src="assets/an_pwr.png" height="400" />
<img src="assets/an_led.png" height="400" />
<img src="assets/ha_distance.png" height="400" />
<br/>

OpenLED controller is a DIY solution for creating LED fixtures for your smart home and home automation.


Easily control many different types of LED light strips (addressable, RGB, WW+CW etc) and integrate with your Home Assistant.

## Features

- Control 5V addressable LED strip
- Control 12V 3-CH LED strip (RGB, WW/CW etc)
- Wireless communication (WiFi connection)
- Support for IR sensor (PIR sensor)
- Support for RF / mmWave sensor (UART connection for RF sensor)
- Works with single and/or dual power supply (12V and/or 5V)
- Works with ESPHome
- Supports OTA (ESPHome) and/or USB firmware upgrade
- Open-Source and Open-Hardware
- DIY friendly



## Hardware

- ESP32-C3 microcontroller Wi-Fi and Bluetooth 5 (LE) SoC
- 3-channel 12V LED strip driver → Can be used for common anode strips; RGB LED strip, Cool-white + Warm-white LED strip etc.
- 5V Addressable LED strip → Support common 5V (3-pin) addressable LED strips (ie WS2812)
- Infra-Red (PIR) sensor → Passive IR sensor for presence/motion detection
- Connector for RF/mmWave sensor → High accuracy/sensitivity RF/mmWave sensor for precise presence/occupancy/movement detection
- USB connector → Data and power (firmware loading, powering 5V strip)
- 12V and 5V power supply → 12V for 3channel LED strip, 5V for addressable LED strip
- Integrated DC-DC voltage regulator to power 5V LED strip from 12V power supply (if 5V power supply is not connected)



Out of the box the board is pre-configured to work with HomeAssistant using ESPHome integration. This should allow anyone to get up-an-running in minutes.



## Can I buy OpenLED controller?

Yes you can. It's available on the [web shop](https://shop.sasakaranovic.com/products/openled).
<br/><br/>


## What platforms are supported?

OpenLED is designed to work with ESPHome to allow for quick and easy integration into your Smart Home system.

But it is also a very hacker friendly solution, so you could treat it as a custom board for which you can write your own Arduino/ESP code.

Or you can use any other ESP32 smart home integrations.

You could also use it as a ESP32 development board with all the above mentioned hardware features.

<br/>

## Join the community

[![Sasa Karanovic Forum](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_forum.png) Join us on Forum](https://sklnk.com/forum)

[![Sasa Karanovic Discord Server](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_discord.png) Join us on Discord](https://sklnk.com/discord)

<br/>

## Where you can find more

[![Sasa Karanovic Website](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_homepage.png) Home Page](https://sasakaranovic.com)

[![Web Shop](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_shop.png) Web Shop](https://shop.sasakaranovic.com)

[![Project Documentation](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_docs.png) Documentation](https://docs.sasakaranovic.com)

[![Sasa Karanovic on YouTube](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_youtube.png) YouTube](https://youtube.com/@SasaKaranovic)

[![Sasa Karanovic on GitHub](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_github.png) GitHub](https://sklnk.com/github)

[![Sasa Karanovic on Instagram](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_instagram.png) Instagram](https://sklnk.com/instagram)

[![Sasa Karanovic on X](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_twitter.png) X](https://sklnk.com/twitter)

[![Support through GitHub Sponsorship](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_github.png) Support @ GitHub](https://sklnk.com/sponsor-github)

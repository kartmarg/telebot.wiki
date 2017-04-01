We are using the [Waveshare 10.1 HDMI Screen](http://www.waveshare.com/10.1inch-hdmi-lcd-b-with-case.htm) to provide our Raspberry Pi with a visual interface. Assembly/settings inscructions are in the [Waveshare webpage](http://www.waveshare.com/wiki/10.1inch_HDMI_LCD_(B)_(with_case)#Working_with_Raspberry_Pi).

# Quick setup
* Connect "touch" micro USB port on the screen to any USB port on the Raspberry Pi.
* Connect the power micro USB port on the screen to an external 5 V, 2.5 A, source.
* Connect HDMI port on the screen to HDMI port on the Raspberry Pi.
* In the Raspberry Pi "config.txt" file add the following lines:
`max_usb_current=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt 1280 800 60 6 0 0 0`
* Turn on the screen using the On/Off switch.
* Turn on the Raspberry Pi.
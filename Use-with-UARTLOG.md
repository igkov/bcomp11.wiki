# Hardware

* [UART Logger](http://uartlog.ru)

Simple connection (only Vcc, RX, TX, GND):

<img src="http://igorkov.org/images/canhacker-uartlog1.jpg">
<img src="http://igorkov.org/images/canhacker-uartlog2.jpg">

# File `tx.txt`

For use BCOMP11 with UART LOGGER, please check, that elog active in firmware. If using CANHACKER firmware, you need create configuration file `tx.txt` (it file UART LOGGER transmit in start). Body of this file:

<img src="http://igorkov.org/images/canhacker-init.png">

* [Configuration file for CANHACKER init](http://igorkov.org/lst/canhacker/tx.txt)

# Speed

Default CANHACKER speed is 115200bps, but also support 256000bps (UART LOGGER support this speed too).

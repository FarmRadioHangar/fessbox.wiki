## rPi2 (with no docker)

* Presenter -> Caller     = 0.900 ms
* Caller    -> Presenter  = 0.600 ms

***
## rPi3 (with no docker)

* Presenter -> Caller     = **0.500 ms** (winner)
* Caller    -> Presenter  =   0.650 ms

***
## rPi3 (with docker and containers)

* Presenter -> Caller     =  0.850 ms
* Caller    -> Presenter  = **0.400 ms** (winner)

***

Might be worth trying some of the tips from here to reduce latency even more: 
* http://wiki.linuxaudio.org/wiki/raspberrypi
* https://www.raspberrypi.org/forums/viewtopic.php?f=38&t=33462
* Compiling kernel for Realtime audio:
http://wiki.linuxaudio.org/wiki/system_configuration#build_your_own_real-time_kernel 
## Sound cards?

* https://www.amazon.com/Behringer-UCA202-Audio-Interface/dp/B000KW2YEI/ref=sr_1_fkmr0_1?s=musical-instruments&ie=UTF8&qid=1475862549&sr=1-1-fkmr0&keywords=xenyx+202+usb
* http://www.planetheadset.com/index.php
* http://lexiconpro.com/en-US/products/alpha
* https://www.element14.com/community/community/raspberry-pi/raspberry-pi-accessories/cirrus_logic_audio_card?ICID=wolfson-cirruslogic-section
* https://www.thomann.de/gb/behringer_u_phoria_um2.htm
* piStudio - really interesting: http://hackaday.com/2016/03/13/a-pi-powered-recording-studio/
* DAC Audio HAT for Pi3! https://www.amazon.co.uk/gp/product/B01HBC8CJ0/ref=ox_sc_act_title_1?ie=UTF8&psc=1&smid=AXQ3LZ3FVVUGH
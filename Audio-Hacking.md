stuff we are trying on the archlinux rPi3-dev (aka 192.168.1.6):

packages needed: pulseaudio 

HSP/HFP profiles
bluez5 removed support for the HSP/HFP profiles (telephony headset for TeamSpeak, Skype, etc.). You need to install PulseAudio (>= version 6) or another application that implements HSP/HFP itself.

https://www.freedesktop.org/wiki/Software/PulseAudio/Notes/6.0/
https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Bluetooth/
Useful: https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=87138&p=752712#p752712
https://www.raspberrypi.org/forums/viewtopic.php?t=68779
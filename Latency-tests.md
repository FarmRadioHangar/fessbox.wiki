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

Might be worth trying some of the tips from here to reduce latency even more: http://wiki.linuxaudio.org/wiki/raspberrypi
This project requires the PCA 9685 library and i2c enabled on your RPi

[Electromyography](https://www.mayoclinic.org/tests-procedures/emg/about/pac-20393913) (EMG) is the muscles response to electricall signals. EMG is often used to help diagnose muscular disorders and diseases affecting the connection between the nerve and the muscle, however it is also being increasingly used in prosthetics as it provides a more natural way of controlling a prosthetic arm and the technology is becoming more available. In this project I used two myoware EMG sensors to measure muscle activity. These sensors provide good enough results for a robotic arm to work and they are affordable.

**Commands:**
* `0` control servo on pin 0
* `1` control servo on pin 1
* `2` control servo on pin 2
* `3` control servo on pin 3
* `4` control servo on pin 4
* `5` control servo on pin 5
* `idle` returns arm to an idle position (NOTE: angles may need to be changed)
* `exit` closes program
* `angle` check the current angle of a servo
* `range` gives you the actuation range of the servo
* `help` gives you a list of commands
* `speed` move servo at a specific speed
* `led on` activate led
* `led off` deactivate led
* `lock` lock either servo 2 or 3 so they stay the same level when moved
* `unlock` unlocks servo from level
* `emg on` activate EMG controls for robotic arm (NOTE: calibration required before activating EMG)
* `calibrate` calibrate EMG sensors
* `measurements` displays currently recorded measurements from EMG sensors
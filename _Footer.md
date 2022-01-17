This project requires the PCA 9685 library and i2c enabled on your RPi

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
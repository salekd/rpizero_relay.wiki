I connected a 5V 2-channel relay switch to Raspberry Pi in the following way:
* pin 2 (5V) to VCC
* pin 6 (GND) to GND
* pin 12 (GPIO 18) to IN1

The pins on Raspberry Pi can be controlled through command line, check out the documentation here
http://www.raspberry-projects.com/pi/command-line/io-pins-command-line/io-pin-control-from-the-command-line

```
echo "18" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio18/direction
```

```
echo "1" > /sys/class/gpio/gpio18/value
echo "0" > /sys/class/gpio/gpio18/value
```

```
echo "18" > /sys/class/gpio/unexport
```
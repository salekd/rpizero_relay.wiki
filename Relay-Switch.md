### Wiring

I connected a 5V 2-channel relay switch to Raspberry Pi in the following way:
* pin 2 (5V) to VCC
* pin 6 (GND) to GND
* pin 12 (GPIO 18) to IN1

![](https://github.com/salekd/rpizero_relay/blob/master/relay.JPG)


***
### IO pin control from the command line

The pins on Raspberry Pi can be controlled through command line as explained here
http://www.raspberry-projects.com/pi/command-line/io-pins-command-line/io-pin-control-from-the-command-line

With the wiring above, GPIO 18 needs to be set for output.

```
echo "18" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio18/direction
```

The current pin status can be checked like this:

```
cat /sys/class/gpio/gpio18/value
```

The relay switch can be controlled like this:
* turn on ```echo "1" > /sys/class/gpio/gpio18/value```
* turn off ```echo "0" > /sys/class/gpio/gpio18/value```
* switch ```if [ `cat /sys/class/gpio/gpio18/value` -eq "0" ]; then echo "1" > /sys/class/gpio/gpio18/value; else echo "0" > /sys/class/gpio/gpio18/value; fi```

Release the pin in the end:

```
echo "18" > /sys/class/gpio/unexport
```


***
### Controlling the relay switch with a button

The relay switch can be also controlled with a physical button. To achieve this, connect pins 8 (GPIO 14) and 14 (GND) to a button. The wiring is shown below.

![](https://github.com/salekd/rpizero_relay/blob/master/button.JPG)

The button needs a handler code to trigger some action. The following links give useful information on this topic.
* Overview of the GPIO input methods: https://sourceforge.net/p/raspberry-gpio-python/wiki/Inputs/
* How to handle false hits (debouncing): https://www.raspberrypi.org/forums/viewtopic.php?t=134394
* Why it is not a good idea to implement an infinite loop: https://stackoverflow.com/questions/18157130/efficiency-of-infinite-loop-to-service-gpio

The handler code is in the `button.py` script in this repository.
Place the following line into `/etc/rc.local` to run the button handler automatically when Raspberry Pi boots.

```
/usr/bin/python /home/pi/rpizero_relay/button.py &
```
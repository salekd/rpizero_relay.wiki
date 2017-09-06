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
echo “18" > /sys/class/gpio/unexport
```
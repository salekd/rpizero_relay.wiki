**Cayenne** is the world's first drag-and-drop IoT project builder. With Cayenne, you can take full control of your project by creating a custom dashboard with drag-and-drop widgets to vizualize, manage, and control connected devices.



***
### Add Raspberry Pi to Cayenne

Go to https://cayenne.mydevices.com/cayenne/dashboard and click on Add new... &rightarrow; Device/Widget &rightarrow; Raspberry Pi

Run the following commands in order to avoid the error described here http://community.mydevices.com/t/build-for-python-3-4-2-failed-n/1540

```
sudo apt-get update
sudo apt-get -f upgrade
```

Run the installation script mentioned in the Cayenne web page (you will get a different script name). This will connect your Raspberry Pi to the dashboard.

```
wget https://cayenne.mydevices.com/dl/rpi_840ukp8a2s.sh
sudo bash rpi_840ukp8a2s.sh -v
```



***
### WebIOPi

**WebIOPi** is part of the installation, you should see the lines below.
WebIOPi is a Raspberry Pi IoT toolkit to control, debug, and use your Raspberry Pi's GPIO pins remotely.
http://webiopi.trouch.com/

```
WebIOPi successfully installed
* To start WebIOPi foreground    : sudo webiopi [-h] [-c config] [-l log] [-s script] [-d] [port]

* To start WebIOPi background    : sudo /etc/init.d/webiopi start
* To start WebIOPi at boot    : sudo update-rc.d webiopi defaults

* Look in /tmp/webiopi/examples for Python library usage examples
```

As of September 2017, WebIOPi, a component of the Cayenne Pi software, is not yet compatible with the 4.9 Linux Kernel. This means that you will not get the functionality to control GPIO pins remotely. This can be solved ither by downgrading to the older 4.4 version kernel, or by installing the following beta software update as explained here
http://community.mydevices.com/t/gpio-dashboard/2619/10

```
wget http://updates.mydevices.com/raspberry/rpi_testing.sh
sudo bash rpi_testing.sh -update
```

Run the script again with the invite code you obtained when adding a new Raspberry Pi to the Cayenne dashboard earlier.

```
sudo bash rpi_testing.sh -code 840ukp8a2s
```

You should be able to control the GPIO pins through the GPIO panel in the Cayenne dashboard now.
For example, set the mode for GPIO 18 to OUT and toggle between LOW and HIGH to control your relay switch.



***
### Add relay switch to the dashboard

In the dashboard click on Add new... &rightarrow; Device/Widget &rightarrow; Relay Switch and configure it in the following way:
* Select Device: Raspberry Pi
* Connectivity: Integrated GPIO
* Channel: number of the GPIO pin where the relay is connected

You should be able to control your relay switch through the new button in the overview panel in the Cayenne dashboard now.
### Configure audio

The following packages should be installed to support audio.

```
sudo apt-get install libasound2-dev libportaudio-dev python-pyaudio
```

Create ALSA configuration file ```/lib/modprobe.d/jasper.conf``` to support USB microphone.

```
# Load USB audio before the internal soundcard
options snd_usb_audio index=0
options snd_bcm2835 index=1

# Make sure the sound cards are ordered the correct way in ALSA
options snd slots=snd_usb_audio,snd_bcm2835
```

Restart and test that it the microphone works.

```
arecord temp.wav
```
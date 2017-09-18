**Jasper** is an open source platform for developing always-on, voice-controlled applications.

http://jasperproject.github.io/

Jasper is designed specifically for the Raspberry Pi Model B and requires an external USB microphone. The installation instructions below are based on the official installation guide. Let me make a few comments at the beginning:
* I installed the software on Raspberry Pi Zero.
* Instead of using an external USB stick as a swap memory, I reserved a space on the SD card for this.
* **You will need a lot of time. It took about two days to compile everything.**
* There are other possibilities for installing Jasper, e.g. using the installation script mentioned here may be more convenient. https://howchoo.com/g/yti5mmq0ntu/add-voice-controls-to-your-raspberry-pi-using-jasper



***
### Increase swap memory

Raspberry Pi Zero has insufficient memory for the software installation. As advised in https://github.com/jasperproject/jasper-client/issues/193 the swap memory size can be increased in `/etc/dphys-swapfile`

```
CONF_SWAPSIZE=2048
```

Make sure there is enough space for this available in `/var`

```
free -h
sudo dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
sudo mkswap /var/swap.img
sudo swapon /var/swap.img
free -h
```

After compilation, you may remove the swap memory.

```
sudo swapoff /var/swap.img
sudo rm /var/swap.img
```



***
### Install Jasper client

The instructions below are based on the official documentation here: http://jasperproject.github.io/documentation/installation/

Add the following lines to ```.bashrc```

```
export LD_LIBRARY_PATH="/usr/local/lib"
export PATH=$PATH:/usr/local/lib/
```

Obtain the Jasper client code from git and install Python libraries.

```
sudo apt-get install python-pip python-dev
sudo pip install --upgrade setuptools
```

```
git clone https://github.com/jasperproject/jasper-client.git
sudo pip install -r jasper-client/client/requirements.txt
```



***
### Install PocketSphinx

**PocketSphinx** is an open-source speech decoder by CMUSphinx https://cmusphinx.github.io/wiki/about/

It can perform recognition offline, i.e. you do not need an active internet connection to use it. It is the right thing to use if you are cautious with your personal data.

For more information on how the speech recognition works checkout these pages:
* https://cmusphinx.github.io/
* https://github.com/cmusphinx/pocketsphinx/wiki/Speech-recognition-basics

Pocketsphinx can be installed in the following way:

```
sudo apt-get update
sudo apt-get install pocketsphinx python-pocketsphinx
```

According to the official installation documentation, the following additional software packages are needed in order to use Pocketsphinx:
* CMUCLMTK https://cmusphinx.github.io/wiki/cmuclmtkdevelopment/
* MIT Language Modeling Toolkit https://github.com/mitlm/mitlm
* m2m-aligner https://github.com/letter-to-phoneme/m2m-aligner
* OpenFST http://www.openfst.org/twiki/bin/view/FST/WebHome
* Phonetisaurus https://github.com/AdolfVonKleist/Phonetisaurus



**Install CMUCLMTK:**

```
sudo apt-get install subversion autoconf libtool automake gfortran g++ bison --yes
```

```
svn co https://svn.code.sf.net/p/cmusphinx/code/trunk/cmuclmtk/
```

```
cd cmuclmtk/
./autogen.sh && make && sudo make install
cd ..
```


**Install Phonetisaurus, m2m-aligner and MITLM:**

```
wget http://distfiles.macports.org/openfst/openfst-1.3.4.tar.gz
wget https://github.com/mitlm/mitlm/releases/download/v0.4.1/mitlm_0.4.1.tar.gz
wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/m2m-aligner/m2m-aligner-1.2.tar.gz
wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/phonetisaurus/is2013-conversion.tgz
```

```
tar -xvf m2m-aligner-1.2.tar.gz
tar -xvf openfst-1.3.4.tar.gz
tar -xvf is2013-conversion.tgz
tar -xvf mitlm_0.4.1.tar.gz
```

```
cd openfst-1.3.4/
sudo ./configure --enable-compact-fsts --enable-const-fsts --enable-far --enable-lookahead-fsts --enable-pdt
sudo make install
cd ..
```

```
cd m2m-aligner-1.2/
sudo make
cd ..
```

```
cd mitlm-0.4.1/
sudo ./configure
sudo make install
cd ..
```

```
cd is2013-conversion/phonetisaurus/src
sudo make
cd
```

```
sudo cp ~/m2m-aligner-1.2/m2m-aligner /usr/local/bin/m2m-aligner
sudo cp ~/is2013-conversion/bin/phonetisaurus-g2p /usr/local/bin/phonetisaurus-g2p
```



**Build the Phonetisaurus FST model:**

```
wget https://www.dropbox.com/s/kfht75czdwucni1/g014b2b.tgz
tar -xvf g014b2b.tgz
```

```
sudo apt-get -t experimental install libfst-tools
```

```
cd g014b2b/
./compile-fst.sh
cd ..
```



***
### Profile configuration

Run the profile population module that will create configuration file `~/.jasper/profile.yml`

```
cd ~/jasper-client/client
python populate.py
```

Configure the Pocketsphinx STT (speech-to-text) engine by adding the following lines in the configuration file.

```
stt_engine: sphinx
pocketsphinx:
  fst_model: '/home/pi/g014b2b/g014b2b.fst'
  hmm_dir: '/usr/share/pocketsphinx/model/hmm/en_US/hub4wsj_sc_8k'
```

Add the following lines to configure the eSpeak TTS (text-to-speech) engine.

```
tts_engine: espeak-tts
espeak-tts:
  voice: 'default+m3'   # optional
  pitch_adjustment: 40  # optional
  words_per_minute: 160 # optional
```



***
### Install Dependencies for eSpeak TTS engine

**eSpeak** is a compact open-source speech synthesizer for many platforms
http://espeak.sourceforge.net/

Speech synthesis is done offline.

It can be installed in the following way:

```
sudo apt-get install espeak
```



***
### SD card back-up

After spending so much time installing the software, it is worth creating a back-up. Instructions can be found here https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card

On your Mac, find the location of the SD card:

```
diskutil list
```

Create a disk image (you can watch the progress with Ctrl+T):

```
sudo dd if=/dev/disk3 of=~/Desktop/SDCardBackup.dmg
```

Unmount the SD card:

```
diskutil unmountDisk /dev/disk3
```
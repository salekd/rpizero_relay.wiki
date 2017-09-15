### Increase swap memory

Increase the swap memory size in /etc/dphys-swapfile

```
CONF_SWAPSIZE=2048
```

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

The instructions below are based on the documentation here: http://jasperproject.github.io/documentation/installation/

Add the following lines to .bashrc

```
export LD_LIBRARY_PATH="/usr/local/lib"
export PATH=$PATH:/usr/local/lib/
```

```
sudo apt-get install python-pip python-dev
sudo pip install --upgrade setuptools
```

```
git clone https://github.com/jasperproject/jasper-client.git
sudo pip install -r jasper-client/client/requirements.txt
```



***
### Install Pocketsphinx

```
sudo apt-get update
sudo apt-get install pocketsphinx python-pocketsphinx
```



***
### Install CMUCLMTK

```
sudo apt-get install subversion autoconf libtool automake gfortran g++ --yes
```

```
svn co https://svn.code.sf.net/p/cmusphinx/code/trunk/cmuclmtk/
```

```
cd cmuclmtk/
./autogen.sh && make && sudo make install
cd ..
```


***
### Install Phonetisaurus, m2m-aligner and MITLM:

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



***
### Build the Phonetisaurus FST model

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
### Install dependencies for Julius STT engine

```
sudo apt-get update
sudo apt-get install build-essential zlib1g-dev flex libasound2-dev libesd0-dev libsndfile1-dev
```

```
wget http://sourceforge.jp/projects/julius/downloads/60273/julius-4.3.1.tar.gz
tar -xvf julius-4.3.1.tar.gz
```

```
cd ~/julius-4.3.1
./configure --enable-words-int
make
sudo make install
```

Download an acoustic model and a lexicon.

```
wget http://www.repository.voxforge1.org/downloads/SpeechCorpus/Trunk/Lexicon/VoxForge.tgz
wget http://www.repository.voxforge1.org/downloads/Main/Tags/Releases/0_1alpha-build541/Julius_AcousticModels_16kHz-16bit_MFCC_O_D_\(0_1alpha-build541\).tgz

tar -xvf Julius_AcousticModels_16kHz-16bit_MFCC_O_D_\(0_1alpha-build541\).tgz
tar -xvf VoxForge.tgz
```



***
### Install Dependencies for eSpeak TTS engine

```
sudo apt-get install espeak
```
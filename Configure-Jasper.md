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
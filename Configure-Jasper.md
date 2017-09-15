```
cd ~/jasper-client/client
python populate.py
```

The resulting profile will be stored in ~/.jasper/profile.yml.
Add the following lines in there to configure the Pocketsphinx STT engine.

```
stt_engine: sphinx
pocketsphinx:
  fst_model: '/home/pi/g014b2b/g014b2b.fst'
  hmm_dir: '/usr/share/pocketsphinx/model/hmm/en_US/hub4wsj_sc_8k'
```
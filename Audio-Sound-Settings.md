### Audio Sound Settings

`WIP`

#### Are you having Audio/Sound issues? 

Before posting an issue, please make sure that you check, collect and include the following info, in your issue post.
Also make sure to paste the results in *code markdown/up* using the triple back-tick (```) enclosure. 

```bash
uname -a
sudo lsb_release -a
dmesg |grep OF:   # only if you have a Raspberry Pi:

cat /proc/asound/modules
cat /proc/asound/cards
cat ~/.asoundrc

amixer
aplay -l && arecord -l 
```

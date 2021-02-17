uncomment the file /boot/crankshaft/gpio2kbd.cfg BRIGHTNESSUP
```bash
BRIGHTNESSUP    6
```
Then edit the file /boot/crankshaft/triggerhappy.conf

```bash
BRIGHTNESSUP 1 .../brightness.sh set 200
BRIGHTNESSUP 0 .../brightness.sh set 10
```
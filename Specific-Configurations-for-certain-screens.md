# Specific Configurations for certain screens

## Overview
The autodetection detects incorrect resolution

## Waveshare 7" Touchscreen 1024x600

### Configuration

* Add the following to config.txt
```bash
# Waveshare
hdmi_group=2
hdmi_mode=87
hdmi_cvt 1024 600 60 6 0 0 0
hdmi_drive=1
```

## 5 inch HDMI Capacitive Touch Screen Monitor - 800x480

[Amazon Product link](https://www.amazon.co.uk/gp/product/B07YCBWRQP)

### Configuration

* Add the following to config.txt
```bash
hdmi_group=2
hdmi_mode=87
hdmi_cvt 800 480 60 6 0 0 0
hdmi_drive=1
```

## 7 inch Offical RPI screen v1 on a RPI5

* Add the following to config.txt
```bash
dtoverlay=vc4-kms-dsi-7inch,sizex=400,invx,invy
```
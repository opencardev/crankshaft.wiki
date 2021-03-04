Supported:

- **Raspberry Pi 4**
- **Raspberry Pi 3 B** (recommended)
- Raspberry Pi 3A
- Raspberry Pi 2

If using a RPI Pi 3A, you need to edit config.txt to change the GPU_MEM to 128

Not Supported:

All single-core RPi's (`armv6`). 
They are too slow and `Qt5` is compiled with a min of RPi2.

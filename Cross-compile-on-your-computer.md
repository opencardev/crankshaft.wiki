First, use Linux :)

Clone this repository.

Edit the `make-crankshaft.sh` file, look for these lines:

    chroot ${TEMP_CHROOT_DIR} /bin/bash /root/customize-image-pi.sh
    #chroot ${TEMP_CHROOT_DIR} /bin/bash ## <-- here

Uncomment the second line.

Run it as `sudo`.

You will be dropped to the shell on your computer.

You'll not have to depend on your Raspberry Pi to compile the software anymore. Now you'll have 16GB RAM instead of 1GB. Enjoy.
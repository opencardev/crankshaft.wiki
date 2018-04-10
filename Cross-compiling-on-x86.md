**DO NOT USE THIS.** *I have just discovered that cross-compiling does result in some incorrect CPU feature detection. So before I figure out what's going on, please be careful with the directions provided on this wiki*.

First, use Linux :) I'm using Ubuntu artful. Fedora 27 should work too.

Clone this repository.

Edit the `make-crankshaft.sh` file, look for this line:

    IMAGE_FILE_CUSTOMIZED=crankshaft-${TODAY_EXT}.img

Change it to:

    IMAGE_FILE_CUSTOMIZED=crankshaft-dev.img

So it doesn't create a new image file every day.

Look for this line:

    #resize image
    dd if=/dev/zero bs=1M count=512 >> ${IMAGE_FILE_CUSTOMIZED}

Change it to:

    dd if=/dev/zero bs=1M count=8192 >> ${IMAGE_FILE_CUSTOMIZED}

So you have 8GB free for stuff to compile.

Then look for these lines:

    chroot ${TEMP_CHROOT_DIR} /bin/bash /root/customize-image-pi.sh
    #chroot ${TEMP_CHROOT_DIR} /bin/bash

Uncomment the second line so it reads:

    chroot ${TEMP_CHROOT_DIR} /bin/bash /root/customize-image-pi.sh
    chroot ${TEMP_CHROOT_DIR} /bin/bash

So the script will drop you into the shell after it does all of its magic.

Run the script as `sudo`.

You will be dropped to the root chrooted shell on the raspberry pi image. You can use `su pi` to switch to the user `pi`.

If you get out of the shell because you messed up something and want to do it from the beginning, remove the `crankshaft-dev.img` image file, and remember to *restart the computer*. I'm not kidding, there is something wrong with Ubuntu that makes it stick to the deleted file. I think Fedora doesn't have that problem.

You'll not have to depend on your Raspberry Pi to compile the software anymore. Now you'll have 16GB RAM instead of 1GB. Enjoy.
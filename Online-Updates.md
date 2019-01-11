**The support for online updates has started with alpha-1.**

Every full hour the system does a check for new updates if an online connection is available.
This can also be forced inside the settings menu: CS-Base -> System Updates -> check now.

If an update is found you get a notify on top left of mainscreen.

You can open the update dialog via the notify. The available update is shown as red colored button.

**This parts are currently updateable:**

**Openauto** -> will update and restart openauto for use without reboot.

**CSMT** -> will update and is directly useable.

**Udev** -> will update and is directly useable.

**System** -> This needs the CSSTORAGE to cache the update caused by it's size. If no CSSTORAGE is present the 
download will fail and you get again the notify for an update available.

**Updates via shell (ssh):**

The online update system is released via csmt. You can manually update, too.

1) csmt update openauto
2) csmt update udev
3) csmt update csmt
4) csmt update system

Csmt will check for available update and only update if newer version is available.

**_Note:_** The gui shows only partitial updates until a new image is available. If a new image is available you won't get the option to update only openauto etc.


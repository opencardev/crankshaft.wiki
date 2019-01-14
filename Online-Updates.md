With the release of the Alpha1 build, Crankshaft now automatically checks for updates, hourly, providing internet access is available.

# Updating via GUI

In addition the the automatic hourly checks, a manual update check can be triggered via the `Check Now` button within the Settings app on the CS Base tab.

Whether the result of an automatic hourly check or a manual check, if updates are available, a notification button will appear at the top left corner of the Crankshaft home screen. 

To begin updating, tap the update button and a dialog will appear with a table listing components of Crankshaft that support online updating, which currently includes:

- OpenAuto
- the Crankshaft Management Tool (CSMT)
- udev rules
- system ^

Each component with a new version available has a red button you can tap to update that component.

^ _Please note: A storage device (USB stick, USB attached HDD) labelled `CSSTORAGE`, with enough free capacity to store the system update file, must be attached to your Crankshaft system to update the system component._

# Updating via shell (SSH)

The online update system is released via `csmt`. You can manually update, too.

1) `csmt update openauto`
2) `csmt update udev`
3) `csmt update csmt`
4) `csmt update system`

Csmt will check for available update and only update if newer version is available.

**_Note:_** The gui shows only partitial updates until a new image is available. If a new image is available you won't get the option to update only openauto etc.


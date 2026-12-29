# CVB Surveillance add-ons

This Home Assistant add-on catalogue provides the experimental CVB Surveillance app. It requires a working MQTT service and a compatible Frigate event source.

Add this repository URL in the Home Assistant app store:

https://github.com/christianvonbromsen/cvb-surveillance-addons

The app supports amd64 and aarch64. Configure camera IDs for your installation after installation; notifications are disabled by default. MQTT credentials are supplied by Supervisor, not stored in this repository. Persistent state is stored in the app's `/data` volume.

Version 0.1.0a1 is an alpha release and has not yet been validated on the target Home Assistant OS host. Back up app data before updates and verify readiness after startup.

# SpareWatt

See when your solar panels make more than your house needs, and what that spare power could run.

SpareWatt is an app for iPhone and iPad. It gets its figures from **SpareWatt Hub**, a free program you install on a
Windows PC on your home network. The hub reads your solar inverter every 5 seconds and keeps the history.

The app isn't on the App Store yet. This page will link to it when it is.

## Download SpareWatt Hub

**[SpareWatt Hub 1.2.0 for Windows (x64)](https://github.com/thepuzzlepups/sparewatt/releases/tag/hub-v1.2.0)**

- `SpareWattHubSetup.exe`: the installer.
- `SpareWattHubSetup.exe.sha256`: its SHA-256 hash, to check the download.
- `INSTALL.md`: how to install, update and remove it.
- `THIRD-PARTY-NOTICES.txt`: licences of the software included.

The installer isn't code-signed, so Windows may warn you: click **More info**, then **Run anyway**.

## What you need

- A solar inverter that offers **SunSpec over Modbus TCP** on your home network. Many FIMER, ABB, Fronius, SolarEdge and
  SMA models can, though it often has to be turned on in the inverter's settings. So far SpareWatt has been tested with one
  inverter, made by FIMER/ABB. SpareWatt only reads from the inverter. It never changes its settings.
- A Windows PC (x64) that stays on, on the same network.
- An iPhone or iPad with iOS or iPadOS 26.1 or later.

You can try the app without any of this: choose **Try the Demo** when it opens.

## What's measured and what's estimated

Solar power is measured. If a grid meter is connected to the inverter, grid and house power are measured too. Without one,
SpareWatt estimates them from the typical house usage you set, and marks those figures with "≈".

## Help

- [Support](support.md)
- [Privacy policy](privacy-policy.md): SpareWatt collects nothing.
- [Release notes](CHANGELOG.md)

SpareWatt isn't affiliated with any inverter maker.

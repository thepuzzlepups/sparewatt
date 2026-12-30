# SpareWatt Privacy Policy

Last updated: 30 December 2026

SpareWatt is an app for iPhone and iPad that shows figures from your own solar inverter, through SpareWatt Hub, a program you
install on a Windows PC at home.

## What we collect

Nothing. SpareWatt has no accounts, no analytics, no advertising and no tracking. The developer receives no data from the app
or the hub.

## What stays on your devices

- **On your PC:** SpareWatt Hub keeps its settings, its log, and the history of what your inverter reports, such as power,
  energy, voltage and temperature. The inverter's serial number, if it reports one, can be shown in the app.
- **On your iPhone or iPad:** the app keeps your hub's address, the last reading, your appliance list, your typical house usage
  and your choices in Settings. If you set a token for the hub, it's kept in the device's Keychain.
- Deleting the app removes these from the device, though a token can stay in the Keychain. To clear it, empty the token field in
  Settings and tap Connect before you delete the app. Removing the hub leaves its history in `C:\ProgramData\SolarHub` until you
  delete that folder.

## Network connections

- The app connects only to the hub, over your home network. When you tap Find My Hub, it asks each address on your
  home network whether it's a hub. If the app has lost its hub's address, it does the same search by itself.
- The hub connects only to your inverter. The installer can look for the inverter on your home network, and, if you agree, gets
  Python through Microsoft's Windows Package Manager.
- Links to help and downloads open GitHub in your browser. GitHub's own privacy policy applies there.

Traffic between the app, the hub and the inverter isn't encrypted, so it's meant for a home network you trust.

## Notifications and Siri

Alerts are created on your device. No push server is involved. If you use Siri or Shortcuts with SpareWatt, Apple handles your
request under its own privacy policy.

## Children

SpareWatt doesn't collect information from anyone, including children.

## Changes

If this policy changes, the new version will be posted at this address with a new date.

## Contact

Open an issue at <https://github.com/thepuzzlepups/sparewatt/issues>. Issues are public, so please don't post personal details.

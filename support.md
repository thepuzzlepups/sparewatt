# SpareWatt support

## Getting started

1. Install [SpareWatt Hub](https://github.com/thepuzzlepups/sparewatt/releases/tag/hub-v1.2.0) on a Windows PC, in daylight, as
   its `INSTALL.md` explains.
2. Open SpareWatt on your iPhone or iPad, on the same Wi-Fi, and tap **Find My Hub**. Allow local network access when asked.
3. In **Settings**, set your **typical usage**. SpareWatt uses it to estimate the grid when the inverter has no grid meter.

No hub yet? Choose **Try the Demo**.

## Common problems

**The app can't find the hub.** Check that the phone is on your home Wi-Fi, not a guest network or mobile data, and that iPhone
Settings > Apps > SpareWatt > Local Network is on. Or enter the PC's address by hand.

**The hub can't find or read the inverter.** Try in daylight. Check that Modbus TCP is turned on in the inverter's settings and
set to SunSpec. Some inverters accept only one connection at a time, so another program reading it can get in the way.

**Sending or taking looks wrong.** Without a grid meter, those figures are estimates, marked "≈". Compare with your electricity
meter's display and adjust typical usage: usage = solar + what you're taking, or solar − what you're sending. Marking big
appliances as on also helps.

**Alerts arrive late.** Your iPhone does the checking in the background, only on your home network, and iOS decides when. That's
often 15 minutes or more apart. Don't swipe the app closed, because iOS then stops its background checks.

**A widget shows an old figure.** iOS limits how often widgets update. Tap the widget's refresh button.

**Changing how it looks.** Tap the paintbrush on Now, or go to Settings > Look, for the layout, colours, rounding and which cards show.

## Ask for help

Open an issue at <https://github.com/thepuzzlepups/sparewatt/issues>. Say which device, which inverter, and what happened. Issues
are public, so please don't post personal details, serial numbers or tokens.

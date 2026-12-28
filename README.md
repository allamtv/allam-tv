# TAJ IPTV 1.0.21

An IPTV player with an Arabic (RTL) interface: live channels, movies and series from an
Xtream Codes panel, with a programme guide, favourites, several saved accounts, resume where
you stopped, and a seek bar that moves in ten-second steps.

Developed by Mohamed Allam.

## What it needs
A subscription from an IPTV provider, and the three details that come with it:
the panel address (a host name or IP), the username, and the password.
Nothing is built into the app: no account, no provider and no test login are included.
Enter them once on the accounts screen and the app keeps them on the device.

## The files
| File | Platform | Version |
| --- | --- | --- |
| com.taj.iptv_1.0.21_all.ipk | LG webOS TVs | 1.0.21, package id com.taj.iptv |
| TAJ-IPTV-1.0.21-tizen.wgt | Samsung Tizen TVs | 1.0.21, Tizen 6.0 and newer (2021 to 2026 models) |
| TAJ-IPTV-1.0.21.apk | Android | 1.0.21, versionCode 1021, Android 5.0 and newer (minSdk 21, targetSdk 30) |

Each file's sha256 is in SHA256SUMS.txt.

## Installing
**LG webOS.** The .ipk is the package submitted to LG for store review. To put it on a TV outside
the store, the TV needs LG's developer mode, and the package is installed over the network with
LG's webOS CLI (ares-install).

**Samsung Tizen.** The .wgt is shipped unsigned on purpose: a Tizen TV only installs a package
signed for that specific TV, using its Unique Device ID (Settings > Support > Contact Samsung >
Unique Device ID). Sign your own copy with Tizen Studio's certificate manager, or with a tool such
as Apps2Samsung, then install it with the TV in developer mode (Apps > App Settings > 12345 >
Developer mode On > your PC's IP) over the network with sdb. A package signed for one TV will not
install on another.

**Android.** Install the APK on the device. Android will ask you to allow installation from this
source. It is signed with the project's own key, so a later version installs over it and keeps
your accounts.

## Known limits
- Live streams are played by the TV's own player: LG uses the webOS media element, Samsung uses
  AVPlay. A stream that the TV cannot decode (an unusual codec, for example) shows the app's error
  screen rather than playing.
- On a TV remote without a pointer, seeking is done with the left and right keys, ten seconds a
  press. The draggable bar and the two skip buttons need a pointer device.
- The panel password is stored on the device and sealed, but the sealing runs in the app itself,
  so it is obfuscation rather than encryption.

## Licence
The bundled Cairo font is licensed under the SIL Open Font License 1.1; the licence text is in
OFL.txt and travels with the font.

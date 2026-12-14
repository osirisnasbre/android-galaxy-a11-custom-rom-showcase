[Portfolio](https://github.com/osirisnasbre)  /  [Mobile Modding](https://github.com/users/osirisnasbre/projects/11)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Galaxy A11 — Custom ROM & System Customization

I built a Liquid Glass theme for a Samsung Galaxy A11 running a TrebleDroid build of LineageOS 21 (Android 14). My work covers the launcher, system UI and selected apps. The underlying ROM comes from the Android community.

## Designing for the phone in my hand

The reference device is a Galaxy A11 SM-A115M with a 720 × 1560 display. On the home screen, a gray wallpaper ties the lock screen to the launcher. A custom icon set sits above a dock with a search field. The same neutral colors carry through to the system controls, where the charging ring and volume indicators need to remain easy to read.

The interesting part was keeping controls usable when the phone rotated. A layout could look finished in portrait and still leave almost no room for a button in landscape.

## One theme across three layers

| Layer | Changes |
| --- | --- |
| Lawnchair | Custom icons, dock search and a gray wallpaper shared with the lock screen |
| System UI and utilities | Resource overlays, translucent controls and a separate charging ring app |
| Apps | Targeted styling for individual interfaces, including keyboard and focus adjustments |

## What testing on the A11 caught

**Music playback.** In landscape, the previous and next buttons had touch targets just 5 and 2 pixels wide. I expanded the player panel into the available space. On the next pass, the four controls each measured 63 pixels across, and the seek bar had 339 pixels of usable width.

**Gallery.** The details sheet initially opened only 112 pixels high in landscape. It showed the date and part of the time. Opening the sheet in its expanded state made room for the description. I checked that a swipe revealed the metadata and that closing the sheet returned to the photo.

**Accessibility.** A screen reader announced the dialer's delete key as “Back.” I changed the label to describe the action of deleting a digit. In the browser, I also adjusted the keyboard behavior so the cancel button remained reachable during an in-page search.

## Why I kept Roboto

I tried a static build of Inter. After switching back to Android’s original Roboto and restarting the device, the VLC and Firefox pages opened again in the Play Store. I kept Roboto in the final setup.

The configuration combines Iconify and Magisk with targeted Xposed modules managed through Vector. Installing the apps alone would leave parts of the theme inactive.

**Scope** · The private archive documents the theme and device settings. It excludes the ROM image, boot partitions and recovery images.

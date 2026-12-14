[Portfolio](https://github.com/osirisnasbre)  /  [Mobile Modding](https://github.com/users/osirisnasbre/projects/11)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Galaxy A11 — Custom ROM & System Customization

I built a Liquid Glass theme for a Samsung Galaxy A11 running a TrebleDroid build of LineageOS 21 (Android 14). My work covers the launcher, system UI and selected apps. The underlying ROM comes from the Android community.

## One theme across three layers

| Layer | Changes |
| --- | --- |
| Lawnchair | Custom icons, dock search and a gray wallpaper shared with the lock screen |
| Android SystemUI | Resource overlays, translucent controls and a charging ring |
| Apps | Targeted styling for individual interfaces, including keyboard and focus adjustments |

## Why I kept Roboto

I tried a static build of Inter. After switching back to Android’s original Roboto and restarting the device, the VLC and Firefox pages opened again in the Play Store. I kept Roboto in the final setup.

The configuration combines Iconify and Magisk with targeted Xposed modules managed through Vector. Installing the apps alone would leave parts of the theme inactive.

**Scope** · The private archive documents the theme and device settings. It excludes the ROM image, boot partitions and recovery images.

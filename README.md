[Portfolio](https://github.com/osirisnasbre)  /  [Mobile Modding](https://github.com/users/osirisnasbre/projects/11)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Galaxy A11 — Custom ROM & System Customization

The previous and next buttons in the music player looked like two familiar arrows. When I measured their touch targets with the phone on its side, one was **5 pixels wide** and the other was **2 pixels wide**. That finding changed how I evaluated the theme. A screenshot could show me that the controls belonged together visually. To find out whether I could actually use them, I had to play a track and try to change it.

I built this Liquid Glass customization on a Samsung Galaxy A11 SM-A115M running a TrebleDroid build of LineageOS 21 based on Android 14. The ROM comes from the Android community. My work covers the launcher, resource overlays, system controls, individual apps and the testing needed to make those pieces work together on this particular phone.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Galaxy A11</td>
<td width="33%" valign="top"><strong>Focus</strong><br>System UI and media controls</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Landscape usability</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Languages and tools](#languages-and-tools)
1. [From the lock screen to the first app](#from-the-lock-screen-to-the-first-app)
1. [Making the music player usable in landscape](#making-the-music-player-usable-in-landscape)
1. [Deciding what should open expanded](#deciding-what-should-open-expanded)
1. [When the keyboard takes over](#when-the-keyboard-takes-over)
1. [Following a text selection across windows](#following-a-text-selection-across-windows)
1. [Checking color and typography on the device](#checking-color-and-typography-on-the-device)
1. [Measuring how the controls move](#measuring-how-the-controls-move)
1. [Separating visual checks from accessibility checks](#separating-visual-checks-from-accessibility-checks)
1. [Testing the boundaries of a camera screen](#testing-the-boundaries-of-a-camera-screen)
1. [What the audit covers](#what-the-audit-covers)

</details>

## Languages and tools

| Area | Technology | Role in this project |
| --- | --- | --- |
| Interface behavior | Java and Xposed | Hooks adjust layouts and controls when Android or a supported app creates a view. |
| Theme resources | XML and Android resource tools | App filters map launchable activities to themed icons. Android manifests describe each package. |
| Build and signing | Shell, javac, AAPT2, zipalign and apksigner | The build scripts compile Java and Android resources, align the APK and sign it. |
| Typography tests | Python and fontTools | A preparation script creates static Inter weights for comparison with Roboto while preserving the other font families and fallbacks. |

## From the lock screen to the first app

I tested both the blue wallpaper shown here and a neutral gray background across the lock screen and home screen. Unlocking the phone keeps the background familiar as the clock and shortcuts give way to app icons. In Lawnchair, a custom icon set sits above a dock with a search field. The system typeface keeps the labels familiar even when an app's artwork changes.

<p align="center">
  <img src="previews/home.png" width="29%" alt="Galaxy A11 home screen with glass icons and search dock">
  <img src="previews/volume.png" width="29%" alt="Android volume slider over the same home screen">
</p>

*The launcher with the volume panel closed and open.*

That approach covers the first few seconds of using the phone. Opening an app changes who draws the interface. The launcher has no control over the sheet that displays a photo's metadata, the keyboard that covers part of a browser or the Android volume panel that appears over both. I treated each of those transitions as a separate place to check the design.

| Surface | Implementation | What I checked |
| --- | --- | --- |
| Home screen | Lawnchair preferences and icon resources | Icon recognition, labels and dock placement |
| System controls | Resource overlays and SystemUI adjustments | Legibility, expansion and access to sliders |
| Charging indicator | Separate charging ring app | How the indicator sits alongside the rest of the design |
| App screens | Targeted interface changes | Touch targets, focus, navigation and rotation |

The setup uses Iconify, Magisk and targeted Xposed modules managed through Vector. An installed package tells only part of the story. The active overlays and the processes selected for each module determine where the changes appear. That is why the configuration record matters alongside the artwork and compiled packages.

| Lock screen in landscape | Clock app in timer mode |
| --- | --- |
| ![Landscape lock screen with clock and corner shortcuts](previews/lock.webp) | ![Landscape timer with time on the left and keypad on the right](previews/timer.webp) |

## Making the music player usable in landscape

The display measures 720 × 1560 pixels in portrait. Rotating it gives the player substantially more horizontal room but leaves only 720 pixels of height for the entire screen. The original landscape arrangement squeezed the playback area so severely that the seek bar and shuffle and repeat controls also suffered.

I expanded the player panel into the available space and repeated the measurement on the device. The four controls now measured **63 pixels across each**, and the seek bar had **339 pixels of usable width**. Those measurements describe the retest on this screen. They are a useful reference for detecting a regression if a later layout change shrinks the controls again.

<img src="previews/landscape-player.webp" width="430" alt="Landscape player before and after expanding the panel. The lower view exposes the seek bar and playback controls.">

*The same player before the layout change (top) and after it (bottom).*

```mermaid
xychart-beta
    title "Landscape touch target width"
    x-axis ["Previous before", "Previous after", "Next before", "Next after"]
    y-axis "Pixels" 0 --> 70
    bar [5, 63, 2, 63]
```

For the playback check, I used a temporary track and followed it from the library to the mini player and then to the full player. I checked playback and pause in both orientations. This sequence matters because someone who starts music from a list can encounter several versions of the same controls before reaching the screen where the problem first appeared.

## Deciding what should open expanded

The Gallery app had a different failure on the same display. In landscape, the photo details sheet initially opened just 112 pixels high. It exposed the date and part of the time. The information was present, but the initial view gave little indication of how much more was available.

I changed the landscape sheet to open in its expanded state. Then I followed the interaction through to the end. The description was visible, a swipe revealed the remaining metadata, and dismissing the sheet returned me to the photo. Checking the return path caught a part of the experience that a comparison of the two sheet heights would have missed.

The system control panel needed a different solution. A duplicated clock and date occupied part of the header, and opening the extra volume controls hid brightness and volume. I removed the duplicate header overlay and arranged the four additional volume controls in a single row in landscape. I then opened, expanded and collapsed the panel in both orientations. The goal was to keep the controls people reach for first available while they adjust another setting.

## When the keyboard takes over

In the browser, the problem appeared only after focusing the in-page search field. In landscape, the keyboard entered its full-screen editing mode and intercepted the action intended for the search cancel button. Adjusting the color or size of the button would have left the keyboard in control.

I disabled full-screen editing for that field and repeated the search. The cancel button could close the search again while the phone remained in landscape. The scope of the change matters here. A field used for a quick search needs a short route back to the page, while a longer writing task may benefit from the extra editing space.

The dialer exposed a related issue through its accessibility label. The key that erased a digit had the accessible name “Back.” Someone relying on spoken feedback could reasonably expect to leave the screen. I changed the label to describe deleting a digit and repeated the deletion in portrait and landscape.

## Following a text selection across windows

A second keyboard test started in Messages. I entered sample text in the recipient field of a new message without selecting a real contact. I rotated to landscape, checked that the text and keyboard remained visible and rotated back to portrait. That established that the field could survive the change in layout.

The more revealing part came next. I selected all the text, pulled down the system controls, dismissed them and typed a replacement. If the field had simply regained focus with the cursor at the end, both words would have appeared together. The field contained only the replacement. That gave me evidence that the selection itself survived the interruption. I cleared the field without sending a message.

I used the same sequence to check the finish on the keyboard. I sampled the lower central area in portrait, landscape and portrait again. All three samples stayed within the chromaticity threshold used for the test. This tells me about that part of the keyboard in those states. A suggestion strip, a popup over a key or a different input mode would need its own check.

### Returning to the right place

A theme can cause trouble after a window comes back into view, particularly when a view is rebuilt or an app keeps a process alive. I recorded what the user had been doing just before leaving each app and looked for the same state on return.

In Settings, I entered a search and returned through the recent apps screen to see whether the query survived. In the browser, I opened its settings, scrolled down and checked the list position after switching away. Messages returned to the archived conversation list. Calculator returned to its history, where closing the history view exposed the display menu again.

AudioFX gave me another useful case. With its output selector open, a gesture from the edge should close the selector and leave the rest of the app in place. I checked the gesture after reloading the process. The result gave me a way to distinguish a normal dismissal from accidentally backing out of the whole screen.

## Checking color and typography on the device

AudioFX still showed a blue cast after other surfaces had moved to neutral gray. I changed the shared background asset itself and reloaded the app process. Sampling the affected area again showed a monochrome result in both orientations. Reloading the process helped distinguish the image already on screen from the resource the updated app would load.

I also tried a static build of Inter. After restoring Android's original Roboto and restarting the phone, I could open the VLC and Firefox listings in the Play Store again. Because the font change and restart happened together, that observation alone cannot isolate the cause. I kept Roboto in the final configuration and recorded the two listings as concrete checks for any future typography change.

![White status icons on a dark background in Music and on a lighter background in Settings](previews/status-bar.webp)

*Status bar comparison on the Galaxy A11. The same white icons are harder to read against the lighter surface.*

### Choosing where the original colors should survive

The icon pack originally styled the Play Store along with the system apps. I removed the Play Store and Google Search entries from the pack and checked the launcher again. The Play Store returned to its colored icon. Phone, Messages, Contacts, Browser and Camera kept their glass artwork. This made it possible to change the treatment of specific apps without asking the user to replace each icon manually.

For an image inside a notification, my question was almost the reverse. Could I remove the color while keeping two areas of an image distinguishable? I generated a local test notification with a blue region and an orange region, opened its image and measured a crop. None of the 115,940 pixels in that sample exceeded the chromaticity threshold. The two regions still produced different luminance readings, 105 and 169 on the scale used in the test.

Those readings show that this pair of colors remained distinguishable by brightness after the transformation. They cannot tell me how a chart would look if two series started with almost equal luminance. The distinction is particularly important for notification previews where a color may carry meaning.

## Measuring how the controls move

The phone has a 60 Hz display. At that refresh rate, successive refreshes are about 16.7 milliseconds apart. A transition can have a clean first frame and a clean last frame yet appear uneven as the user drags a control. I wanted to measure the work between those two states.

I kept the device's existing animation scale of 0.75 for the timing runs. In the initial comparison, I opened and closed the same control four times per series and collected Android frame statistics. I recorded video separately so capture overhead would stay out of those measurements. The figures cover the app and its rendering path together. They cannot isolate the cost of one line of theme code.

The results helped me choose where to spend time. The camera's Pro mode missed deadlines on roughly 2.4 to 3.4 percent of frames in three runs. The volume drawer missed them on roughly a third. Grouped notifications were slower again. I concentrated on the last two because they sit on top of other applications and users can encounter them many times during a session.

### Keeping the volume slider current

A trace of the volume drawer showed rendering waits across 158 drawing passes. During the height animation, layout work could trigger audio queries even when the volume had stayed constant. I moved the slider update to the change signal from the system. I also skipped repeat layout work when two successive height calculations resolved to the same screen pixel.

Removing an update path introduces a practical risk. A slider can look responsive when dragged but show an outdated value when another app changes the sound. I used a separate test app to change the media volume while the panel was already open. The slider followed the external change and followed it back when I restored the original value. I also checked that the brightness control still responded to touch.

The median share of late frames moved from **31.82% to 30.19%**. The 95th percentile of frame duration stayed in the same 81 to 85 millisecond range. The change reduced some repeated work and preserved the control behavior. A user could still encounter the longer stalls, so I kept the timing result alongside the functional check.

### Making the notification comparison repeatable

My first attempt at improving grouped notifications changed which parts of a card received filtering. The slow end of the frame distribution remained near 85 milliseconds. The group also moved between runs, making the comparison difficult to interpret. I restored the previous finish and prepared a more tightly controlled test.

I arranged three synthetic notifications so all three cards would be visible when expanded. I found a region of the expand control that stayed in the same place with the group open or closed. That allowed me to repeat taps at one coordinate. I collected three baseline runs, then reused the border gradient and avoided redundant redraws while the group's opacity changed. I repeated the three runs using the same target.

| Group animation | Baseline | Revised drawing |
| --- | ---: | ---: |
| Late frames in run one | 68 of 129 | 54 of 139 |
| Late frames in run two | 70 of 129 | 57 of 137 |
| Late frames in run three | 72 of 128 | 61 of 135 |
| Median share of late frames | 54.26% | 41.61% |
| 95th percentile of frame duration | 81–85 ms | 81 ms |

The median fell by **12.65 percentage points**. I compared the same crop of the expanded and collapsed states before and after the change. The pixels matched in both comparisons. That gave me a useful combination of evidence. The endpoints looked the same in the area I measured, and fewer frames missed their deadline during the transition. A median above 40 percent still leaves a visible performance issue.

I finished by checking the actions inside the group. With all three notices visible, I expanded the first one, checked its action label and collapsed it again. After closing the group I checked that its count was visible in the interface hierarchy. I removed the temporary notification package once the test was complete.

## Separating visual checks from accessibility checks

For the dialer, I inspected the accessible name through Android's view hierarchy and repeated the deletion of a single digit in both orientations. I also checked that the Gallery back button returned to the album and that the recorder's shortcuts led to the corresponding screens. A useful label and a working action are separate requirements.

This part of the audit did not include a full spoken walkthrough with TalkBack. The hierarchy can reveal a misleading label and give me a way to check the correction. It cannot establish how a complete sequence sounds, whether every focus transition feels natural or how comfortable the controls are for someone using a screen reader every day.

## Testing the boundaries of a camera screen

The camera provided a useful check on how I reported device behavior. Requesting landscape at the Android level did not make the camera viewfinder switch to a landscape layout. It kept its portrait dimensions. For this app, the useful comparison was between modes on the same screen, with a record of which controls were still available at each step.

I began in Photo, switched to the front camera, returned to the rear one and selected Video. I looked for the shutter and the camera switch after changing modes. The Pro mode control had an 84 × 84 pixel touch target across the modes checked. In Pro mode, I scrolled through the option strip to reach Settings and opened it. Reaching a control at the end of a scrolling strip tests both its placement and the gesture needed to expose it.

The preview introduced a decision that does not appear on the viewfinder. I checked that both confirmation and cancellation were visible, then canceled the capture. This exercise covered the route through the interface up to the point where someone chooses whether to keep a file. I did not confirm the file or record a video during that check.

That distinction also affects how I would repeat the test after an update. If a control disappeared when switching cameras, I would begin with the mode transition. If it appeared but could no longer be reached after scrolling, I would look at the option strip and touch handling. A single screenshot of the initial viewfinder would provide little evidence for either question.

## What the audit covers

I used the physical phone in dark mode and checked more than the first screen of each app. In Contacts I compared a search with a match against one with no results. In Files I opened a populated downloads list and a picker with no matching files. In Calculator I checked the division-by-zero state. These small cases expose text, actions and empty areas that a typical populated screen can hide.

I also recorded when an app chose its own orientation. The camera viewfinder stayed in portrait after the system rotated, and parts of the calendar editor returned to portrait. Recording those exceptions keeps the coverage accurate. The audit did not exercise live phone calls, outgoing SMS, emergency services or a complete device restoration.

The private archive preserves the theme, selected settings and notes from those checks. It excludes the ROM image, boot partitions and recovery images. The most useful outcome is a record of how this specific setup behaved, including the situations worth repeating when an app or system component changes.

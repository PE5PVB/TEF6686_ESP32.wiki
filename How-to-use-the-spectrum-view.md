The spectrum view shows a sweep of the current band on the main screen, one measurement per pixel column. It replaces the S-meter and the modulation meter while it is open; the frequency, the bandwidth badge and the RDS fields stay in place. Below the plot a measurement strip shows the range of the sweep, the signal level on the tuned frequency and the quality values. This function is introduced in firmware version v2.20.14.

The spectrum view is based on the spectrum display written by MCelliotG for the Deepelec DP-666.

## Opening and closing
Press **BW + MODE** together on the main screen. The sweep starts at once, while you still hold the keys. Press **MODE** to return to the normal screen.

The view does not open while the screen is off, while the menu, the advanced RDS screen, the AF screen, the RDS statistics, the frequency input or the memory store function is active, on the air band, and during a scan from XDR-GTK.

## The plot
The band runs from left to right between the two frequencies printed at the ends of the measurement strip. The scale on the left is in the unit chosen in the display settings. The sweep measures through the narrowest filter, 56 kHz on FM and 3 kHz on AM, so a strong station does not spill into the neighbouring columns; the bandwidth you had chosen comes back when the sweep ends. The colour runs from blue for a weak signal through green and yellow to red for a strong one, the same in every theme. A white column marks the tuned frequency.

The sweep steps through the band with the resolution of the zoom level: 100 kHz over the whole FM band, 50 kHz on OIRT, 9 or 10 kHz on LW and MW and 5 kHz on shortwave, where the sweep covers the current metre band. Zooming in narrows the window around the tuned frequency and refines the step down to 10 kHz on FM and 1 kHz on the AM bands. Audio is muted while a sweep runs.

## Controls
| Control | Function |
|---|---|
| **BW** short | Sweep again |
| **BW** long | Continuous sweeping on or off. A dot at the right end of the measurement strip shows it is on |
| **Rotary** turn | Tune, with the step size of the main screen |
| **Rotary** short | Next zoom level (whole band, then three narrower windows) |
| **Rotary** long | Peak hold on or off. The highest level of every column stays as a line; a marker at the left of the strip shows it is on |
| **BAND** short | Next band. On shortwave it opens the metre band grid instead: fifteen tiles from 160 m to 11 m, turn or press **BAND** to move, press the rotary or tap a tile to go there, **MODE** to leave it |
| **BAND** long | Auto scale off or on. It is on when the view opens: the weakest reading of the sweep sits at the bottom of the plot and the strongest at the top, with at least 10 dB between them, and the scale labels are in the active colour. Off, the scale is fixed from 0 to 80 dBuV. During a sweep a change applies when the sweep ends |
| **MODE** | Close the spectrum view |

On the touch models:

| Touch | Function |
|---|---|
| Tap on the plot | Tune to that frequency |
| Tap on the frequency | Next band, or the metre band grid on shortwave |
| Hold the frequency | Sweep again |
| Tap on the measurement strip | Show the PTY instead of the quality values, and back |
| Tap on the bandwidth badge | Open the bandwidth selector |
| Tap on the top bar | Close the spectrum view |

## With the FM DX scanner
When a DX scan starts on FM or OIRT, the spectrum view opens by itself with one sweep of the band. From then on the scan fills the plot with its own readings while it steps through the band. Marks at the bottom of a column show what the scan found there:

* grey: a memory channel in the scan range
* yellow: a signal above the scan sensitivity
* green: a correct PI code

During the scan the controls change a little:

| Control | Function |
|---|---|
| **MODE** | Hide the plot; the scan goes on. **BW + MODE** brings it back as it was |
| **BW** long | Stop the scan and keep the plot |
| **Rotary** short | Next zoom level: an empty window around the scan position that the scan fills in |
| **Rotary** turn or tap on the plot | Stop the scan and tune |
| **BW** short, **BAND** | No function during the scan |

See [How to use the FM DX scanner](How-to-use-the-FM-DX-scanner) for the scan settings.

# Main Settings
## Model Selector
**Options:** _Base, Portable, Portable Touch_
Select the appropriate radio type. The **Base** model is mainly for DIY setups. If your radio has a touchscreen, choose **Portable Touch**, and ensure you calibrate it before use.

## Stop Screen Wake on Tune
**Options:** _On/Off_
When enabled, the screensaver will remain active while tuning.

## Auto Power Off
**Options:** _Off/15/30/60/90 minutes_
Automatically puts the radio chip, display, and microcontroller into standby after a set period of inactivity.

## Use Squelch
**Options:** _On/Off/Auto_
If your radio has a dedicated squelch dial, enable this function. Set to **Auto** for automatic squelch control.

## FM AGC
**Range:** _84-92 dBµV_
Defines the automatic gain control threshold for FM reception.

## AM AGC
**Range:** _94-102 dBµV_
Defines the automatic gain control threshold for AM reception.

## Select FM Band
**Options:** _None/FM/OIRT_
Choose the FM bands available via the band button.

## Select AM Band
**Options:** _None/LW/MW/SW_
Choose the AM bands available via the band button.

## 5-Second Band Button Press
**Options:** _Disabled/Power Off/Screen Off_
Define the action triggered when holding the band button for over 5 seconds.

## Dynamic SPI Speed
**Options:** _Default/10-60 MHz/Auto_
Adjusts display communication speed to prevent display-related distortions. **Auto** is recommended.

---

# Audio Settings
## Set Volume
**Range:** _-10 to +10 dB_
Defines the default volume level. For DIY radios without a volume knob, adjust as needed. Portable devices should be left at **0 dB**.

## Beep at Band Edge
**Options:** _On/Off_
Enables a beep notification when reaching the band edge or adding a log entry.

## Audio Output
**Options:** _Stereo/MPX_
Enables MPX output for RDS and stereo analysis. **Left channel:** Mono, **Right channel:** Full MPX.

## Stereo Separation Threshold
**Range:** _Off/30-60 dBµV_
Adjusts signal level for reducing stereo separation, improving reception on TEF6686/6688 models.

## High-Cut Corner Frequency
**Range:** _1500-7000 Hz_
Defines the frequency at which high tones are reduced when the threshold is triggered.

## Set High-Cut Threshold
**Range:** _Off/30-60 dBµV_
Defines when high-frequency reduction should activate based on signal level.

## FM Deemphasis
**Options:** _Off/50/75 µS_
Configures FM deemphasis. **75 µS** for America, **50 µS** for other regions.

---

# Display Settings
## Language
**Options:** _Multiple language selections_
Set the menu language.

## Display Brightness
**Range:** _1-100%_
Adjust screen brightness.

## Modulation Meter
**Options:** _On/Off_
Disable to reduce display-related interference on weak signals.

## Screensaver
**Options:** _Off/3-60 Sec_
Define the inactivity time before the screensaver activates.

## Screensaver Options
**Options:** _1-50% Brightness/Screen Off_
Set display behavior when the screensaver activates.

## Battery Options
**Options:** _Off/Show Percentage/Voltage_
Choose how to display battery status.

## Signal Meter Unit
**Options:** _dBµV/dBm/dBf_
Select the unit for signal measurement.

## Show Clock
**Options:** _On/Off_
Displays the clock when available.

## Theme & Font
Customize the display's theme and font style. The theme list ends with the [theme editor](How-to-use-the-theme-editor), where you make up to three themes of your own.

---

# RDS Settings
## Show RDS Errors
**Options:** _Off/Small/Large_
Defines error threshold for RDS parsing.

## Region
**Options:** _Europe/Canada/USA/USA DB_
Adjusts RDS behavior and displays call signs in the USA/Canada.

## Show Underscore in RDS
**Options:** _On/Off/PS Only_
Replaces spaces with underscores in PS and RT texts.

## RDS Filter
**Options:** _On/Off_
Enables a buffer filter for RDS decoding.

## Show PI Errors
**Options:** _On/Off_
Displays PI code errors for weak signals.

## Use AF
**Options:** _Off/On/Reg_
Enables automatic frequency switching for better reception.

## Auto Sort AF
**Options:** _On/Off_
Automatically arranges the AF list by frequency.

## Show raw RT
**Options:** _On/Off_
Off keeps the previous radiotext on screen until the new one has been received completely. On shows the radiotext and the long PS as they come in: the text builds up segment by segment, is not cut at the end marker and the control codes are shown RDS Spy style as <0D>, <00>, <0A> and so on in a different colour. The logbook, the UDP output and the web interface keep using the clean text.

## Fast PS
**Options:** _Off/Initial/Always_
Shows the PS without waiting for a second identical run. Initial does so only for the first PS after tuning, Always for every change.

## Show long PS
**Options:** _Off/On/PS + LPS_
Shows the long PS (RDS group 15A) in place of the eight character PS when the station sends one. Longer names scroll. PS + LPS scrolls the PS and the long PS together, separated by a vertical bar.

---

# FM & AM Settings
## Set Converter Offset
**Range:** _0-2400 MHz_
Only necessary if using an external RF converter.

## Set FM Band Edges
**Low:** _65-107.9 MHz_
**High:** _66-108 MHz_
Defines FM band limits.

## Set Level Offset
**Range:** _-25 to +15 dB_
Adjusts RF level offset to compensate for signal loss or gain.

## Softmute (FM & AM)
**Options:** _On/Off_
Reduces volume when static is detected.

## Noise Blanker (FM & AM)
**Range:** _Off/50-150%_
Reduces noise interference.

## AM Antenna gain
**Range:** _Off/36dB_
Set antennagain of an active SW antenna. This will prevent overloads.

## Scan Sensitivity
**Range:** _1-30_
Adjusts sensitivity for auto-tuning.

## MW Default Step Size
**Options:** _9/10 kHz_
Defines tuning step size for medium wave.

---

# Connectivity & Clock
## USB Mode
**Options:** _XDRGTK/RDS Spy_
Selects USB mode with preset baud rates.

## Wi-Fi
**Options:** _On/Off_
Enables Wi-Fi connection.

## Configure Wi-Fi
Follow setup instructions to connect to a network. Supports **2.4 GHz only**.

## NTP Time Offset & DST
Adjusts clock settings based on GMT and daylight saving time.

## PI Locked CT Sync
Locks RDS clock time to the received PI code for accuracy.

---

# FM DX & Auto Memory
## DX Scanning
Starts an FM DX scan.

## Memory Channel Scanning
**Range:** _1-99_
Select memory channels for DX scanning.

## Auto Memory Function
Stores channels based on signal strength and RDS availability.

## Prevent Double PI
Avoids storing multiple signals from the same station.

---

# About Software
Displays credits for the developers and contributors.


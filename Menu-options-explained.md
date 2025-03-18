# Main Settings
### Model selector
**_Base, Portable, Portable Touch_**  
Select the right radio type. Base is mostly used for DIY models. If your radio has a touchscreen, choose Portable Touch. Don't forget to calibrate the touch screen before it can be used. 

### Stop screen wake on tune
_On/Off_  
When set to ON the screensaver won't be de-activated while tuning.

### Auto Power off
_Off/15/30/60/90 minutes_  
Automatically put radiochip, display and microcontroller to stand-by after not pressing any button for x minutes.

### Use Squelch
_On/Off/Auto_  
When your radio is equiped with a seperate squelch dial, you can switch this function ON. If you want to have an auto squelch, set the value to AUTO.

### FM AGC
_84-92 dBµV_  
Set the threshold point for AGC on FM reception

### AM AGC
_94-102 dBµV_  
Set the threshold point for AGC on AM reception

### Select FM band
_NONE/FM/OIRT_  
Set the FM bands which can be selected with the band button.

### Select AM band
_NONE/LW/MW/SW_  
Set the AM bands which can be selected with the band button.

### 5 sec. bandbutton press
_Disabled/Power off/Screen off_  
Set the action when holding the bandbutton >5 seconds.

### Dynamic SPI speed
_Default/10/20/30/40/50/60/Auto MHz_  
Here you can change the communication speed with the display, can be useful if a distortion caused by the data to the display occurs. Advice to use the Auto setting.

# Audio Settings
### Set volume
_-10 - +10 dB_  
This will allow you to set the default volume level. Useful for DIY radios without volume knob. On portable devices, leave it at 0dB

### Beep at band edge
_Off/On_  
When switched ON, you will here a beep when band edge is reached. You will also hear a beep when the edge of a shortwave band is reached.
Also when adding a log to the logbook a short beep is sounded as confirmation.

### Audio output
_Stereo/MPX_  
The radio is capable of having full MPX output on the audio jack. Useful for analyzing stereo and RDS signals. Note, that the left channel is mono and only the right channel is full MPX. For normal use, leave it on STEREO.

### Stereo seperation threshold
_Off/30-60 dBµV_  
Set the signallevel where to reduce stereo seperation. Can be usefull to reduce noise in stereo reception on TEF6686/6688 models.

### High cut corner frequency
_1500 - 7000 Hz_  
When High cut threshold is triggered a soft reduction of high tones will be applied. You can set the corner frequency here.

### Set High cut threshold
_Off/30-60 dBµV_  
Here you can set the threshold for the soft reduction of high tones. It will be activated if the signal level drops below the set value.

### FM Deemphasis
_Off/50/75 µS_  
Set the FM deemphasis on FM reception. Use 75 for America, use 50 for rest of the world.

# Display settings
### Language
_English/Dutch/Polish/Croatian/Greek/Romanian/German/Czech/Hungarian/French/Bulgarian/Russian/Ukranian/Italian/Chinese/Norwegian/Spanish/Portuguese/Serbian/Finnish/Danish_  
Here you can select the menu language.

### Display brightness
_1-100%_  
Set the preferred display brightness.

### Modulation meter
_On/Off_  
With this option you can enable/disable the modulation meter. You can switch it off when you're receiving noise from the display hardware on weak signals. Switching off will reduce data to the display.

### Screensaver
_Off/3-10-30-60 Sec._  
Select a value to set when the screensaver will start.

### Screensaver options
_1/25/50% Brightness, Screen off_  
Select the option what to do when screensaver is triggered.

### Battery options
_Off/Show percentage/voltage_  
With this option you can set how to show the battery status. Switched off will show you a battery icon with a green fill, when battery goes lower, the green fill will reduce.

### Signalmeter unit
_dBµV/dBm/dBf_  
Here you can setup the units used for the signal meter.

### Show Clock
_On/Off_  
Show the clock on display when available.

### Theme
_Essence/Cyan/Crimson/Monochrome/Volcano/Dendro/Sakura/Whiteout/Tangerine/Ocean/Indigo/Queer/GoldBrite/Bubblegum_  
Select the desired color theme.

### Frequency Font
_Aura2/Motoya/Roubenstil/Classic/Modern/Comic_  
Select a font for the frequency readout in the main screen.

# RDS Settings
### Show RDS errors
_Off/Small/Large_  
Set the threshold for RDS error processing. The higher value, the higher change RDS parsing contains errors. Can be useful on disturbed FM signals

### Region
_Europe/Canada/USA/USA DB_  
Set the RDS region. When switched to USA or Canada the PTY will be changed to RBDS and also a call-sign will be shown under the PI code. When USA DB is selected a database will be used to determ the callsign and state.

### Show underscore in RDS
_On/Off/PS Only_  
This will replace <space> with underscores in PS and RT texts.

### RDS filter
_Off/On_  
This will enable or disable the RDS buffer filter in the TEF chip. Disable this to have a quicker RDS decoding, but this can cause some errors direct after tuning.

### Show PI errors
_Off/On_  
When enabled the PI code will also be shown, even when there are errors in the RDS data. Can be useful on weak FM signals. If the PI code decoding has errors, a question mark is shown next to the PI code.

### Use AF
_Off/On/Reg_  
Useful when you are on the road. When a certain threshold is reached, the radio will quickly scan for another transmitter with the same program, but with a better signal. The Reg option can be used for radiostations using AF-B method (regional).

### RT buffering
_Off/On_  
This will buffer the Radiotext and show it when the A/B flag changes. It will give you a more smooth display of Radiotext.

### Auto sort AF
_Off/On_  
Enable this to automatically sort the AF list from lowest to highest frequency.

### Fast PS
_Off/Initial/Always_  
Possibility to show PS, even when not all characters are received. This can cause missing characters direct after tuning, but gives you a faster PS.

### Show long PS
_Off/On_  
When switched on, if a radiostation uses advanced RDS with Long PS support, this will be shown.

# FM Settings
### Set converter offset
_0/200-2400MHz_  
Only useful when you have an external RF converter connected to the antenna input. Local oscillator value can be set between 200 and 2400MHz. For normal FM radio reception, leave it at 0MHz.

### Set low band edge
_65-107.9MHz_  
Set the low edge for the FM band

### Set high band edge
_66-108MHz_  
Set the high edge for the FM band

### Set level offset
_-25 - +15 dB_  
Here you can set the RF level offset. You can use this to compensate cable losses or antenna amplifier gain, so the signal meter gives you the right value

### Set low level threshold
_-15 - 30 dBµV_  
When the value is triggered, RDS will be disabled and data to the display slows down. Can be useful to prevent low signal stations disturbed by interference from the display.

### Softmute FM
_Off/On_  
When you switch this ON, the audio volume is reduced when static is received

### FM Noise blanker
_Off/50-150%_  
Can (in some cases) be helpful to reduce interference from noise sources.

### FM default stepsize
_50/100/200 kHz_  
Set the default step size to 50 kHz, 100 kHz or 200 kHz.

### FMSI stereo improvement
_Off/On_  
Only available on TEF6687/6689 models. Enable or disable the FM stereo improvement system.

### Scan sensitivity
_1-30_  
Sets the sensitivity for auto tuning on FM. Value will be used in auto tune mode, FM DX scanner, Auto memory function and Auto squelch.

# AM Settings
### Softmute AM
_Off/On_  
Reduces audio volume when receiving static

### AM Noise blanker
_Off/50-150 %_  
Can (in some cases) be helpful to reduce interference from noise sources.

### AM RF Level offset
_-50 - +15 dB_  
Adjust this to your needs. When using an active antenna the value should be negative. You can play with this value to get the best DSP performance on AM bands

### Show SW wavelength
_Off/On_  
Show wavelength in meters for popular SW bands.

### CoChannel Detector
_Off/50-150 %_  
Set the sensitivity for the AM CoChannel detector. When CoChannelling is detected it will be shown on the screen. It's only a detector, not a filter.

### CoChannel Det. counter
_1-15_  
Set the threshold for the CoChannel detector

### AM Antenna Gain
_Off/6/12/18/24/30/36 dB_  
This function is primarily intended for AM active antenna applications to avoid unnecessary AGC control during ‘normal’ signal level conditions.

### MW default stepsize
_9/10 kHz_  
Set the default stepsize for medium wave band.

### Scan sensitivity
_1-30_  
Set the sensitivity for auto tuning function.

# Connectivity & Clock
### USB Mode
_XDRGTK/RDS Spy_  
Set if you want to connect to XDRGTK or RDS Spy when using USB. When switched to XDRGTK, the baudrate is set to 115200 bps. When switched to RDS Spy, the baudrate is 19200 bps.

### Wi-Fi Active
_Off/On_  
Enable or disable the WiFi connection. When the connection has established, your IP address is shown on this line.
Remark: If not configured so far, please use the next menu item.

### Configure Wi-Fi
Set the radio in Wi-Fi configuration. Follow the instructions by connect your smartphone or your PC to the temporary WiFi starting with ESP... Then you need to chose the preferred WiFi and type in the password.

You can also set the password for XDRGTK connection over IP and credentials for Rabbit Ears.

Note: only 2.4 GHz Wi-Fi is supported.

### Stationlist Client IP
When you use Stationlist (or Stationlist for Android), set the IP address of the device which runs Stationlist (for example, the IP address of your PC or Android phone)

### Stationlist ID
_1-10_  
When you have more radios connected to Stationlist (or Stationlist for Android), you can set the ID here. With this you can detect which radio is controlling Stationlist

### Mute screen on XDRGTK connection
_Off/On_  
Mute the screen when XDRGTK or Webserver connection has been established. This reduces power consumtion, noise and improves the global speed.

### Set NTP time offset
_-12 - +12 GMT_  
Set the GMT offset for your region. This is only used when the radio is connected to Wi-Fi.

### Auto DST on NTP time
_Off/On_  
Auto set the daylight saving time offset. This is only used when the radio is connected to Wi-Fi.

### Clock Mode
_12/24_  
Set the clock method. Switch between 12 and 24 hour clock system

### PI locked CT sync
With this option you can lock the RDS CT option to the current received PI code. This is usefull when radiostations in your area don't have a accurate clock system

# FM DX Options
### Start DX scanning
Start the FM DX scanning feature

### Begin scanning memory channels
_1-98_  
Select the first memory channel to be used with the DX scanner.

### Stop scanning memory channels
_2-99_  
Select the last memory channel to be used with the DX scanner.

### Wait time
_0.5-30 seconds_  
Set the time to wait between every scan step.

### Memory channels
_Only/Exclude_  
Use only the memory channels in the selected range, or exclude these channels during the scan.

### Auto Cancel scan
_Off/Correct PI/Signal_  
Set the option to auto cancel the DX scan when triggered.

### Mute audio while scanning
_Off/On_  
Disable audio while scanner is active

### Autologger
_Off/On_  
Auto add an entry to the logbook when a valid signal has been found

### Wait time on signal only
_Off/On_  
use the wait time only when a valid signal has been received.

### Clear logbook
Option to clear the entire logbook

# Auto Memory
### Start auto memory
Start the auto memory function

### Start Frequency
_65-107.9 MHz_  
Set the start frequency for the auto memory function

### Stop Frequency
_66-108MHz_  
Set the end frequency for the auto memory function

### Start memory channel
_1-98_  
Set the first memory channel to use for the auto memory function

### Stop memory channel
_2-99_  
Set the last memory channel to use for the auto memory function

### Only store with RDS
_Off/On_  
Only store channels with a valid RDS signal

### Prevent Double PI
_Off/On_
This can be usefull when various signals from the same radiostation can be received. Only the first found signal with that PI code will be stored.

### Scan sensitivity
_1-30_  
Sets the sensitivity for auto tuning on FM. Value will be used in auto tune mode, FM DX scanner, Auto memory function and Auto squelch.

### Clear memory channels
Clear all memorychannels in the selected range

# About software
Show the credits of the people who made this software possible.
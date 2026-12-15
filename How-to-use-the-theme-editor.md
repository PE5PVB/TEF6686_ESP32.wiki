The theme editor lets you make up to three themes of your own next to the seventeen built-in themes. A custom theme starts as a copy of a built-in theme; every colour role can then be set to one of 96 swatches or to any RGB value, with a live preview of the main screen. Custom themes are kept in the flash of the ESP32 and survive a reboot and a firmware update. A factory reset removes them.

The theme editor is based on the theme editor written by MCelliotG for the Deepelec DP-666.

## Where to find it
Open the menu, go to **Display settings** and open the **Theme** item. Turning the rotary runs through the built-in themes, then through your own themes, and ends on **Theme editor**. Press the rotary there to open the editor. Leaving the item in any other way keeps the theme that was on screen.

A saved custom theme appears in the same list under its own name, so it is chosen like any other theme.

## The editor
The first screen offers **New**, **Edit** and **Delete**.

* **New** asks for a free slot and then for the built-in theme to start from.
* **Edit** asks which of your themes to open.
* **Delete** asks which of your themes to remove, and asks once more before it does. If the deleted theme was in use, the radio goes back to Essence.

Editing a theme shows a list of colour groups, followed by **Name**, **Reset** and **Save**:

| Group | Colours |
|---|---|
| General | Primary, Secondary, Frame, Background, Inactive, Active |
| Frequency | Frequency |
| Signal | US / MP high and low, Stereo, S-meter high and low, modulation meter high and low |
| RDS | RDS, Dropout, RDS quality high and low |
| Indicators | AUTO BW, battery percentage, Wi-Fi low and high |

Every list shows a sample of the current colour at the right. **Reset** puts all colours back to those of the built-in theme the custom theme was based on. **Save** stores the theme, switches the radio to it and closes the editor. Leaving with **MODE** after a change asks whether to discard it.

## Changing a colour
The top half of the screen shows a mock-up of the main screen in the colours of your theme, with a frame around the element that uses the colour you are changing. Below it are the swatches: 96 colours in eight pages of twelve, ordered by colour family.

| Control | Function |
|---|---|
| **Rotary** turn | Previous or next swatch |
| **Rotary** short | Keep this colour |
| **BAND** | Next page of swatches |
| **BW** | Switch to the RGB sliders and back |
| **MODE** | Drop the change |

In RGB mode three sliders set red, green and blue. The rotary moves the active slider one step of the display's colour depth, **BAND** selects the next slider. The hex code of the colour is shown at the top right.

On the touch models the tiles at the bottom do the same: **X** drops the change, the middle tile switches between **RGB** and **Palette**, **OK** keeps the colour. Tap a swatch to pick it, tap the arrows for the next or previous page, or tap a slider to set it.

## The name
**Name** opens an on-screen keyboard. The name may be up to twelve characters long: letters, digits, space, hyphen, underscore and period. The first character you type replaces the old name.

| Control | Function |
|---|---|
| **Rotary** turn | Move over the keys |
| **Rotary** short | Type the key |
| **BAND** short | Delete the last character |
| **BAND** long | Switch between upper and lower case |
| **BW** or **Rotary** long | Keep the name |
| **MODE** | Keep the old name |

On the touch models tap the keys, **Aa** for the case, **DEL** to delete, **OK** to keep the name and **X** to leave it as it was.

## Notes
* A custom theme follows its base theme for the parts of the screen that are drawn from pictures, such as the menu background and the popups. A theme based on Whiteout gets the light versions.
* The spectrum view keeps its own colour gradient in every theme.
* The three slots are stored in the NVS partition, not in the EEPROM settings, so a custom theme is not lost when the settings are reset to defaults after a firmware update. A factory reset from the menu clears them.

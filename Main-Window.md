To open the main ZipChord window, click the _ZipChord_ icon in the Windows tray, or press both Shift keys together to open the [[command menu]] and select it from the menu.

> **Tip:** Press Shift keys together followed by letter `O` to quickly open the main window.

> **Note:** Except for opening and reloading the dictionaries, the changes you make on the tabs of this window do not take effect until you click the **Apply** or **OK** button.

## Language

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-dictionaries.png" alt="Language tab of ZipChord" width="400" />

The **Language** tab shows the current keyboard and language profile and lets you select its chord and shorthand dictionaries. It also lets you enable or disable chords and shorthands independently for that profile.

### Keyboard and language

The **Keyboard and language** section shows the profile currently used by ZipChord.

- When ZipChord follows Windows keyboard layouts automatically, it shows the active Windows keyboard layout. Each detected layout has its own keyboard mapping, punctuation behavior, selected dictionaries, and "Use chords" and "Use shorthands" states. Switching the Windows layout will automatically switch all of these settings together.
- When ZipChord uses a fixed custom layout, it indicates that a fixed layout is in use. The fixed profile—including its dictionaries and enabled states—remains active across Windows keyboard layout changes.

When ZipChord’s settings window is not shown and the keyboard and language profile changes, an on-screen display briefly shows the active keyboard layout together with the chord and shorthand dictionary names. (If either type of shortcut is disabled for that profile, the display indicates that it is off.)

Click **Customize** to open the Keyboard and language settings window and adjust the keyboard mapping and punctuation and capitalization behavior for the profiles.

See [[Keyboard and language settings]] for details.

### Chord dictionary

The **Chord dictionary** section shows the chord dictionary selected for the current keyboard and language profile and the number of [[chords|shortcuts#chords]] that it contains. Use **Open** to select a different dictionary for this profile, or **Edit** to open its chords in the default text editor. The Open dialog initially filters for `*.chords.txt` files; select **All files** to open a legacy dictionary. The dictionary is automatically reloaded when you save changes to the file.

Uncheck **Use chords** if you do not want chords to be detected when this profile is active. The dictionary and its enabled state are remembered separately for each automatic layout and for the fixed profile.

### Shorthand dictionary

The **Shorthand dictionary** section works like the chord dictionary section but controls [[shorthands|shortcuts#shorthands]]. Use **Open** to select a shorthand dictionary for the current profile, or **Edit** to open it in the default text editor. The Open dialog initially filters for `*.shorthands.txt` files; select **All files** to open a legacy dictionary. The dictionary is automatically reloaded when you save changes to the file.

Uncheck **Use shorthands** to disable shorthand expansion while this profile is active.

> **Notes**
> * See [[Shortcut dictionaries]] for more details about the format of chord and shorthand dictionary files and advanced features.
> * When you use **Add or edit shortcut** from the [[command menu]], the new shortcut is added directly to the active dictionary. You do not need to open the main ZipChord window to edit or reload it.
> * Even though the interface for chords and shorthands is identical, their dictionaries are not interchangeable because the same key cannot be used more than once in a chord.

## Detection

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-detection.png" width="400" alt="Detection tab of ZipChord" />

This tab lets you adjust chord-recognition sensitivity and related shortcut options.

### Chord detection mode

Choose one of two chord-detection modes:

- **By minimum held duration** recognizes a chord when its keys overlap for longer than a minimum absolute duration. This is the traditional ZipChord mode.
- **By relative overlap of keys** recognizes a chord when the keys overlap for at least a selected percentage of their keypress span. This makes detection depend on how much the presses overlap rather than on a fixed amount of time.

### Duration in milliseconds or percentage overlap

The input field changes with the selected mode: it shows **Duration in milliseconds** for minimum-duration detection and **Percentage overlap** for relative-overlap detection. ZipChord remembers the millisecond duration and overlap percentage independently.

If normal typing is accidentally recognized as chords, increase the threshold for the selected mode.

### Restrict chords while typing

When the **Restrict chords while typing** option is on, the keyboard is restricted to normal typing and ignores chords, unless the chord is preceded by a space, another chord, permitted punctuation or by moving the cursor. Note that chords defined as suffixes (see the section [[Special characters|Shortcut-dictionaries#special-characters]]) will still be recognized in this mode.

### Allow Shift in chords

When the **Allow Shift in chords** option is _not_ checked, the Shift key behaves normally; i.e. when pressed together with a defined chord, it capitalizes the word associated with that chord. By checking this box, this standard functionality is replaced with the ability to define chords that use Shift as a key in the chord. (When checked, it makes Shift operate like other standard alphanumerical keys and spacebar.)

> Note: See [[Shift under Special Uses|Shortcut-dictionaries#shift]] on how to represent Shift in chords.

### Delete mistyped chords

The **Delete mistyped chords** option allows you to automatically remove unrecognized chords. If intended key presses are being deleted, either turn off this option or increase the threshold for the selected detection-mode.

### Expand shorthands immediately

When **Expand shorthands immediately** is enabled, shorthands are expanded without waiting for space or punctuation. Normally, a [[shorthand|shortcuts#shorthands]] gets detected and expanded only for separate "words" to avoid unintended behavior when the shorthand coincides with the start of a regular word. If you prefer for the shorthand to be expanded without waiting for a space or punctuation, enable this option.

## Display

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-display.png" width="400" alt="Display tab" />

The **Display** tab allows you to tailor what information is displayed, how, and when:

**Hints** appear when you type a word normally which has a chord or shorthand associated with it. When you type normally (without chords and shorthands), the hints will (depending on the setting) appear gradually less often to get out of the way.

If enabled, **typing efficiency** occasionally shows a graphical and percentage representation of the portion of words entered using chords, shorthands, and manual typing. This efficiency reflects the last 100 words.

Lastly, you can select whether ZipChord should open the main settings window when you start the app. 

This tab has the following options:

### Show hints

The **Show hints** drop-down list lets you select if and how often you want to see the hints for words you type manually which have shortcuts in enabled dictionaries and for your typing efficiency.
* **Never**: ZipChord will not be showing hints and efficiency statistics.
* **Relaxed**: There will be longer delays between showing hints, and when you use a shortcut, the delay gets reduced.
* **Normal**: The delay between hints gets longer with each displayed hint. When you use a shortcut, this delay is reset.
* **Always**: ZipChord will always show a hint if it detects you typed a word that has a shortcut in an enabled dictionary.

ZipChord shows the typing efficiency after a shortcut is used with a frequency varied based on this setting and also whenever you exceed your record over the past hundred words.

### Hint location

The shortcut hints will appear either on a semi-transparent **On-screen display** or as **Tooltips** near the caret (cursor) based on what you select in the **Hint location** drop-down list.

Typing efficiency is always shown in the on-screen display.

### Show typing efficiency

This checkbox controls whether typing efficiency statistics will be shown on the on-screen display.

### Open settings when starting ZipChord

When checked, the main settings window will be open when you start ZipChord. Otherwise, the app launch will be confirmed by briefly displaying a message on the on-screen display. 

### Hint customization

Additional **Hint customization** options appear when you click the **Adjust OSD** button:

* **Horizontal offset (px)**: Allows you to adjust the position of the hints right or left in pixels. (Using positive or negative number.) 
* **Vertical offset (px)**: Allows adjusting the position of the hints down or up in pixels. (Using positive or negative number.)

> **Note:** The same offsets from the above settings currently apply to both the on-screen display and tooltip, so you might need to adjust these numbers when switching between the two.

* **OSD font size (pt)**: Size of the font in points. (This is applies only to the on-screen display.)
* **OSD color (hex code)**: Color of the semi-transparent on-screen display hint text in hex color code. (e.g. "ff0000" for red)

## Output

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-output.png" width="400" alt="Output tab of ZipChord" />

This tab allows you to change the typing and chord behavior to adjust how spaces and capitalization are handled around chords and punctuation.

### Smart spaces

The **Smart spaces** section allows you to let ZipChord automatically apply and adjusts spaces around chords and punctuation. This means that spaces are added automatically if you haven't typed one manually, but the smart spaces are also dynamically removed if they are followed by punctuation, or if you type another space manually that would duplicate the smart space. Smart spaces can be individually enabled to be inserted in following contexts:
- **In front of chords**
- **After chords and shorthands**
- **After punctuation**

### Auto-capitalization

**Auto-capitalization** offers three options:
- **Off:** Automatic capitalization is not used. (To manually capitalize a chorded word, press Shift in parallel with the chord entry.)
- **For shortcuts:** Text is automatically capitalized only for words entered using chords and shorthands.
- **For all input:** All text is automatically capitalized even for regular typing.

### Output delay

In some situations, the window you are typing in might be outputting the chords with some distortions (where keystrokes are replaced incorrectly). In that case, you can try setting the **Output delay (ms)** to about 50 milliseconds, which can solve the issue.

## About

The **About** tab shows you the version and license information about ZipChord with links to this documentation and latest releases. This tab allows you to enable or disable checking for updates. 

### Automatically check for updates

When this option is selected, ZipChord checks for a newer released version on GitHub when the app starts. If a new version is available, a message appears giving you the option to open the release page and download the update manually.

### Read Next

[[Add or Edit Shortcut window]]
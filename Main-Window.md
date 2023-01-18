To open the menu, click the _ZipChord_ icon in the Windows tray or press and hold **Ctrl-Shift-C** until the menu appears.

## Dictionaries

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-dictionaries.png" alt="Dictionaries tab of ZipChord" />

The dictionary tab shows the current keyboard and language settings and the currently loaded chord dictionary.

**Keyboard and language** section allows you to select and modify settings for different keyboard layouts and languages. You can modify or define new keyboard and language setting by clicking the **Customize** button. See [[Keyboard and language settings]] for details.

**Chord dictionary** section shows the currently used dictionary and the number of chords that are available. It allows you to select a different dictionary file using the **Open** button, edit its chords directly in default text editor (**Edit**), and reload a dictionary when you make changes to the chord file directly in an editor (**Reload**).

You can download a dictionary from the [dictionaries folder](https://github.com/psoukie/zipchord/tree/main/dictionaries) to use as a starting point. 

> **Notes**
> * See [[Shortcut dictionaries]] for more details about the format of chord and shorthand dictionary files and advanced features.
> * When you add chords by selecting text and pressing and holding Ctrl-C, the new chord is added automatically, and you do not need to open the menu to edit or reload the dictionary.  

## Detection

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-detection.png" alt="Detection tab of ZipChord" />

This tab allows you to adjust the sensitivity and rules for the chord recognition. The basic idea behind the chords is that there needs to be a short minimum time that the keys are held together before being released (which is set by the "detection delay").

**Detection delay:** Depending on your regular typing, you might be holding two or more keys pressed at the same time for longer than the threshold that triggers the chord recognition. This can result in some intended key presses in your regular typing being misinterpreted as chords. In that case, you can increase the number of milliseconds under detection delay.

**Restrict chords while typing:** When this option is on, the keyboard is restricted to normal typing and ignores chords, unless the chord is preceded by a space, another chord, permitted punctuation or by moving the cursor. Note that chords defined as suffixes (see the section [[Special characters|Shortcut-dictionaries#special-characters]]) will still be recognized in this mode.

**Allow Shift in chords:** When this option is not checked, Shift key behaves normally (when pressed together with a defined chord, it capitalizes the word). By checking this box, this standard functionality is replaced with the ability to define chords that use Shift as a key in the chord. (It makes Shift work like other standard keys and space bar. Use `+` to represent Shift in chords.)

**Delete mistyped chords:** This option allows you to automatically remove unrecognized chords. If you are encountering situations where your intended key presses are being deleted, either do not use this option or increase the number of milliseconds under Input delay.

## Hints

TBD

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-hints.png" alt="Hints tab" />

## Output

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-output.png" alt="Output tab of ZipChord" />

This tab allows you to change the typing and chord behavior to adjust how spaces and capitalization are handled around chords and punctuation.

**Smart spaces**: The smart spaces--when enabled--ensure correct spacing around chords and punctuation. This means that spaces are added automatically if you haven't typed one manually, but the smart spaces are also dynamically removed if they are followed by punctuation or you type another space manually. Smart spaces can be enabled to be inserted as follows:
- **In front of chords**
- **After chords**
- **After punctuation**

**Auto-capitalization** offers three options:
- **Off:** Automatic capitalization is not used. (To manually capitalize a chorded word, press Shift in parallel with the chord entry.)
- **For chords only:** Text is automatically capitalized only for words entered using chords.
- **For all input:** All text is automatically capitalized even for regular typing.

**Output delay:** In some situations, the window you are typing in might be outputting the chords with some distortions (where keystrokes are replaced incorrectly). In that case, you can try setting the Output delay to 50ms, which can solve the issue.

## About

The About tab shows you the information about the current version with links to this documentation and latest releases. There is also a checkbox for debugging that can help when submitting bug reports:  

**Log this session (debugging):** When enabled, ZipChord will start store debugging information after you click **OK**. Type the input that exhibits a problem. When you reopen the ZipChord menu, the debugging will stops, and the text file with the debugging info will open.

### Read Next

[[Add Shortcut window]]
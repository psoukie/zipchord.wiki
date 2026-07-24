<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-keyboard-and-language.png" alt="Keyboard and language settings in ZipChord" width="600" />

A ZipChord keyboard and language profile consists of its physical-key mapping, punctuation behavior, selected chord and shorthand dictionaries, and the enabled state of each dictionary. The **Keyboard and language settings** dialog lets you modify the key mapping and punctuation, smart space, and capitalization behavior for these profiles.

Dictionary selection and enabled states are managed on the [[Language tab|Main-Window#language]].

ZipChord supports two modes:

- **Automatically switch with keyboard layout**: ZipChord follows the currently active Windows keyboard layout. Each Windows layout has its own complete profile, including its keyboard mapping, punctuation settings, dictionaries, and "Use chords" and "Use shorthands" states.
- **Fixed across keyboard layout changes**: In this mode, ZipChord uses one defined custom profile, including its dictionaries and enabled states, even if you switch keyboard layouts in Windows.

The [[Language tab|Main-Window#language]] in the main ZipChord window shows the current profile and its dictionaries, and opens this dialog through the **Customize** button.

In automatic mode, the group titles show the currently active Windows keyboard layout. If you switch the Windows keyboard layout while this dialog is open, ZipChord switches to the profile for that layout so you can edit it directly. If ZipChord does not yet have a profile for that layout, it creates one automatically by detecting its keyboard layout and inheriting the currently active dictionary selections and enabled states.

In fixed mode, ZipChord stores one separate custom profile and keeps using it across Windows keyboard layout changes.

## Dictionaries and enabled states

The chord dictionary, shorthand dictionary, "Use chords," and "Use shorthands" settings belong to the current keyboard and language profile. Manage them on the main window’s [[Language tab|Main-Window#language]].

In automatic mode, changing the Windows keyboard layout loads the dictionaries and enabled states previously selected for that layout. In fixed mode, the fixed profile’s dictionaries and enabled states remain active when the Windows layout changes.

## Keyboard mapping

The keyboard area shows the physical key mapping that ZipChord uses for shortcuts. Each button represents one physical key. The label on the button is the character assigned to that physical key for the currently shown layout.

- Click a key button to assign a different character to that physical key.
- Click **Auto-detect** to fill the keyboard mapping from the currently active Windows keyboard layout.
- In the automatic mode, ZipChord keeps separate settings for each Windows keyboard layout you use.
- In the fixed mode, the edited mapping becomes your one custom layout used everywhere.

> **Important**
> * Assign printable characters only.
> * Do not use dead keys (keys that do not produce a character until another key is pressed).

## Punctuation and capitalization settings

The lower part of the window controls how ZipChord treats punctuation for the currently shown layout. Note that these settings are not automatically detected. 

When filling out these fields:

* Do not press Shift or other modifier keys while entering the keys. Even the lists under _If Shift was pressed_ should be entered without pressing Shift. For example, on an English keyboard, to include an exclamation point (`!`), enter `1` under the _If Shift was pressed_ column.
* Type all characters one after another. Do not separate them with spaces or commas.

- **Remove space before**: Keys that should remove any preceding smart space.
- **Follow by a space**: Keys that should be followed by a smart space when punctuation spacing is enabled.
- **Capitalize after**: Keys after which the next word should be capitalized when auto-capitalization is enabled.
- **Other**: Other keys that should be recognized as punctuation.

Use **Apply** to save the current changes without closing the window. Use **OK** to save and close it. Closing the window without Apply or OK discards unsaved changes.

## Configurations

When you use [[Configurations and automated switching]], a configuration stores its own complete keyboard and language profile (including dictionaries and enabled states) only when it uses the fixed custom layout.

A configuration using automatic layout switching follows the normal shared profile for the active Windows keyboard layout, including that profile’s dictionaries and enabled states.

## Numeric keypad keys

ZipChord includes built-in symbols for the printable numeric keypad keys. These symbols are predefined and are not changed by the keyboard mapping in this window.

Use them directly in [[shortcut dictionaries]] when defining chords or shorthands with numeric keypad keys:

| NumPad key | Symbol |
|------------|--------|
| 0          | ⓪      |
| 1          | ①      |
| 2          | ②      |
| 3          | ③      |
| 4          | ④      |
| 5          | ⑤      |
| 6          | ⑥      |
| 7          | ⑦      |
| 8          | ⑧      |
| 9          | ⑨      |
| +          | ⊕      |
| -          | ⊖      |
| *          | ⊗      |
| /          | ⊘      |
| .          | ⊙      |

### Read Next

[[Shortcuts]]

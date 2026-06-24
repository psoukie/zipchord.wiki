<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-keyboard-and-language.png" alt="Keyboard and language settings in ZipChord" width="600" />

The **Keyboard and language settings** dialog lets you modify how ZipChord maps physical key positions to characters used to represent them in [[shortcut dictionaries]] and how it handles punctuation, smart spaces, and capitalization.

ZipChord supports two modes:

- **Automatically switch with keyboard layout**: ZipChord follows the currently active Windows keyboard layout. Each Windows layout has its own ZipChord keyboard and punctuation settings.
- **Fixed across keyboard layout changes**: ZipChord always uses one custom fixed layout, even if you switch keyboard layouts in Windows.

The main ZipChord window shows the current keyboard layout and opens this dialog through the **Customize** button.

In the automatic mode, the group titles show the currently active Windows keyboard layout. If you switch the Windows keyboard layout while this dialog is open, ZipChord switches to the settings for that layout so you can edit them directly. If ZipChord does not yet have settings for that layout, it creates default ones automatically.

In the fixed mode, ZipChord stores one separate custom layout and keeps using it across Windows keyboard layout changes.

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

When you use [[Configurations and automated switching]], configuration files store their own keyboard and language settings only when the configuration uses the fixed custom layout.

If a configuration is not using the fixed custom layout, it follows the normal Windows-layout-based settings from your main ZipChord setup.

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

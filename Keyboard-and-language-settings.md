<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-keyboard-and-language.png" alt="Keyboard and language settings in ZipChord" width="600" />

The **Keyboard and language settings** dialog lets you modify how ZipChord maps physical key positions to characters used to represent them in [[shortcut dictionaries]] and how it handles punctuation, smart spaces, and capitalization.

**Locale name**: The name of the currently shown keyboard and language setting.

Use **Rename** to rename the selected setting, **Delete** to remove it, or **New** to create another setting.

When you click the **New** button, ZipChord is going to suggest the layout name based on the currently selected Windows keyboard layout and then pre-populate the mapping to match that layout. 

## Keyboard mapping

The keyboard area on the right shows the physical key mapping that ZipChord uses for shortcuts. Each button represents one physical key. The label on the button is the character assigned to that key for the selected layout.

- Click a key button to assign a different character to that physical key.
- Click **Auto-detect** to fill the keyboard mapping from the currently active Windows keyboard layout.
- Use a separate ZipChord setting for each Windows keyboard layout you want to use regularly.

> **Important**
> * Assign printable characters only.
> * Do not use dead keys (keys that do not produce a character until another key is pressed).

## Punctuation and capitalization settings

The lower part of the window controls how ZipChord treats punctuation for the selected layout.

When filling out these fields:

* Do not press Shift or other modifier keys while entering the keys. Even the lists under _If Shift was pressed_ should be entered without pressing Shift. For example, on an English keyboard, to include an exclamation point (`!`), enter `1` under the _If Shift was pressed_ column.
* Type all characters one after another. Do not separate them with spaces or commas.

- **Remove space before**: Keys that should remove any preceding smart space.
- **Follow by space**: Keys that should be followed by a smart space when punctuation spacing is enabled.
- **Capitalize after**: Keys after which the next word should be capitalized when auto-capitalization is enabled.
- **Other**: Other keys that should be recognized as punctuation.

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
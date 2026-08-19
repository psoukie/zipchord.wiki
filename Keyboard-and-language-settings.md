<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-keyboard-and-language.png" alt="Keyboard and language settings in ZipChord" width="550" />

ZipChord maintains keyboard and language profiles that include mapping of keys, punctuation behavior, and the selected chord and shorthand dictionaries and their enabled state. The **Keyboard and language settings** dialog lets you modify the mapping of key symbols to physical keys as well as punctuation, smart space, and capitalization behavior for these profiles.

To open this dialog, click the the **Customize** button on the [[Language tab|Main-Window#language]] in the main ZipChord window.

ZipChord supports two modes:

- **Automatically switch with keyboard layout**: ZipChord follows the currently active Windows keyboard layout. Each Windows layout has its own complete profile, including its keyboard mapping, punctuation settings, dictionaries, and "Use chords" and "Use shorthands" states.
- **Fixed across keyboard layout changes**: In this mode, ZipChord uses one defined custom profile, including its dictionaries and enabled states, even if you switch keyboard layouts in Windows.

In automatic mode, the group titles show the currently active Windows keyboard layout. If you switch the Windows keyboard layout while this dialog is open, ZipChord switches to the profile for that layout so you can edit it directly. If ZipChord does not yet have a profile for that layout, it creates one automatically by detecting its keyboard layout and inheriting the currently active dictionary selections and enabled states.

In fixed mode, ZipChord stores one separate custom profile and keeps using it across Windows keyboard layout changes.

## Dictionaries and enabled states

The chord dictionary, shorthand dictionary, "Use chords," and "Use shorthands" settings belong to the current keyboard and language profile. Manage them on the main window’s [[Language tab|Main-Window#language]].

In automatic mode, changing the Windows keyboard layout loads the dictionaries and enabled states previously selected for that layout. In fixed mode, the fixed profile’s dictionaries and enabled states remain active when the Windows layout changes.

## Keyboard mapping

The keyboard area shows the physical key mapping that ZipChord uses for defining shortcuts in dictionaries. Each button represents one physical key. The label on the button is the symbol assigned to that physical key for the currently shown layout.

- Click a key button to assign a different key symbol to that physical key.
- Click **Auto-detect mapping** to fill the keyboard mapping from the currently active Windows keyboard layout.
- In the automatic mode, ZipChord keeps separate settings for each Windows keyboard layout you use.
- In the fixed mode, the edited mapping becomes your one custom layout used everywhere.

> **Important**  
> ZipChord currently does not support dead keys (keys that do not produce a character until another key is pressed). Do not assign any key symbols to dead keys in your keyboard layout.

## Punctuation and capitalization settings

The lower part of the window controls how ZipChord treats punctuation for the currently shown layout. These settings contain the characters produced by the layout, regardless of which physical keys or Shift state produce them. For example, enter `!` directly rather than the unshifted symbol of its physical key.

Type the characters one after another without separators. Note that these settings are not changed by **Auto-detect mapping**.

The functionality of the individual categories is as follows:

- **Remove smart spaces before**: Characters that should remove any preceding smart space.
- **Add smart spaces after**: Characters that should be followed by a smart space when punctuation spacing is enabled.
- **Capitalize after**: Characters after which the next word should be capitalized when auto-capitalization is enabled.
- **Other punctuation**: Other characters that should be recognized as punctuation.

ZipChord recognizes the digits `0` through `9` automatically, including on keyboard layouts where they require Shift.

Use **Apply** to save the current changes without closing the window. Use **OK** to save and close it. Closing the window without Apply or OK discards unsaved changes.

## Configurations

When you use [[Configurations and automated switching]], a configuration stores its own complete keyboard and language profile (including dictionaries and enabled states) only when it uses the fixed custom layout.

A configuration using automatic layout switching follows the normal shared profile for the active Windows keyboard layout, including that profile’s dictionaries and enabled states.

## Numeric keypad keys

ZipChord includes built-in symbols for the printable numeric keypad keys. These symbols are predefined and are not changed by the keyboard mapping in this window.

Use them directly in [[shortcut dictionaries]] when defining chords or shorthands with numeric keypad keys. The Unicode code point is included only as a reference; in dictionaries you should use the symbol itself:

| NumPad key | Symbol | Unicode |
|------------|--------|---------|
| 0          | ⓪      | U+24EA  |
| 1          | ①      | U+2460  |
| 2          | ②      | U+2461  |
| 3          | ③      | U+2462  |
| 4          | ④      | U+2463  |
| 5          | ⑤      | U+2464  |
| 6          | ⑥      | U+2465  |
| 7          | ⑦      | U+2466  |
| 8          | ⑧      | U+2467  |
| 9          | ⑨      | U+2468  |
| +          | ⊕      | U+2295  |
| -          | ⊖      | U+2296  |
| *          | ⊗      | U+2297  |
| /          | ⊘      | U+2298  |
| .          | ⊙      | U+2299  |

### Read Next

[[Shortcuts]]

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-keyboard-and-language.png" alt="Keyboard and language settings in ZipChord" />

The "Keyboard and Language Settings" dialog allows you to create or modify which keys ZipChord recognizes while you are typing (depending on your keyboard layout) and language settings to adjust how it treats smart spaces and capitalization.

**Locale name**: Name the keyboard and language setting which is currently shown. (The name does not influence the functionality.)

You can use the **Rename** button to rename the selected setting, delete it using the **Delete** button, or use the **New** button to create a new locale setting.

## Locale Settings

The "Locale settings" section on the right side of this window shows the detailed settings of the selected locale. (When you create a new locale setting, this area will be pre-populated with default US English values for new locale settings.)

> **IMPORTANT**
> When filling out the fields in this area:
> * Do not press Shift or other modifier keys when you are entering the keys. Even the list of keys under the _If Shift was pressed_ column should be entered without pressing Shift. For example (on English keyboard), to include an exclamation point (`!`), you would enter "`1`" under the _If Shift was pressed_ column.
> * Do not include dead keys (keys that do not produce a character without pressing the next key).
> * Type all characeters one after another. (Do not separate the characters by space or comma, and do not include space as a key).

- **All keys**: Enter a list of all the keys that can be typed from this keyboard layout.
- **Remove space before**: Enter two sets of keys that -- when typed -- should have any preceding smart space removed from the output. For the set of keys "If Shift was pressed," do not press Shift.
- **Follow by space**: List of keys that should be followed by a smart space (when smart spaces are enabled after punctuation).
- **Capitalize after**: List of keys after which the next word should be capitalized (when automated capitaliation is used).
- **Other**: Any other keys that should be recognized as punctuation.

### Read Next

[[Shortuct Dictionaries]]
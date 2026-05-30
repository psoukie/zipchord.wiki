ZipChord uses separate text files with dictionaries of entries for [[chords|shortcuts#chords]] or [[shorthands|shortcuts#shorthands]] and their corresponding full expanded words. ZipChord remembers and reopens the last used dictionaries.

> **Notes**
> * When you run ZipChord for the first time, it will place default dictionaries into its folder and open them.
> * If the last used dictionary isn't available, ZipChord will look for a chords*.txt (or shorthands*.txt) file in its own folder, or create a new chords.txt or shorthands.txt file.

Shortcut dictionaries are Tab-separated text files which define each chord or shorthand on a separate line (or row). Each entry is defined as follows:

* Lowercase keys that form the chord or shorthand.
* A Tab character which separates the shortcut from the second column.
* The expanded word or phrase that the shortcut produces.
* And optionally a second Tab character followed by a comment in the third column.

>**Notes:**
> * In chord definitions, the order of the keys does not matter.
> * You can include spacebar as part of the shortcut, use a single space as the first character in the chord definition.
> * Note that blank lines (rows) and lines without a Tab are ignored so they can be used as comments.
> * The expanded text should be lowercase, unless it should be always capitalized.
> * To separate the columns in the shortcut dictionary, you need to use the Tab character.

## Chord dictionaries

Entries in chord dictionaries can use simple chords or also chained chords. In chained chords, individual chords and keypresses are separated by spaces in the definition. The third column can be used for comments:

```
da	day	Pressing D+A together produces 'day'
da 1	Monday	Pressing D+A followed by 1 produces 'Monday'
 y	yes	Pressing Spacebar+Y prints 'yes'. (The first character is a space) 
r df	recipient	Pressing R followed by chord D+F produces "recipient"
 w  a	Washington	Spacebar+W followed by Spacebar+A. (Typed with two spaces between n and c)
```

### Duplicate entries in chord dictionaries

ZipChord will notify you if two words are attempting to use the same chord, such as in the following example where two words are using the chord **`W`** + **`N`**.
```
wn   win
ths  this
nw   new
```

## Reloading the dictionary

Note that if you edit the dictionary file directly in a text editor, you need to click the **Reload** button from the ZipChord's [[Dictionaries tab|main-window#Dictionaries]] for the changes to be loaded.

## File Encoding

For extended characters outside of Latin alphabet to work correctly, the dictionary files need to be saved in UTF-8 encoding with BOM.

## Special Uses

Keys that activate a chord can only consist of alphanumerical keys and normally result in an expanded text that consists of one or more full words. 
But there are some special cases and keys that deserve a mention:

### Spacebar

Spacebar can be included in chords (simply type a space in the chord, e.g. "` w`" (a space and lower-case w) to represent **`Spacebar`**+**`W`**), as can number keys and printable punctuation keys such as `,./;'[]-=\`. Control, Tab, function keys, and other non-printing keys cannot be used in ZipChord shortcuts.

### Shift

The Shift key can optionally be used as part of chords. If this feature is enabled ("Allow Shift in chords" on the [[Detection|main-window#detection]] tab), use the character `+` (plus) to represent Shift when defining chords within the app or directly in the dictionary file.

### Affixes

The words entered using a chord can include the following special features:

- **Suffixes**: To define suffixes that can be entered using a chord and joined to the last word, start the word definition with ~. Example: `;g  ~ing` (pressing **`;`** and **`G`** together will add "ing" to the last word).
- **Prefixes**: For prefixes, place the `~` at the end of the prefix (such as `pre~`). This will ensure there will be no space after the chord.

Note that chord detection works for suffixes and all chords will also be detected when they follow a chorded prefix even when the '_Restrict chords while typing_' is enabled.

### Special Keys in Expanded Text

Non-alphanumeric keys can be entered in the expanded text using expressions in curly braces: `{Left}`, `{Right}`, `{Up}`, `{Down}`, `{Tab}`, `{Backspace}`, and `{Enter}`. To print curly braces, use `{{}` and `{}}` in the expanded text.

When using these special keys, the expanded text is interpreted using AutoHotkey's syntax for modifiers and special keys.

### Numeric keypad keys

ZipChord includes built-in stand-ins for printable numeric keypad keys in shortcut definitions (`⓪`..`⑨`, `⊕`, `⊖`, etc.)

See [[full reference|Keyboard and language settings#numeric-keypad-keys]]

Use these symbols directly in chord and shorthand definitions when you want to refer to numeric keypad keys.

### Combos

You can combine these features for example to create a suffix that also deletes the last letter of the previous word. (In English, this can be useful to modify verbs where you need to drop the last -e. So to write the word "having" using chords, you can use a chord for "have" and then a chord for "ing" that would be expanded to `~{Backspace}ing` -- so it acts as a suffix which removes the last character.)
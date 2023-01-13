ZipChord uses separate text files with dictionaries of entries for [[chords|shortcuts#chords]] or [[shorthands|shortcuts#shorthands]] and their corresponding full expanded words. ZipChord remembers and reopens the last used dictionaries. (Note: When you run ZipChord for the first time or the dictionary isn't available, it will either open a chord*.txt file in its working folder or create a new chord.txt.)

Chord dictionaries are text files which define each chord on a separate line. Each entry is defined as follows:

* Lowercase keys that form the chord (the key order does not matter, space bar is represented by a single space)
* A single Tab character (note that spaces cannot be used instead of tabulator)
* The word that the chord produces. (Lowercase unless it is a proper name.)

Blank lines and lines without a tab are ignored and can be used as comments.

_ZipChord_ will notify you if two words are attempting to use the same chord, such as in the following example where two words are using the chord **`W`** + **`N`**.
```
wn   win
ths  this
nw   new
```
Note that if you edit the dictionary file directly in a text editor, you need to click the Reload button from the _ZipChord_ menu for the changes to be loaded. For extended characters outside of Latin alphabet to work correctly, the dictionary files need to be saved in UTF-8 encoding with BOM.

## Special Uses

Keys that activate a chord can only consist of alphanumerical keys and normally result in an expanded text that consists of one or more full words. 
But there are some special cases that deserve a mention:

### Spacebar

Spacebar can be included in chords (simply type a space in the chord, e.g. "` w`" (a space and lower-case w) to represent a **`Spacebar`**+**`W`**), number keys, and keys for comma, semicolon etc. (,./;'[]-=\\). Note that Control, Tab and other function keys cannot be used in a chord.

### Shift

The Shift key can be optionally used as part of chords. If this feature is enabled ("Allow Shift in chords" on the [["Chord detection"|menu-options#detection]] tab), use the character `+` (plus) to represent the Shift key when defining chords within the app, or directly in the dictionary file.

### Affixes

The words entered using a chord can include the following special features:

- **Suffixes**: To define suffixes that can be entered using a chord and joined to the last word, start the word definition with ~. Example: `;g  ~ing` (pressing **`;`** and **`G`** together will add "ing" to the last word).
- **Prefixes**: For prefixes, place the `~` at the end of the prefix (such as `pre~`). This will ensure there will be no space after the chord.

Note that chord detection works for suffixes and all chords will also be detected when they follow a chorded prefix even when the '_Restrict chords while typing_' is enabled.

### Special Keys in Expanded Text

Non-alphanumeric keys can be entered using expressions in curly braces: {Left}, {Right}, {Up}, {Down} to move the cursor, or {Tab}, {Backspace} and {Enter} can all be used. When using these control keys (detected by the presence of the character "{"), the expression in the expanded text is interpreted based on AutoHotkey's naming for modifiers and special keys.

See also: [[Special keys in shorthands]] 

### Combos

You can combine these features for example to create a suffix that also deletes the last letter of the previous word. (In English, this can be useful to modify verbs where you need to drop the last -e. So to write the word "having" using chords, you can use a chord for "have" and then a chord for "ing" that would be expanded to `~{Backspace}ing` -- so it acts as a suffix which removes the last character.)

See also: [[Building Dictionaries]]
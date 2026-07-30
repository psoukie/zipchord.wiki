ZipChord uses text file dictionaries to define [[chords|shortcuts#chords]] and [[shorthands|shortcuts#shorthands]] and their corresponding expanded text entries. ZipChord remembers the selected chord and shorthand dictionaries for the corresponding keyboard layouts and whether each one is enabled.

> **Notes**
> * When you run ZipChord for the first time, it will use installed dictionaries or will create empty default dictionaries.
> * New keyboard-layout inherit the dictionaries and enabled states from the active profile until you change them.
> * Select dictionaries and enable or disable them on the main window’s [[Language tab|Main-Window#language]].

Shortcut dictionaries are Tab-separated text files which define each chord or shorthand on a separate line (or row). Each entry is defined as follows:

* A sequence of key symbols (which map to the physical keys in the [[Keyboard and language settings]] window) that form the chord or shorthand.
* A Tab character which separates the shortcut from the second column.
* The expanded word or phrase that the shortcut produces.
* And optionally a second Tab character followed by a comment in the third column.

>**Notes:**
> * In chord definitions, the order of the key symbols within a chord does not matter.
> * To use Spacebar as part of a chord or a shorthand, use the space (` `) in the shortcut definition.
> * Note that blank lines (rows) and lines without a Tab are ignored so they can be used as comments.
> * The expanded text should be lowercase, unless it should be always expanded with the capitalization.
> * Use Tab as the column separator in shortcut dictionaries.

## Chord dictionaries

Entries in chord dictionaries can use simple chords or also chained chords. In chained chords, individual chords and keypresses are separated by `|` (pipe) characters in the definition. The third column can be used for comments:

```
da	day	Pressing D+A together as a chord produces 'day'
da|1	Monday	Pressing D+A followed by 1 produces 'Monday'
 y	yes	Pressing Spacebar+Y prints 'yes'. (The first character is a space) 
r|df	recipient	Pressing R on its own followed by chord D+F produces "recipient"
 w| a	Washington	Spacebar+W followed by Spacebar+A.
```

### Duplicate entries in chord dictionaries

ZipChord will notify you if two shortcuts are attempting to use the same chord sequence, such as in the following example where two words are using the chord **`W`** + **`N`**.

```
wn	win
ths	this
nw	new
```
## Reloading the dictionary

Note that when you edit the dictionary file in a text editor, ZipChord reloads the file when you save it. A ZipChord message will notify you of any conflicting shortcut definitions when you save the file during editing.

## File extensions

Save new chord dictionaries with the extension `.chords.txt` and new shorthand dictionaries with the `.shorthands.txt` extension.

## File encoding

For the dictionary files to work correctly, the files need to be saved in UTF-8 encoding. (ZipChord supports UTF-8 files both with and without BOM.)

## Special keys and use cases

Keys that activate a chord can only consist of alphanumerical keys and normally result in an expanded text that consists of one or more full words.  But there are some special cases and keys that deserve a mention:

### Spacebar

Spacebar can be included in chords. Simply type a space in the chord, e.g. "` w`" (a space and lower-case w) to represent **`Spacebar`**+**`W`**). The order of where you place the space within a chord does not matter: '`w `' and '` w`' are equivalent.

### Shift

The Shift key can optionally be used as part of chords. If this feature is enabled ("Allow Shift in chords" on the [[Detection|main-window#detection]] tab), use the character `+` (plus) to represent Shift when defining chords within the app or directly in the dictionary file.

### Affixes

The words entered using a chord can include the following special features:

- **Suffixes**: To define suffixes that can be entered using a chord and joined to the last word, start the word definition with ~. Example: `;g  ~ing` (pressing **`;`** and **`G`** together will add "ing" to the last word).
- **Prefixes**: For prefixes, place the `~` at the end of the prefix (such as `pre~`). This will ensure there will be no space after the chord.

Note that chord detection works for suffixes and all chords will also be detected when they follow a chorded prefix even when the '_Restrict chords while typing_' is enabled.

### Auto-capitalization of the following text

To force auto capitalization of the following text (in keeping with your settings for capitalizing shortcuts or all typed text), end the expansion with the `^` (caret) symbol. Example:

```
tst	"This is a test."^
```

Note: If you are combining the capitalization (`^`) with a prefix (`~`) markers in the same chord, their order does not matter.

### Special Keys in Expanded Text

Non-alphanumeric keys can be entered in the expanded text using expressions in curly braces: `{Left}`, `{Right}`, `{Up}`, `{Down}`, `{Tab}`, `{Backspace}`, and `{Enter}`.

To print curly braces, use `{{}` and `{}}` in the expanded text. To print `~` at the start or end of the expansion, use `{~}`; to print `^` at the end of an expansion, use `{^}`.

When using these special keys, the expanded text is interpreted using AutoHotkey's syntax for modifiers and special keys.

### Numeric keypad keys

ZipChord includes built-in stand-ins for printable numeric keypad keys in shortcut definitions (`⓪`..`⑨`, `⊕`, `⊖`, etc.)

See [[full reference|Keyboard and language settings#numeric-keypad-keys]]

Use these symbols directly in chord and shorthand definitions when you want to refer to numeric keypad keys.

### Combos

You can combine these features for example to create a suffix that also deletes the last letter of the previous word. (In English, this can be useful to modify verbs where you need to drop the last -e. So to write the word "having" using chords, you can use a chord for "have" and then a chord for "ing" that would be expanded to `~{Backspace}ing` -- so it acts as a suffix which removes the last character.)

### Special control keys

Control, Alt, Tab, function keys, and other non-printing keys cannot be used in ZipChord shortcuts.
A _shortcut_ is a general term that ZipChord uses for the way it makes your typing easier. The shortcuts come in two different flavors -- chords and shorthands -- but they share the same principles:

Each _shortcut_ has associated _output text_, and the pairs of shortcuts and its resulting text are defined as _entries_ in a [[shortcut dictionaries]].

Here's an example: 
```
wo	without
```

This is how we describe that the keys **W** and **O** (the "shortcut") should be replaced with the text "without".

Shortcuts can be added on the fly while you are typing using the built-in [[Assign Shortcuts|How-to-use-ZipChord#adding-new-shortcuts]] feature, or by editing the [[shortcut dictionaries]].

> ### Advanced Note
> Shortcuts are defined using printable mapping key representations from the selected [[keyboard and language settings]].

There are two types of shortcuts:

## Chords

Chords are two or more printable keys that are briefly pressed at the same time and released simultaneously. (The precise sequence in which the keys are pressed a little bit earlier or later does not matter.)

Chording is a very effective way of entering text, but because the combinations of keys have to be [[unique|shortcut-dictionaries#duplicate-entries-in-chord-dictionaries]]. Without a complex system (and a suitable physical keyboard), it would be difficult to replace all typing with chords.

While it is possible to extend or build your [[chord dictionary|shortcut-dictionaries#chord-dictionaries]] to as many entries as you like, thanks to the Zipf's law, you can gain a huge benefit even with a relatively small number of chords.

### Chained Chords

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-chained-chords.gif" width="400" alt="Chained chords animation" />

Chords can be "chained" with other chords and single key presses to produce different text based on the sequence. As shown in the animation, the chord `T`+`K` can first produce "take" and then be replaced with "taking" when followed by the chord `;`+`G`. Individual keys `1` and `0` followed by the chord `M`+`N` can produce "October".

When a chord is used in a chained chord but does not have its standalone output, ZipChord temporarily displays an ellipsis (`…`) to show that it is waiting for the next part of the chain. A valid continuation replaces the ellipsis with the completed output. Ordinary typing or punctuation cancels the pending chain and removes the ellipsis. You can also cancel it with Backspace.

If the first chord has its own standalone output, ZipChord displays its output, but a following chord can still continue the chained shortcut and replace that output.

A chained chord can consist of multiple parts—chords and individual key presses, but its last part must be a chord.

See [[chord dictionaries|shortcut-dictionaries#chord-dictionaries]] for instructions on defining chained chords. Separate the parts with `|` (pipe) characters in either a dictionary or the [[Assign Shortcuts|assign-shortcuts-window#chained-chords]] window.

## Shorthands

A shorthand is a sequence of keys which gets replaced with its output text when the keys are typed in order. (The shorthand typing has to start after a space, punctuation, or Enter, and gets expanded&mdash;depending on [[the settings|main-window#detection]]&mdash;when another space or punctuation is typed).

Shorthands use regular typing instead of simultanous key presses. ZipChord comes with a dictionary of predefined shorthands based on a list of 5,000 most common English words.

### Read Next

[[Shortcut Dictionaries]]
A _shortcut_ is a general term that ZipChord uses for the way it makes your typing easier. The shortcuts come in two different flavors -- chords and shorthands -- but they share the same principles:

Each _shortcut_ has a corresponding _expanded text_, and the pairs of shortcuts and expanded text are defined as _entries_ in a [[shortcut dictionaries]].

Here's an example: 
```
wo	without
```

This is how we describe that the keys **W** and **O** (the "shortcut") should be replaced with the expanded text "without".

Shortcuts can be added on the fly while you are typing using the built-in [[Add or Edit Shortcut|How-to-use-ZipChord#adding-new-shortcuts]] feature, or by editing the [[shortcut dictionaries]].

> ### Advanced Note
> Shortcuts are defined using printable mapping key representations from the selected [[keyboard and language settings]].

There are two types of shortcuts:

## Chords

Chords are two or more printable keys that are briefly pressed at the same time and released simultaneously. (The precise sequence in which the keys are pressed a little bit earlier or later does not matter.)

Chording is a very effective way of entering text, but because the combinations of keys have to be [[unique|shortcut-dictionaries#duplicate-entries-in-chord-dictionaries]]. Without a complex system (and a suitable physical keyboard), it would be difficult to replace all typing with chords.

While it is possible to extend or build your [[chord dictionary|shortcut-dictionaries#chord-dictionaries]] to as many entries as you like, thanks to the Zipf's law, you can gain a huge benefit even with a relatively small number of chords.

### Chained Chords

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-compound-chords.gif" width="408" alt="Dynamic chained chords animation" />

Chords can be 'chained' with other chords and key presses to produce different text based on the sequence. For example, typing `R` followed by a chord `D`+`F` could produces "recipient", or (as in the animation) a chord `T`+`K` followed by chord `;`+`G` first prints "take" and then changes it to "taking".

See [[chord dictionaries|shortcut-dictionaries#chord-dictionaries]] on how to define the chained chords. The same space-separated definitions can be used in the [[Add or Edit Shortcut|add-or-edit-shortcut-window#chained-chords]] window.

## Shorthands

A shorthand is a sequence of keys which gets replaced with its expanded text when the keys are typed in order. (The shorthand typing has to start after a space, punctuation, or Enter, and gets expanded&mdash;depending on [[the settings|main-window#detection]]&mdash;when another space or punctuation is typed).

Shorthands use regular typing instead of simultanous key presses. ZipChord comes with a dictionary of predefined shorthands based on a list of 5,000 most common English words.

### Read Next

[[Shortcut Dictionaries]]
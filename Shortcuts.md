A _shortcut_ is a general term that ZipChord uses for the way it makes your typing easier. The shortcuts come in two different flavors -- chords and shorthands -- but they share the same principles:

Each _shortcut_ has a corresponding _expanded text_, and the pairs of shortcuts and expanded text are defined as _entries_ in a [[shortcut dictionaries]].

Here's an example: 
```
wo	without
```

Shortcuts can be added either on-the-fly as you are typing using the built-in [[Add Shortcut|How-to-use-ZipChord#defining-new-shortcuts]] feature, or by editing the [[shortcut dictionaries]].

This is how we describe that the keys **W** and **O** (the "shortcut") should be replaced with the expanded text "without".

> ### Advanced Note
> All shortcuts must be defined using only unmodified printable keys. This means that (to give an example on an English keyboard layout) if we wanted the character "@" as part of the shortcut where **M** and **@** would have an expanded text of our email address), the shorthand would be as follows: 
>
> ```
> m2	me@domain.net
> ```
>
> This means, we use the unmodified key for "@" which is **2**. While typing, the Shift key can be used to either capitalize the expanded text of a chord, or as its own special key (depending on the [[setting|main window#detection]]).

There are two types of shortcuts:

## Chords

Chords are two or more alphanumerical keys that are briefly pressed at the same time and released simultaneously. (The precise sequence in which the keys are pressed a little bit earlier or later does not matter.)

Chording is a very effective way of entering text, but because the combinations of keys have to be [[unique|building-dictionaries#chords]]. Without a complex system (and a suitable physical keyboard), it would be difficult to replace all typing with chords.

While it is possible to extend or [[build your chord dictionary|building-dictionaries#chords]] to as many entries as you like, thanks to the Zipf's law, you can gain a huge benefit even with a relatively small number of chords.

### Chained Chords

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-compound-chords.gif" width="408" alt="Dynamic chained chords animation" />

Chords can be 'chained' with other chords and key presses to produce different text based on the sequence. For example, typing `R` followed by a chord `D`+`F` could produces "recipient", or (as in the animation) a chord `T`+`K` followed by chord `;`+`G` first prints "take" and then changes it to "taking".

See [[chord dictionaries|shortcut-dictionaries#chord-dictionaries]] on how to define the chained chords. The same space-separated definitions can be used in the [[Add Shortcut|add-shortcut-window#chained-chords]] window.

## Shorthands

A shorthand is a sequence of keys which gets replaced with its expanded text when the keys are typed in the same order as a separate word (this means starting and -- [[depending on the settings|main-window#detection]] -- also ending with a space or punctuation).

Even though a shorthand is a bit less effective than a chord, the fact that all keys don't need to be pressed simultaneously and different combinations of the same keys are unique makes shorthands more flexible. 

ZipChord comes with a dictionary of predefined shorthands based on a list of 5,000 most common English words.

### Read Next

[[Shortcut Dictionaries]]
## Typing with ZipChord Shortcuts

<img align="right" src="https://raw.githubusercontent.com/wiki/psoukie/zipchord/images/zipchord-demo-border.gif" width="500" alt="Example of inputting text using ZipChord" />

With ZipChord, you can type normally using individual keystrokes as usual and combine them with defined shortcuts. ZipChord uses two types of shortcuts: chords and shorthands. You can see both of them in action with the keyboard presses visualized.

## Demo

In the example on the right, you see several features of ZipChord in action. (Note that the window at the top was added to illustrate which keys are being pressed, and is not part of ZipChords normal interface.)

1. Two or more keys pressed at the same time form a [[chord|shortcuts#chords]]. ZipChord will replace the chord with its corresponding expanded text. You can see this in action in the words "can," "some," "of," and "most" here. 
2. Finally, [[shorthands|shortcuts#shorthands]] such as "qckl" and "frqntl" are typed normally and ZipChord uses a pre-defined dictionary to expand them.
3. When you type out a word normally that could also be entered using a shortcut, ZipChord can show you a hint. (In this example, it appears in the on-screen display in green.) The frequency and appearance of hints can be customized on the [[Hints tab|Main Window#hints]].

To make the experience better, ZipChord uses smart spaces to add (or dynamically remove) smart spaces around punctuation and between words -- whether they were typed normally or using chords -- and to capitalize words. (The exact behavior can be customized on the [[Output tab|Main Window#output]].

You can also look through the [[dictionaries|shortcut-dictionaries]] to get a sense of how the default dictionaries work.

You can also turn the chord and shorthand recognition on and off on the main tab [[Dictionaries|Main Window#dictionaries]].

## Adding New Shortcuts

<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-add-shortcut.png" alt="ZipChord's Add Shortcut window" />

To create a new shortcut, you can select the word or text you want to define a shortcut for and press and hold **Ctrl+C** until the "[[Add Shortcut|add-shortcut-window]]" dialog appears. (This also lets you see any existing shortcuts for this word.)

To define the shortcut, type the individual keys (without Shift) into the Chord or Shorthand text box and click the corresponding **Save** button or press Enter. Your new shortcut will be ready to use straight away.

> **Tips**
> * You can open the Add Shortcut window without any text selected and fill out the expanded text yourself.
> * See [[Add Shortcut window]] for more details and additional tips about adding shortcuts.

## Summary

* [[Chords|shortcuts#chords]] are several keys pressed at the same time which type out whole words (or [[prefixes and suffixes|shortcut-dictionaries#affixes]]). To use the chord, press the keys that make up the chord at the same time and release them. You can configure the [[sensitivity|Main Window#detection]] of chord recognition and also the automatic behavior for [[spaces and capitalization|Main Window#output]].

* [[Shorthands|shortcuts#shorthands]] are entered normally like standalone words, and when you complete the shorthand by pressing a space or punctuation, it gets expanded to its full word.

* Press and hold **Ctrl+C** to define new chords and shorthands. You can first select the word(s) you want the shortcut to expand to.

> **Tips**
> * Outside of using automatic capitalization and pressing Shift together with chords, you can also capitalize the following chord by pressing and releasing Shift before using the chord.
> * Shorthands are ignored right after you move a caret to a new place to avoid unexpected words being printed out. Briefly pressing Shift also enables the shorthand recognition (without automatically capitalizing the word). 

### Read Next

Reference for [[main ZipChord window|Main Window]]
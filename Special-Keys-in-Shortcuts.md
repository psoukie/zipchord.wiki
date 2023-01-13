> _This is an advanced topic_

It is possible to define special keys (non-alphanumeric keys) to be detected and used in chords using a special notation that is used in the [[Keyboard and Language Settings]] under "All keys".

To include these, use either `{special_key:symbol}` or `{special_key=symbol}` where the _special_key_ is an AutoHotkey code of the key (such as "F1" or "PrintScreen") and the _symbol_ is the character of how it's recognized in chord dictionaries (such as "|" or "*").

The difference between the two notations is that the first one with `:` as a separator does not hijack the key's functionality (so you should choose special keys that do not trigger unwanted functions in your editor/environment). The notation with `=` as a separator causes the special key to be bypassed (so you can no longer use it while using the modified layout).

## Example
Let's imagine we want to recognize keys **F1** and **Print Screen** in chords, and do it in a way that blocks the standard function of F1 but does not interfere with Print Screen. To do this, in this example we will choose to represent F1 in chord dictionaries as `*` (asterisk) and Print Screen as `|` (pipe).

> **Note:** Other characters that do not conflict with basic keys could also be used, such as `(` or `)`.  But `{`,`}`, `+`and `:` are reserved.)

1. Open the ZipChord menu, click on **Customize** button under "Keyboard and language" on the General tab.
2. Under your chosen setting, in the "Locale settings" section, include `{F1=*}` and `{PrintScreen:|}` in the **All keys** field. For example (in US English layout):
```
{F1=*}`1234567890{PrintScreen:|}-=qwertyuiop[]\asdfghjkl;'zxcvbnm,./
```
(The order in which the keys are defined doesn't matter. We are just telling ZipChord that `F8` will masquerade as `*` and Print Screen as `|`.)

3. Click **Save Changes** and **Close**.
4. Click **Edit** next to the chord dictionary and define entries that use these keys, for example:
```
*s	Your Signature	F1 + S will output "Your Signature"
|df	dumbfounded	Triggered by chord PrintScreen + D + F
```

> **Notes:**
> - You can use the special keys you defined this way also when creating new chords when you select the desired text while typing and hold **Ctrl-C**.
> - Special keys can also be used in shorthands but invisibly -- when you press the key, there will be no output, even though it will be registered and interpreted as part of the shorthand.
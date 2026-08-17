<img align="right" src="/psoukie/zipchord/wiki/images/zipchord-assign-shortcuts.png" alt="ZipChord's Assign Shortcuts window" width="400" />

The **Assign Shortcuts** window lets you view, add, change, or remove the chord and shorthand assigned to specific output text in the active dictionaries.

You can open the window in two ways:

* Press both Shift keys together to open the [[command menu]], then select **Assign shortcuts**.
* Right-click ZipChord's [[tray icon menu]], then select **Assign shortcuts**.

If text is selected when you open the window, ZipChord copies the selection—without surrounding spaces—into the **Output text** box. Otherwise, you can enter the desired output text manually. You can also enter [[special keys|shortcut-dictionaries#Special-Keys-in-Expanded-Text]] as part of the output text.

Changing the output text switches the window to the shortcuts assigned to that text. (This does not rename or otherwise change the output text of an existing dictionary entry.)

The **Chord** and **Shorthand** sections show the shortcut currently assigned to the output text in the two active dictionaries. If none is assigned, the section indicates that you can add one. In the screenshot, a new chord is being defined while the existing shorthand remains assigned.

### Adding a Shortcut

Enter a new shortcut in the appropriate **Chord** or **Shorthand** box, then select **Add** or press Enter. Type the shortcut using the key symbols from the active [[keyboard and language settings]], without Shift, dead keys, or other modifier keys.

ZipChord indicates if the shortcut is valid and is not already assigned to other output text. If so, the shortcut can be added to the active dictionary and can be used immediately.

### Changing or Removing a Shortcut

To replace an assigned shortcut, edit it and select **Change** or press Enter. This changes the shortcut while keeping it assigned to the same output text.

Select **Remove** to delete the displayed chord or shorthand assignment from its active dictionary. The other type of shortcut is not affected.

### Shortcut Validation

When ZipChord's compiled library is available, shortcut conflicts and other problems are shown below the shortcut as you type. Otherwise, ZipChord performs the same checks when you select **Add** or **Change**.

### Chained Chords

You can assign [[chained chords|shortcuts#chained-chords]] by separating their individual chords or key presses with `|` (pipe) characters. For example, `ab|c|de` defines a three-part chain. A chained shortcut must end with a chord of at least two keys.

See [[chord dictionaries|shortcut-dictionaries#chord-dictionaries]] for more examples and details.

## Editing the Dictionaries

For bulk changes, or to change the output text of an existing entry, open the relevant dictionary for [[editing|Main-Window#language]]. Refer to [[shortcut dictionaries]] for details about the dictionary format.

### Read Next

[[Tray icon menu]]

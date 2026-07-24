ZipChord keeps its application settings in the user’s AppData folder. The selected chord and shorthand dictionaries are associated with the keyboard and language profile, togehter with whether each dictionary is enabled. These application settings can be saved into configuration files, loaded on demand, or combined with a mapping file to switch automatically based on the active keyboard layout and active window.

> **Advanced Note**
> When a configuration uses automatic keyboard-layout switching, it shares ZipChord’s normal per-layout keyboard, punctuation, and dictionary profiles. Changing the Windows keyboard layout therefore changes the active profile and dictionaries. A configuration that uses a fixed layout instead stores its own keyboard and language profile, including its dictionaries.

Configurations are currently supported only through command-line options.

This page gives an overview of the command-line options and an example of how to configure automatic switching.

## Command Line Options

The following options are available with ZipChord already running. Simply run a command such as `zipchord pause` from a Command Prompt. (Make sure that the ZipChord executable is in the current folder or included in the path.)

### Save and Load

`zipchord {save|load} <configuration_file>` - saves the current settings to a configuration file or loads settings from one.

> **Notes**
> - If no path is specified, the configuration files are saved to (or loaded from) ZipChord’s dictionary directory. Depending on your installation choices, this is typically either the Documents/ZipChord folder or the folder containing the ZipChord executable.
> - After saving or loading a configuration file, its name is shown in the title of ZipChord’s main window. This is a reminder that subsequent application-setting changes made through the main window will be stored in that configuration file.
> - A configuration using a fixed layout includes its own keyboard and language profile. A configuration using automatic layout switching uses the normal shared profile for whichever Windows keyboard layout is active.
> - The default `.ini` extension can be omitted when specifying a configuration file with these commands and in mapping files.

### Pausing ZipChord

`zipchord {pause|resume}` - pauses or resumes ZipChord. This command is equivalent to pausing ZipChord using the button in the main UI, the tray icon menu, or the [[command menu]].

### Automated configuration switching

`zipchord follow <mapping_file>` - loads a mapping file that defines which configuration should be active for each combination of Windows keyboard layout and application window title. ZipChord uses the first matching entry. See below for the mapping-file format.

### Mapping file

The mapping file is a Tab-delimited text file with three entries on each line:

1. **Keyboard layout** — the Windows keyboard layout name, or `*` to match any layout.
2. **Window title** — a pattern matching the active window title. The pattern accepts `*` as a wildcard for any number of characters, including zero.
3. **Configuration file** — the configuration to load.

Configuration filenames in the third column are interpreted relative to the directory containing the mapping file. You can instead provide an absolute path. The `.ini` extension can be omitted.

By default, the mapping file should use the `.txt` extension. The extension can be omitted from the `zipchord follow` command. Lines with fewer than three non-empty Tab-delimited columns are ignored, which allows plain text without Tabs to be used as comments. Content in additional columns is also ignored.

Example mapping file (columns are separated with Tab characters):
```
The following mappings select configurations by layout and window. This line is ignored as a comment.

United States-Dvorak	* Visual Studio Code	dvorak-relative
*	*Excel*	excel
*	*	default	Entries are checked from top to bottom; this is the fallback.
```

In this example, `dvorak-relative.ini`, `excel.ini`, and `default.ini` are looked up in the same directory as the mapping file. The first entry applies only when the active layout is `United States-Dvorak` and the window title ends in ` Visual Studio Code`. The last entry matches every remaining layout and window.

### Restoring normal behavior

`zipchord restore` - returns ZipChord to its normal settings and per-layout profiles stored in the AppData folder.

### Read Next

If you need additional control over ZipChord, you can use the [[Test Automation Console]].

What we type is often personal and sensitive. ZipChord is designed to keep this information on your computer.

## Typed text

ZipChord must examine recent key presses to recognize chords and shorthands. It normally keeps up to 11 recent input items in memory. An item represents a key press. An item with a recognized shortcut also includes its expanded text while it is in memory. ZipChord may keep more items while it is processing overlapping keys or waiting for the rest of a chained chord.

In normal use, this temporary typing history is not saved to a file or sent over a network. The optional typing-efficiency score keeps track of only how each of the last 100 entries was made, not their text.

## Internet access

ZipChord does not send your typed text or settings over the internet or a local network. It can check GitHub for a newer release, but it does not download or install updates automatically. It connects elsewhere only when you choose to open a web page or download a dictionary.

## AutoHotkey and open source

ZipChord is built mainly with [[AutoHotkey|https://www.autohotkey.com/]], an open-source Windows automation tool. Official ZipChord releases include the AutoHotkey runtime needed to run the app. If you run ZipChord from source, install AutoHotkey v1.1 from a source you trust.

ZipChord is also open source, so anyone can review how it handles input and network access.

## Security concerns

For supported versions and how to report a security concern, see the
 [Security Policy](https://github.com/psoukie/zipchord/security/policy).

### Read Next

[[Installation]]

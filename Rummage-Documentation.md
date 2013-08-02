# Table of Contents
- [About](Rummage-Documentation#about)
- [Feature List](Rummage-Documentation#feature-list)
- [Installation](Rummage-Documentation#installation)
- [General Use](Rummage-Documentation#general-use)
- [Building](Rummage-Documentation#building)
    - [Dependencies](Rummage-Documentation#dependencies)
    - [OSX](Rummage-Documentation#osx)
    - [Windows](Rummage-Documentation#windows)
    - [Linux](Rummage-Documentation#linux)
- [Credits](Rummage-Documentation#credits)

# About
Rummage is a grep like search utility that is cross platform for Windows, OSX, and Ubuntu (may work for other distros, but only Ubuntu is tested).  It is coded in Python and uses WxPython 2.9 (but appears to work with 2.8 as well).  The regex engine used is Python's [re](http://docs.python.org/2/library/re.html) module with a wrapper that allows help with some unicode searches.

# Feature List
- Regex and literal search
- Toggle dotall in regex
- Toggle case sensitivity in all searches
- Force search using UTF-8 encoding on all files
- Control whether search also aggregates line context, just gets match count, or just does a boolean match on the file
- Ability to save and load commonly used searches
- Ability to search for unicode properties using `[\p{Ll}\p{Lu}]` and `\p{Ll}\p{Lu}`
- Open matched file in editor of choice (at row and col if editor supports it via command line and context is enabled)
- Test regex using the built-in regex tester
- Limit search of files by wild cards or by regex
- Exclude folders by wild cards or by regex
- Limit search based on file sizes
- Limit search based on creation or modification times of file
- Control whether subfolders are searched
- Control whether files deemed as binary (or not of a recognized encoding) are searched
- Control whether hidden files are searched
- Export search results to HTML or CSV for later use
- Windows notifications, Growl notification (Windows and OSX only), and Notify OSD support (Linux only; currently not when app is compiled)
- Configurable to be run as a single-instance app or multi-instance app
- Ability to hide limit options if you have set them and do not wish to change them often
- Search ASCII, UTF8, UTF16 (poor detection without BOM), UTF32 with BOM (haven't really tested this), Latin-1, maybe cp1252 (Assuming it can rule out Latin-1), and it will search for ASCII strings in binary files if binary file option is enabled

# Installation
TODO

# General Use
Rummage is pretty easy to use:

- select your directory to search (you can also enter a file name):
- configure search options and search limiting options
- press search

You can search in regex or literal.

"Files which match" and "Exclude dirs" settings can be configured with regex or wildcard searches. When using wildcard searches, you can add entries that are separated with `|` to have multiple entires. You can add wildcard entries that start with `-` to do the opposite: `*.*|-*.txt` would search all files, but exclude txt files.

Rummage will keep a history of your last configuration between sessions.  It will also keep a history of the last 20 configurations of search, file search, etc.

Rummage has the ability to save and load commonly used regex.  It also has a simple regex tester to help you sort out complicated regex.

It displays results in two ways:

- Files: Lists the files with matches and some of the file attributes.  Double clicking an entry will open the file at the first match instance in your editor (if you have configured Rummage to use your editor).
- Content: Lists the line numbers on which the match was found, number of matches on line, and the content of said line.  Double clicking will open the match at the line in your editor (if you have configured Rummage to use your editor).

# Building
After building, binaries will be found in the `dist` folder in your project.

## Dependencies
- Python 2.7.3 or later (if using portable python on windows, you should tick to 2.7.3.1 since Pyinstaller is not compatible with later ones)
- WxPython 2.9.4 or very close to (WxPython 2.8 does technically seem to work and has been tried on Linux with very minor side effects, but may exhibit other side effects on other platforms)
- Place pyinstaller 2.0 dev repo inside the rummage repo: https://github.com/pyinstaller/pyinstaller and ensure the folder is named as `pyinstaller`
- Must have PyWin32 on Windows
- Growl if growl notifications are desired (but not needed for building)

### OSX
#### Notes:
- Update OSX python to at least 2.7.3 (built-in OSX python seems incomplete and did not work with pyinstaller...at least when I initially tried.  Upgrading doesn't hurt).  I think I just downloaded the Python 2.7.3 dmg installed and changed the PATH to point to the new version after installation (don't quite remember the details now; should update with more specific instructions).

#### Build:
`python build.py -c Rummage`

### Windows
#### Notes
- Use Python version 2.7.3.1 or hopefully later (if using portable python, use 2.7.3.1 only.  Pyinstaller seems to not work with later versions.)
- Should have wxpython 2.9.4.0 (Portable Python 2.7.3.1 comes with a slightly older 2.9.X verison, but it seems compatible)
- Must have PyWin32 on Windows

#### Build:
`python build.py -c Rummage` or `python build.py -cp Rummage` if using portable python

### Linux
#### Notes
- Notify OSD support is lost when compiling.  There seems to be a dependency issue currently when trying to include Ubuntu's `pynotify` module that taps into Notify OSD
- WxPython 2.8 and 2.9 have been tested on Ubuntu, but 2.9.4 is recommended
- Tested only on Ubuntu 12.04, 12.10

#### Build:
`python build.py -c Rummage`

# Credits
- [alrusdi](https://github.com/alrusdi) for Russian Translations, feature ideas, help with linux bring-up, and bug-catching
- [GNTP Python Library](https://github.com/kfdm/gntp/) which makes growl notifications possible
- [Sorttable Javascript library](http://www.kryogenix.org/code/browser/sorttable/) which makes sortable columns in HTML export possible
- [WxPython GUI library](http://www.wxpython.org/) for the GUI framework
- [Pyinstaller](http://www.pyinstaller.org/) which allows for the compiled binaries
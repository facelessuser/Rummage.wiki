# Table of Contents
- [About](Rummage-Documentation#about)
- [Feature List](Rummage-Documentation#feature-list)
- [Installation](Rummage-Documentation#installation)
    - [Releases](Rummage-Documentation#releases)
    - [Manual](Rummage-Documentation#manual)
    - [Extras](Rummage-Documentation#extras)
- [General Use](Rummage-Documentation#general-use)
    - [Searching](Rummage-Documentation#searching)
    - [Configuring Search](Rummage-Documentation#configuring-search)
        - [Regex Search](Rummage-Documentation#regex-search)
        - [Case-Sensitivity](Rummage-Documentation#case-sensitivity)
        - [Dot Matches Newline](Rummage-Documentation#dot-matches-newline)
        - [Match Modes](Rummage-Documentation#match-modes)
        - [Force UTF-8 Search](Rummage-Documentation#force-utf-8-search)
    - [Limiting Search](Rummage-Documentation#limiting-search)
        - [File Patterns](Rummage-Documentation#file-patterns)
        - [Exclude Folders](Rummage-Documentation#exclude-folders)
        - [Limit by File Size](Rummage-Documentation#limit-by-file-size)
        - [Limit by File Times](Rummage-Documentation#limit-by-file-times)
        - [Subfolders](Rummage-Documentation#subfolders)
        - [Hidden Files](Rummage-Documentation#hidden-files)
        - [Binary files](Rummage-Documentation#binary-files)
    - [Regex Help](Rummage-Documentation#regex-help)
        - [Test Regex](Rummage-Documentation#test-regex)
        - [Save Regex](Rummage-Documentation#save-regex)
        - [Load Regex](Rummage-Documentation#load-regex)
    - [Hiding the Limit Panel](Rummage-Documentation#hiding-the-limit-panel)
    - [Export Search Results](Rummage-Documentation#export-search-results)
- [Preferences](Rummage-Documentation#preferences)
    - [Editor](Rummage-Documentation#editor)
    - [Single Instance](Rummage-Documentation#single-instance)
    - [Enable Debug Logging](Rummage-Documentation#enable-debug-logging)
    - [Change Languages](Rummage-Documentation#change-languages)
    - [Notifications](Rummage-Documentation#notifications)
    - [History](Rummage-Documentation#history)
- [Command Line Arguments](Rummage-Documentation#command-line-arguments)
- [Building](Rummage-Documentation#building)
    - [Dependencies](Rummage-Documentation#dependencies)
        - [Building on OSX](Rummage-Documentation#building-on-osx)
        - [Building on Windows](Rummage-Documentation#building-on-windows)
        - [Building on Linux](Rummage-Documentation#building-on-linux)
- [Credits](Rummage-Documentation#credits)

Documentation here is outdated.  See readme for new documentation link.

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
## Releases
Download the latest [release](https://github.com/facelessuser/Rummage/releases) for your platform and install.

## Manual
Download this repo and run the Rummage.py script directly or build yourself and install where you like.

## Extras
### Context Menu
Windows installer automatically installs the context menu.

OSX provides a zip file with instructions

Linux (work in progress)

If a manual install was performed, the repo provides context menu support in zip files under the `extra` folder.  Just unzip and follow the included instructions.

### Additional Languages
TODO when finally completed

# General Use
Configure the search, press the search button, and the results will be loaded in the appropriate tabs.  Result data are output in two ways:

- **Files**: Lists the files with number of matches and some of the file attributes.  Double clicking an entry will open the file at the first match instance in your editor (if you have configured Rummage to use your editor).
- **Content**: Lists the line numbers on which the match was found, number of matches on line, and the content of said line.  Double clicking will open the match at the line in your editor (if you have configured Rummage to use your editor).

## Searching
Browse for a folder in the `where` input and enter a search phrase in the `what` input.  Afterwards, press the `search` button or you can press `enter`.  If a single file is all that is to be searched, that file path can be entered in the `where` path as well.

## Configuring Search
### Regex Search
To use regex search, check the `Search with regex` checkbox.

### Case-Sensitivity
To configure case sensitivity, check the `Search case-sensitivity` checkbox.

### Dot Matches Newline
In regex search, to have the dot match newlines, check the `Dot matches newline` checkbox.

### Match Modes
If context of each line is not desired or needed, check the `Count only` checkbox to only get the match count, or check the `Boolean match` checkbox to look for first match only in a file.  These will increase the speed of the search.

### Force UTF-8 Search
When searching the files, the content of the files can be forced to be searched as UTF-8 by selecting the `Treat all as UTF-8` checkbox.  Any chars that are unrecognized will be replaced.

## Limiting Search
### File Patterns
The files to be searched can limited by configuring the file search pattern in the `Files which match` input.  By default it uses a wild card pattern search.  If a certain file pattern is to be excluded in wild card mode, the pattern can be preceded with a `-` symbol.  For example, the following pattern will search all file extensions except `.txt` files: `*.*|-*.txt`. If a regex file pattern is desired, the `Regex` checkbox can be selected.

### Exclude Folders
When searching a directory tree, folders matching a pattern can be ignored using the `Exclude folders` input.  By default, the `Exclude folders` input uses wild card mode. If a certain file pattern is to be excluded in wild card mode, the pattern can be preceded with a `-` symbol.  If a regex file pattern is desired, the `Regex` checkbox can be selected.

### Limit by File Size
The search can also be limited by the size of the file.  Just enter a size in KB in the `Size is` input, and select whether files should be `greater than`, `equal to`, or `less than` the entered size.

### Limit by File Times
Searches can also be limited by the file creation time and file modification time.  Enter a date in time in the appropriate date picker and time picker controls for the `Modified` or `Created` inputs.  Then select whether the file time should be `after`, `on`, or `before` the selected data and time.

### Subfolders
When performing searches, subfolders can be ignored or searched by toggling the `Include subfolders` checkbox.

### Hidden Files
Hidden files can be ignored or searched by toggling the `Include hidden` checkbox.

### Binary Files
Search binary files by toggling the `Include binary files` checkbox.

## Regex Help
### Test Regex
Sometimes when creating complex regex, it can be helpful to test the regex pattern.  Simply press the `Regex Tester` button, and a regex tester window will open.  Enter in some test text in `Text` box and enter the regex expression in the `Regex Input` box.  The case-sensitivity and whether the dots match newlines can be configured by toggling the appropriate checkbox.

### Save Regex
Search patterns that are frequently used can be saved by pressing the `Save Search` button.  Just enter a name that the pattern will be known by and press the `Save` button in the dialog, and the search will be saved.

### Load Regex
To load saved search patterns, press the `Load Search` button.  The saved searches can be managed in the load dialog.  Saved searches can be removed or loaded from the dialog.

## Hiding the Limit Panel
For some, the `Limit Search` panel might be change very infrequently, and it might be desirable to hide the `Limit Search` panel. Under `View` in the menu the panel can be shown/hidden by selected the `Show Limit Search Panel` or `Hide Limit Search Panel` respectively.

## Export Search Results
To export the search results for use later, go to the `File->Export` in the menu and select the desired output format.  The current available export options are `HTML` and `CSV`.

# Preferences
## Editor
Click the `Change` button to bring up a the editor preference dialog.  Select the editor to use, and then add the arguments to feed the editor.  Use the following syntax to respectively set the file, line number, and column: `{$file}`, `{$line}`, `{$col}`.

## Single Instance
To launch the application as a single instance application, ensure the `Single instance` checkbox is set.  This will make sure that all new instances of the application will only allow one instance of the application.  If a second instance is launched while single instance mode is enabled, the second instance will send the file argument (if set) to the first instance, and close.

## Enable Debug Logging
In order to enable debug level logging, enable the `Enable debug logging` checkbox.  Use the `Show Log` button to show the log.

## Change Languages
To change the language used for buttons and labels etc., set the language to the desired language.

## Notifications
When a search completes, a notification is sent to the user to alert them the search has completed.  This can be enabled/disabled by toggling the `Notifiaction Popup` checkbox.  To toggle the notification sound, use the `Alert Sound` checkbox.

Windows can use the native balloon tips or Growl if it is installed.  OSX uses Growl if installed.  Ubuntu uses Notify OSD (the native notification for Ubuntu).

## History
Rummage keeps a history of searches patterns, search locations, file search patterns, and folder exclude patterns for the user to reuse.  These can be cleared in the preference dialog by clicking the `Clear` button under the `History` section.

# Command Line Arguments
```
  --show_log, -l                           Open log on startup
  --searchpath SEARCHPATH, -s SEARCHPATH   Path to search.
  --regextool, -r                          Open just the regex tester.
```

# Building
After building, binaries will be found in the `dist` folder in your project.

## Dependencies
- Python 2.7.3 or later (if using portable python on windows, you should tick to 2.7.3.1 since Pyinstaller is not compatible with later ones)
- WxPython 2.9.4 or very close to (WxPython 2.8 does technically seem to work and has been tried on Linux with very minor side effects, but may exhibit other side effects on other platforms)
- Place pyinstaller 2.0 dev repo inside the rummage repo: https://github.com/pyinstaller/pyinstaller and ensure the folder is named as `pyinstaller`
- Must have PyWin32 on Windows
- Growl if growl notifications are desired (but not needed for building)

### Building on OSX
#### Notes:
- Update OSX python to at least 2.7.3 (built-in OSX python seems incomplete and did not work with pyinstaller...at least when I initially tried.  Upgrading doesn't hurt).  I think I just downloaded the Python 2.7.3 dmg installed and changed the PATH to point to the new version after installation (don't quite remember the details now; should update with more specific instructions).

#### Build:
`python build.py -c Rummage`

### Building on Windows
#### Notes
- Use Python version 2.7.3.1 or hopefully later (if using portable python, use 2.7.3.1 only.  Pyinstaller seems to not work with later versions.)
- Should have wxpython 2.9.4.0 (Portable Python 2.7.3.1 comes with a slightly older 2.9.X verison, but it seems compatible)
- Must have PyWin32 on Windows

#### Build:
`python build.py -c Rummage` or `python build.py -cp Rummage` if using portable python

### Building on Linux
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
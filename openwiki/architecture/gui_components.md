---
type: architecture_gui_components
title: GUI Components
description: Overview of the GUI structure, including panels, dialogs, and frames defined in easy_abc.py and other GUI-related files.
tags: [architecture, gui, components]
---

# GUI Components

EasyABC's graphical user interface is built using wxPython and follows a notebook-based layout where different functionalities are organized into panels within a main notebook. Additionally, various dialogs and frames are used for specific tasks.

## Main Notebook (`MyNoteBook`)

The central container for most of the application's panels is the `MyNoteBook` class, which inherits from `wx.Notebook`. It contains the following panels:

- **ABC File Settings** (`AbcFileSettingsFrame`) - For setting ABC file headers and options.
- **Chord Play** (`MyChordPlayPage`) - For configuring chord playback.
- **Voice** (`MyVoicePage`) - For voice/instrument settings.
- **ABC Search** (`AbcSearchPanel`) - For searching within ABC tunes.
- **Music XML** (`MusicXmlPage`) - For MusicXML import/export options.
- **abcm2ps Settings** (`MyAbcm2psPage`) - For configuring the abcm2ps tool.
- **Color Settings** (`ColorSettingsFrame`) - For customizing colors used in the score display.

## Dialogs

EasyABC uses several dialogs for user interaction and configuration:

- **MIDI Settings** (`MidiSettingsFrame`) - Configures MIDI input and output devices.
- **MIDI Options** (`MidiOptionsFrame`) - Additional MIDI-related options.
- **Error** (`ErrorFrame`) - Displays error messages.
- **About** (`AboutFrame`) - Shows application information and credits.
- **Incipits** (`IncipitsFrame`) - Generates and displays incipits (musical previews) of tunes.

## Frames

In addition to the main frame, EasyABC has several secondary frames:

- **MyTunesListFrame** - Displays a list of tunes in a loaded ABC file.
- **MyInfoFrame** - Shows detailed information about the current tune.
- **MyAbcFrame** - The main frame for editing ABC text (though note: the main ABC editing is actually done in the `MyNoteBook`'s context, but this frame exists for specific purposes).
- **MyMidiTextTree** - Displays MIDI events in a tree structure.

## Panels in Detail

Each panel in the notebook is responsible for a specific set of functionalities:

1. **ABC File Settings Panel** - Allows users to set global ABC file fields (like title, composer, meter, etc.) that apply to all tunes in a file.
2. **Chord Play Panel** - Configures how chords are played back (e.g., velocity, duration).
3. **Voice Panel** - Selects instruments (via MIDI program changes) for each voice in the tune.
4. **ABC Search Panel** - Provides tools to search for note sequences, text, or patterns within the ABC tunes.
5. **Music XML Panel** - Options for importing and exporting MusicXML files.
6. **abcm2ps Settings Panel** - Configures the external abcm2ps tool for rendering sheet music (e.g., paper size, fonts).
7. **Color Settings Panel** - Customizes the colors used for drawing notes, symbols, and the score background.

## Integration with Main Application

The GUI components interact with the main application as follows:

- The `MainFrame` creates the `MyNoteBook` and adds all the panels to it.
- Panels communicate with the main frame and each other through events and shared data models (e.g., the current tune).
- When a user makes changes in a panel, the panel updates the underlying data model and may trigger an update of the score display.
- The main frame handles menu events (like File -> Open) and updates the relevant panels.

## Custom Controls

EasyABC also uses some custom controls:

- **HyperTreeList** (`htl.HyperTreeList`) - Used in the FieldReferenceTree for displaying ABC fields in a tree structure.
- **Scintilla** (`wx.stc.StyledTextCtrl`) - Used for the ABC text editor with syntax highlighting.

## Look and Feel

The GUI is designed to be intuitive for musicians:
- The notebook tabs are organized logically from file settings to playback and search.
- Dialogs are modal and focused on specific tasks.
- The main frame includes a toolbar with quick access to common functions (open, save, play, transpose, etc.) and a status bar for feedback.

This modular GUI structure allows for easy extension by adding new panels to the notebook or new dialogs for additional features.
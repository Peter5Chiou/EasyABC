---
type: architecture_overview
title: EasyABC Architecture Overview
description: High-level architecture of EasyABC, including main components and data flow.
tags: [architecture, overview]
---

# EasyABC Architecture Overview

EasyABC is a desktop application for editing, playing, and converting ABC notation music files. The application follows a traditional desktop GUI architecture with a main event loop, multiple panels/dialogs for different functionalities, and integration with external command-line tools for music processing.

## Main Components

1. **Main Application Loop** (`easy_abc.py`) - Contains the `MyApp` class (derived from `wx.App`) and the main frame (`MainFrame`).
2. **GUI Framework** - Built using wxPython, with a notebook interface (`MyNoteBook`) containing various panels.
3. **Data Models** - Internal representation of ABC tunes using classes like `AbcTune`, `MidiTune`, `SvgTune`, and `AbcTunes`.
4. **Processing Threads** - Background threads for MIDI I/O, music updates, file searching, and recording.
5. **External Tools Integration** - Calls to command-line utilities like `abcm2ps`, `abc2midi`, `xml2abc`, `abc2xml`, `midi2abc`, and `nwc2xml`.
6. **Audio Playback** - Uses FluidSynth for SoundFont-based MIDI playback.

## Data Flow

1. **File Loading** - ABC files are parsed into internal tune representations (`AbcTune` objects).
2. **Editing** - Users modify tunes through the GUI, which updates the internal data models.
3. **Playback** - Tunes can be played via MIDI output or converted to audio using FluidSynth.
4. **Conversion** - Tunes can be converted to/from MusicXML and MIDI formats using external tools.
5. **Rendering** - Musical scores are rendered to SVG/PDF/PS using `abcm2ps` or internally via `svgrenderer.py`.
6. **Saving** - Modified tunes are saved back to ABC files.

## Key Technologies

- **Python 3** - Core application language
- **wxPython** - GUI toolkit
- **External Command-line Tools** - 
  - `abcm2ps` - ABC to sheet music (PS/SVG/PDF)
  - `abc2midi` - ABC to MIDI conversion
  - `xml2abc` / `abc2xml` - MusicXML to ABC conversion
  - `midi2abc` - MIDI to ABC conversion
  - `nwc2xml` - Noteworthy Composer to XML conversion
- **FluidSynth** - SoundFont-based audio synthesis
- **Scintilla** - Source code editing component (via wxStyledTextCtrl)

## Threading Model

EasyABC uses several background threads to prevent blocking the GUI:
- `MusicUpdateThread` - Updates the musical score display
- `MidiThread` - Handles MIDI input/output
- `RecordThread` - Records from MIDI input devices
- `SearchFilesThread` - Performs background file searches

## Extension Points

The application is designed to be extended through:
- Adding new panels to the main notebook
- Implementing additional file format converters
- Adding new audio backends (currently uses FluidSynth)
- Extending the ABC processing capabilities

This overview provides the foundation for understanding the more detailed component and feature documentation that follows.
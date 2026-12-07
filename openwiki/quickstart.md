---
type: quickstart
title: Quick Start
description: Entry point to the EasyABC wiki, providing a high-level overview and navigation guide.
tags: [quickstart, introduction]
---
# EasyABC Wiki Quick Start

Welcome to the EasyABC documentation wiki. This guide helps you navigate the documentation to understand the codebase, find specific components, and learn how to contribute or modify the application.

## Overview

EasyABC is an open-source ABC editor for Windows, macOS, and Linux. It is written in Python and uses wxPython for the graphical user interface. The application allows users to edit ABC notation, play tunes via MIDI, convert between ABC, MusicXML, and MIDI formats, and render sheet music.

## Main Documentation Sections

Use the links below to explore different aspects of the application:

| Topic | Description | Key Files/Components |
|-------|-------------|----------------------|
| [Architecture Overview](./architecture/overview.md) | High-level architecture of EasyABC, covering main components, data flow, and technologies used. | `MyApp`, `MainFrame`, GUI framework, data models, processing threads, external tools. |
| [Main Application](./architecture/main_application.md) | Details about the application initialization, main frame, GUI setup, helper functions, global variables, and threading integration. | `MyApp`, `MainFrame`, `start_process`, `read_abc_file`, `MusicUpdateThread`, `MidiThread`, `RecordThread`. |
| [GUI Components](./architecture/gui_components.md) | Overview of the graphical user interface structure, including panels, dialogs, frames, and custom controls. | `MyNoteBook`, `AbcFileSettingsFrame`, `MyChordPlayPage`, `MyVoicePage`, `AbcSearchPanel`, `MusicXmlPage`, `MyAbcm2psPage`, `ColorSettingsFrame`, `MidiSettingsFrame`, `MidiOptionsFrame`, `ErrorFrame`, `AboutFrame`, `IncipitsFrame`, `MyTunesListFrame`, `MyInfoFrame`, `MyAbcFrame`, `MyMidiTextTree`, `FieldReferenceTree`, `Scintilla` editor. |
| [ABC Processing](./architecture/abc_processing.md) | Details about how EasyABC processes ABC notation, including key signature detection, accidentals calculation, and tune representation. | `simple_abc_parser.py`, `AbcTune` class (`abc_tune.py`), `abc_context.py`, `abc_search.py`, `aligner.py`. |
| [MusicXML and MIDI Conversion](./architecture/musicxml_midi_conversion.md) | Explains how EasyABC converts between ABC, MusicXML, and MIDI formats using external tools and internal interfaces. | External tools: `xml2abc`, `abc2xml`, `abc2midi`, `midi2abc`, `nwc2xml`. Internal interface: `xml2abc_interface.py`. Workflows for importing/exporting MusicXML and converting to/from MIDI. |
| [Tune Data Model](./data/tune_model.md) | Describes the internal classes used to represent ABC tunes and related data: `AbcTune`, `MidiTune`, `SvgTune`, and `AbcTunes`. | `AbcTune` (in `abc_tune.py`), `MidiTune` (in `easy_abc.py`), `SvgTune` (in `easy_abc.py`), `AbcTunes` (in `easy_abc.py`). |
| [Features](./features/) | Documentation of specific user-facing features: | |
| &nbsp;&nbsp;- [Transpose and Halve/Double](./features/transpose_and_halve_double.md) | Explains the transposition and note length alteration functionality, implemented in `tune_actions.py` and `tune_elements.py`. | `tune_actions.py`, `tune_elements.py`. |
| &nbsp;&nbsp;- [ABC Assist](./features/abc_assist.md) | Describes the contextual guidance feature that helps users write ABC code. | `abc_assist_panel.py`. |
| [Development](./development/setting_up_environment.md) | Instructions for setting up a development environment to build and run EasyABC from source. | Dependencies, building from source, running the application. |
| [Reference](./reference/command_line.md) | Information about command-line arguments and usage. | Command-line options for `easy_abc.py`. |

## How to Use This Wiki

- **To understand the overall structure**: Start with the [Architecture Overview](./architecture/overview.md).
- **To learn how the application starts and initializes**: Read the [Main Application](./architecture/main_application.md) page.
- **To explore the GUI and its components**: See the [GUI Components](./architecture/gui_components.md) page.
- **To understand how ABC notation is processed internally**: Refer to the [ABC Processing](./architecture/abc_processing.md) page.
- **To learn about file format conversions**: Check the [MusicXML and MIDI Conversion](./architecture/musicxml_midi_conversion.md) page.
- **To dive into the internal data models**: Read the [Tune Data Model](./data/tune_model.md) page.
- **For specific features**: Look in the [Features](./features/) directory.
- **For development setup**: See the [Development](./development/setting_up_environment.md) page.
- **For command-line usage**: Consult the [Reference](./reference/command_line.md) page.

## Navigation Tips

- Use the sidebar (if available) or the links above to move between sections.
- Each page includes links to related topics for deeper exploration.
- Look for diagrams (Mermaid) in pages that illustrate complex flows or data models.
- Pay attention to the "Usage Throughout the Codebase" sections to see how a component is used in different parts of the application.

## Contributing

If you plan to modify the codebase, this wiki will help you locate the relevant files and understand the expected behavior. After making changes, you can verify them by running the application and checking the relevant functionality described in the wiki.

For major changes, consider updating the corresponding wiki page to reflect the new behavior.

--- 

*This wiki is generated from the EasyABC source code. For the most up-to-date information, refer to the source code itself.*
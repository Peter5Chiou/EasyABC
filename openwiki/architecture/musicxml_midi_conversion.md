---
type: architecture_musicxml_midi_conversion
title: MusicXML and MIDI Conversion
description: Details about how EasyABC converts between ABC, MusicXML, and MIDI formats using external tools and internal interfaces.
tags: [architecture, musicxml, midi, conversion]
---

# MusicXML and MIDI Conversion

EasyABC supports importing and exporting MusicXML and MIDI files, as well as converting between these formats and ABC notation. This functionality relies on a set of external command-line tools and internal Python interfaces to manage the conversion process.

## External Tools

EasyABC uses the following external tools for conversion:

- **xml2abc** - Converts MusicXML to ABC notation.
- **abc2xml** - Converts ABC notation to MusicXML.
- **abc2midi** - Converts ABC notation to MIDI.
- **midi2abc** - Converts MIDI to ABC notation.
- **nwc2xml** - Converts Noteworthy Composer (.nwc) files to XML (which can then be converted to ABC via xml2abc).

These tools are located in the `bin/` directory and are called via subprocesses.

## Internal Interface: `xml2abc_interface.py`

The `xml2abc_interface.py` module provides a Python interface to the `xml2abc` and `abc2xml` tools. It handles:

- Calling the external executables with appropriate arguments.
- Managing input and output (e.g., passing ABC or XML strings and receiving the converted output).
- Error handling (e.g., catching conversion errors and raising exceptions).
- Temporary file management (if needed).

### Key Functions

- `convert_xml_to_abc(xml_string)` - Takes a MusicXML string and returns the corresponding ABC string.
- `convert_abc_to_xml(abc_string, output_filepath=None, mxl=False, pageFormat=None, info_messages=None)` - Takes an ABC string and returns the corresponding MusicXML string. Parameters:
  * `output_filepath`: If provided, saves the XML to this file path.
  * `mxl`: Boolean flag to save as compressed MXL format.
  * `pageFormat`: List of 7 floats to set page layout (scale, page height/width, margins).
  * `info_messages`: List to capture informational messages from the conversion process.
- `xml_to_abc(filename, options, info_messages=None)` - Takes a MusicXML filename, an options object, and returns the corresponding ABC string. The options object is expected to have attributes (like u, m, c, d, n, b, v, x, p, j) that control the conversion process, such as unfolding repeats (u), including MIDI data (m), and volta bracket translation (v).

These functions may also accept file paths or file-like objects depending on the implementation.

## Conversion Workflow

### Importing MusicXML

1. User selects a MusicXML file to import.
2. The file is read as a string (or binary, depending on the tool's requirement).
3. `xml2abc_interface.convert_xml_to_abc()` is called with the XML string.
4. The resulting ABC string is parsed into an `AbcTune` object (or added to the current tune book).
5. The GUI is updated to display the new tune.

### Exporting to MusicXML

1. The current tune (or tune book) is converted to an ABC string.
2. `xml2abc_interface.convert_abc_to_xml()` is called with the ABC string.
3. The resulting MusicXML string is saved to a file or otherwise handled (e.g., displayed in a preview).

### Converting to MIDI

   1. The current tune's ABC string is used directly (no temporary ABC file is generated).
   2. The `AbcToMidi` function in `easy_abc.py` is called, which:
      - Preprocesses the ABC code to add MIDI directives (program, volume, etc.) based on user settings via `process_abc_for_midi`.
      - Calls the `abc_to_midi` function, which:
        * Does not create a temporary ABC file; instead, passes the ABC code string as input to the external `abc2midi` tool.
        * Generates a temporary MIDI file name in the cache directory (e.g., `temp<tune_id>.midi`).
        * Calls the external `abc2midi` tool via a subprocess (using `start_process` helper) with the ABC code as input and options gathered from the settings (via `add_abc2midi_options`).
        * The options include settings for chord playback, MIDI programs per voice, volume, tempo, and introduction.
        * The function captures the output and return code of abc2midi to detect success or failure.
      - If the conversion succeeds, creates a `MidiTune` object containing the ABC tune and the path to the generated MIDI file.
      - The `MidiTune` object manages the temporary MIDI file and provides a `cleanup()` method to delete it when the tune is no longer needed.
   3. The resulting MIDI data is either saved to a file (if the user chose "Save as MIDI") or passed to the MIDI playback system (FluidSynthPlayer, MPlaySMFPlayer, or WxMediaPlayer) for immediate playback.
   4. When the MIDI tune is no longer needed (e.g., when a new tune is loaded), the `MidiTune.cleanup()` method is called to remove the temporary MIDI file.

### Converting from MIDI

   1. User selects a MIDI file to import.
   2. The application attempts to convert the MIDI to ABC using either:
        a. The external `midi2abc` tool (if available and configured) via a subprocess (using `start_process` helper).
        b. If the external tool is not available or fails, the internal `midi_to_abc` function (from `midi2abc.py`) is used to convert the MIDI file to ABC string.
   3. The conversion returns an ABC string and an error message. If there is an error, it is displayed to the user via an error dialog.
   4. If the conversion is successful, the ABC string is parsed into an `AbcTune` object (by the `AbcTune` constructor) and added to the application's tune cache (specifically, the `midi_tunes` cache for MIDI-derived tunes, or the main tune book if imported as a new tune).
   5. The GUI is updated to display the new tune.

### Noteworthy Composer Import

1. User selects a .nwc file.
2. The `nwc2xml` tool is called to convert it to XML.
3. The resulting XML is then converted to ABC using `xml2abc` (via the interface).
4. The ABC is loaded as a tune.

## Integration with the Application

- The conversion functions are called from various places in the codebase, such as:
  - The `MusicXmlPage` panel (for import/export options).
  - Menu items (File -> Import MusicXML, File -> Export to MusicXML, etc.).
  - Drag-and-drop handling (if supported).
- The `easy_abc.py` module contains helper functions for starting processes and capturing output, which are used by the conversion interface and for calling tools like `abc2midi` and `midi2abc`.

### Settings Integration
The user can configure conversion options via the ABC Settings dialog (accessible from the Settings menu) or the Music XML panel.
Options such as:
  - Unfold repeats (xml2abc's `-u` option or abc2xml's repeat handling)
  - Include MIDI data (xml2abc's `-m` option)
  - Volta type (xml2abc's `-v` option)
are read from the application settings and passed to the conversion functions in `xml2abc_interface.py` when performing import or export operations.

## Error Handling

- Conversion errors (e.g., invalid XML, unsupported MIDI events) are caught and displayed to the user via error dialogs (`ErrorFrame`).
- The interface may also validate the output (e.g., checking that the conversion produced non-empty output).

## Dependencies and Portability

- The external tools are platform-specific executables (e.g., `.exe` on Windows, binaries on Linux and macOS).
- The `setup.py` or build scripts ensure that these tools are bundled with the application for distribution.
- On Linux, users may need to ensure the tools are installed and in the PATH, or they are provided in the application bundle.

## Summary

The conversion system in EasyABC abstracts the complexity of calling external tools behind a clean Python interface (`xml2abc_interface.py`) and uses consistent process management utilities. This allows the application to support multiple music formats while keeping the conversion logic separate from the GUI and core data models.
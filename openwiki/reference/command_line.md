---
type: reference_command_line
title: Command Line Interface
description: Documentation of the command-line options and usage for EasyABC.
tags: [reference, command-line, cli]
---

# Command Line Interface

EasyABC can be run from the command line with various options to perform tasks such as converting files, printing tune information, or running in a specific mode.

## Usage

The basic command to run EasyABC from the command line is:

```bash
python easy_abc.py [options] [files]
```

If you have built an executable (e.g., `EasyABC.exe` on Windows or `EasyABC` on macOS/Linux), you can run that directly.

## Options

EasyABC supports the following command-line options:

- `-h`, `--help` : Show the help message and exit.
- `-v`, `--version` : Show the program version and exit.
- `-l <language>` : Set the language for the interface (e.g., `en`, `fr`, `de`). Overrides the language setting in the configuration.
- `--no-splash` : Disable the splash screen on startup.
- `--debug` : Enable debug mode (may output additional logging information).
- `--reset-settings` : Reset all settings to default values on startup.
- `--tune-book <file>` : Open the specified ABC file as a tune book on startup.
- `--print-abc` : When opening files, print the ABC content to stdout instead of loading into the GUI.
- `--print-info` : When opening files, print information about each tune (title, key, meter, etc.) to stdout.
- `--transpose <semitones>` : Transpose all tunes by the given number of semitones (can be negative).
- `--halve-length` : Halve the length of all notes in the tunes.
- `--double-length` : Double the length of all notes in the tunes.
- `--convert-to-midi` : Convert the loaded ABC tune(s) to MIDI and save (or output) the MIDI file.
- `--convert-to-musicxml` : Convert the loaded ABC tune(s) to MusicXML and save (or output) the MusicXML file.
- `--convert-to-svg` : Convert the loaded ABC tune(s) to SVG and save (or output) the SVG file.
- `--play` : Play the loaded tune(s) using MIDI (if FluidSynth is set up).
- `--record` : Start recording from MIDI input (if set up).
- `--stop` : Stop playback or recording.

## Examples

### Open a File in the GUI

```bash
python easy_abc.py mytune.abc
```

### Print the ABC Content of a File

```bash
python easy_abc.py --print-abc mytune.abc
```

### Print Information About Tunes in a File

```bash
python easy_abc.py --print-info mytune.abc
```

### Transpose a File and Save

```bash
python easy_abc.py mytune.abc --transpose 2 --output mytune_transposed.abc
```

*Note: The `--output` option is not explicitly listed above but may be supported in some versions. Check the help output for the most current options.*

### Convert ABC to MIDI

```bash
python easy_abc.py mytune.abc --convert-to-midi --output mytune.mid
```

### Play a Tune

```bash
python easy_abc.py mytune.abc --play
```

## Notes

- When using options like `--transpose`, `--halve-length`, or `--double-length`, the modification is applied to the loaded tune(s). If you want to save the modified tune, you must specify an output file (if supported) or use the GUI to save.
- The command-line interface is primarily designed for quick operations and conversions. For full interactive editing, use the GUI.
- Not all options may be available in every version. Run `python easy_abc.py --help` to see the full list of options for your version.

## Integration with Scripts

The command-line interface allows EasyABC to be used in scripts for batch processing of ABC files. For example, you could transpose a collection of tunes or convert a batch of MusicXML files to ABC.

## Error Handling

If an error occurs (e.g., file not found, conversion failure), EasyABC will print an error message to stderr and exit with a non-zero code.

This command-line interface makes EasyABC useful not only as a desktop application but also as a tool in automated workflows for music processing.
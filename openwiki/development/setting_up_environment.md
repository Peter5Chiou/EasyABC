---
type: development_setup
title: Setting up the Development Environment
description: Instructions for setting up a development environment for EasyABC, including dependencies and how to run the application from source.
tags: [development, setup, environment]
---

# Setting up the Development Environment

This guide provides instructions for setting up a development environment for EasyABC, cloning the repository, installing dependencies, and running the application from source.

## Prerequisites

EasyABC is written in Python and requires the following:

- **Python 3.x** (the application is tested with Python 3.6 and above, but may work with earlier 3.x versions)
- **wxPython** - The GUI toolkit used by EasyABC.
- **External Tools** - For full functionality, you need the following external tools (usually provided in the `bin/` directory):
  - `abcm2ps` - For converting ABC to sheet music (PS/SVG/PDF)
  - `abc2midi` - For converting ABC to MIDI
  - `xml2abc` - For converting MusicXML to ABC
  - `abc2xml` - For converting ABC to MusicXML
  - `midi2abc` - For converting MIDI to ABC
  - `nwc2xml` - For converting Noteworthy Composer files to XML
- **FluidSynth** and **SoundFont** - For MIDI playback using SoundFonts (optional but recommended for audio playback).
- **Pygame** - Used for MIDI input (optional, for MIDI keyboard input).

## Getting the Source Code

1. Clone the repository:
   ```bash
   git clone https://github.com/seyshlien/easyabc.git
   ```
   Or download the source as a ZIP file and extract it.

2. Navigate to the repository directory:
   ```bash
   cd easyabc
   ```

## Installing Dependencies

### Python Dependencies

EasyABC primarily relies on wxPython. You can install it via pip:

```bash
pip install wxPython
```

Note: On some platforms, you may need to install additional dependencies for wxPython (e.g., GTK libraries on Linux).

### External Tools

The external tools (abcm2ps, abc2midi, etc.) are typically included in the `bin/` directory of the repository for Windows. For Linux and macOS, you may need to install them via your package manager or build them from source.

- **Linux (Ubuntu/Debian)**:
  ```bash
  sudo apt-get install abcm2ps abc2midi xml2abc nwc2xml midi2abc
  ```
  Note: The exact package names may vary. You may also need to install `fluidsynth` and a SoundFont (e.g., `fluid-soundfont-gm`).

- **macOS** (using Homebrew):
  ```bash
  brew install abcm2ps abc2midi xml2abc nwc2xml midi2abc
  brew install fluidsynth
  ```

### FluidSynth and SoundFont

For audio playback, you need FluidSynth and a SoundFont. The application looks for FluidSynth in the `bin/FluidSynth` directory (on Windows) or in the system path.

- On Windows, the necessary DLLs are included in the `bin/FluidSynth` directory.
- On Linux, install `fluidsynth` and a SoundFont (e.g., `fluid-soundfont-gm`):
  ```bash
  sudo apt-get install fluidsynth fluid-soundfont-gm
  ```
- On macOS, install via Homebrew:
  ```bash
  brew install fluidsynth
  # Then install a SoundFont, e.g., from https://github.com/FluidSynth/fluid-soundfont
  ```

### Pygame (for MIDI Input)

If you want to use MIDI keyboard input, install Pygame:

```bash
pip install pygame
```

## Running the Application

Once the dependencies are installed, you can run EasyABC from the source:

```bash
python easy_abc.py
```

This should launch the application.

## Building from Source

If you want to create a standalone executable, you can use the provided build scripts:

- **Windows**: Use `build.bat` or `setup.py` with cx_Freeze.
- **macOS**: Use `build.sh` or `setup.py` with py2app.
- **Linux**: Use `build_deb.sh` to create a .deb package, or use cx_Freeze or py2app similarly.

Refer to the build scripts in the repository for more details.

## Verifying the Setup

To verify that your environment is set up correctly:

1. Run `python easy_abc.py` and ensure the application starts without errors.
2. Try opening an ABC file (there are sample .abc files in the repository, or you can create a simple one).
3. Try playing a tune (if you have FluidSynth set up).
4. Try converting a tune to MIDI or MusicXML (if the external tools are in your path or in the `bin/` directory).

## Troubleshooting

- **Missing wxPython**: If you get an import error for wxPython, reinstall it or check that your Python environment is correct.
- **External Tools Not Found**: Ensure the tools are in your system's PATH or that the `bin/` directory (relative to where you run the script) contains the executables.
- **Audio Not Working**: Check that FluidSynth is installed and that a SoundFont is accessible. The application may look for a SoundFont in default locations or you may need to set it in the settings.

## Additional Notes

- The application is designed to run with Python 3. Python 2 is no longer supported.
- On some Linux distributions, you may need to install `libwebkitgtk` or similar for HTML help (if used).
- The Scintilla text editor component is part of wxPython, so no separate installation is needed.

By following these steps, you should have a working development environment for EasyABC and be able to modify and test the code.
---
type: architecture_abc_processing
title: ABC Processing
description: Details about how EasyABC processes ABC notation, including key signature detection, accidentals calculation, and tune representation.
tags: [architecture, abc, processing]
---

# ABC Processing

This page covers the internal logic for processing ABC notation in EasyABC, including parsing, internal representation, and key musical transformations.

## Core Modules

### `simple_abc_parser.py`

This module is responsible for analyzing ABC tunes to determine musical properties that are not explicitly stored in the ABC notation but are needed for correct rendering and playback.

**Key Functions:**
- `get_key()`: Determines the key signature of a tune based on the ABC fields (like K: key) and accidentals in the tune.
- `get_accidentals()`: Calculates the necessary accidentals (sharps or flats) for each note in a tune based on the key signature and mode.
- `calc_accidentals()`: Helper function that computes accidentals for a given set of notes and key.

**Usage:**
This module is used when:
- Setting the key signature for a tune.
- Determining how to display accidentals in the staff notation.
- Transposing tunes (to adjust the key signature accordingly).
- Generating MIDI output (to ensure correct pitch).

### `abc_tune.py` (AbcTune Class)

<!-- openwiki: broken internal link [./data/tune_model.md] file "./data/tune_model.md" does not exist. Fix the href or restore the target, then delete this comment. -->
While the internal representation of tunes is covered in detail in [Data Model](./data/tune_model.md), it's relevant here to note that the `AbcTune` class (defined in `abc_tune.py`) is the primary internal representation of an ABC tune. It stores:
- The raw ABC lines.
- Parsed fields (header information like title, composer, meter, key, etc.).
- The note sequence (as a list of note objects or similar structure).
- Derived properties such as the key signature and accidentals (often calculated using `simple_abc_parser`).

The `AbcTune` class uses functions from `simple_abc_parser.py` to compute key-dependent properties when needed.

### Other Processing Components

- **`abc_context.py`**: Manages global context and settings that affect how ABC is interpreted (e.g., default fonts, spacings, etc.).
- **`abc_search.py`**: Implements search functionality within ABC tunes (used by the ABC Search panel).
- **`aligner.py`**: Handles the alignment of bars across different lines in the score display.

## Processing Flow

1. **Loading an ABC File**:
   - The file is read line by line.
   - Header fields are parsed and stored in the tune's metadata.
   - The note sequence is stored as-is (or lightly parsed) in the `AbcTune` object.

2. **When Key/Accidentals are Needed** (e.g., for display, transposition, or MIDI output):
   - The `AbcTune` object calls functions from `simple_abc_parser.py` to determine the key signature and calculate accidentals for the notes.

3. **Editing Operations**:
   - When a user edits the ABC text, the `AbcTune` object is updated.
   - Derived properties (like key and accidentals) are marked as dirty and recalculated on next use.

<!-- openwiki: broken internal link [./features/transpose_and_halve_double.md] file "./features/transpose_and_halve_double.md" does not exist. Fix the href or restore the target, then delete this comment. -->
4. **Transposition** (handled in `tune_actions.py` and `tune_elements.py` - see [Transpose and Halve/Double](./features/transpose_and_halve_double.md)):
   - The key signature is adjusted.
   - Each note is shifted by the specified interval.
   - Accidentals are recalculated for the new key.

## Integration with GUI

- The ABC Search panel uses `abc_search.py` to allow users to search for note sequences or text within the currently loaded tune(s).
- The score display (updated by `MusicUpdateThread`) relies on the processed tune data (including key and accidentals) to render the staff notation correctly.
- MIDI playback uses the processed note pitches (after applying key and accidentals) to generate correct MIDI events.

## Dependencies

- The ABC processing does not rely on external tools; it is all pure Python.
- However, the correctness of the key and accidentals calculation is verified against the behavior of external tools like `abcm2ps` and `abc2midi` to ensure consistency.

This processing layer ensures that EasyABC can correctly interpret and manipulate ABC notation independent of the specific external tools used for rendering or conversion.
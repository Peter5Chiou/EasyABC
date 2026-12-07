---
type: feature
title: Transpose and Halve/Double Note Length
description: Documentation of the transpose and note length alteration features in EasyABC, including the implementation in tune_actions.py and tune_elements.py.
tags: [feature, transpose, halving, doubling]
---

# Transpose and Halve/Double Note Length

EasyABC provides functionality to transpose tunes (change the key) and to halve or double the note lengths (which effectively changes the tempo without altering the pitch). These features are implemented in the `tune_actions.py` and `tune_elements.py` modules.

## Overview

- **Transposition**: Shifts all notes in a tune by a specified number of semitones (or steps). This changes the key signature accordingly.
- **Halve/Double Note Length**: Changes the duration of every note in the tune by a factor of 2 (halve) or 0.5 (double). This affects the playback speed but not the pitch.

These operations can be applied to the entire tune book or to selected tunes.

## Implementation

### `tune_actions.py`

This module contains high-level actions that can be performed on tunes, including transposition and note length alteration.

**Key Functions:**
- `transpose_tunes(tunes, semitones)`: Transposes a list of tunes by the given number of semitones.
  - Updates the key signature of each tune.
  - Adjusts each note's pitch by the specified interval.
  - Uses helper functions from `tune_elements.py` for note manipulation.
- `halve_note_lengths(tunes)`: Halves the length of every note in the given tunes.
- `double_note_lengths(tunes)`: Doubles the length of every note in the given tunes.
  - These functions adjust the note durations (e.g., changing a quarter note to an eighth note for halving).

### `tune_elements.py`

This module contains low-level functions for manipulating individual elements of a tune (notes, chords, etc.) and is used by `tune_actions.py`.

**Key Functions:**
- `transpose_note(note, semitones)`: Transposes a single note by the given number of semitones.
- `alter_note_length(note, factor)`: Multiplies the length of a note by the given factor (e.g., 0.5 for halving, 2 for doubling).
- Functions to handle chords, grace notes, and other musical elements during transposition and length alteration.

## How It Works

1. **Transposition**:
   - For each note in the tune, the pitch is shifted by the specified number of semitones.
   - The key signature is updated: if the original key is C major and we transpose up by 2 semitones, the new key becomes D major.
   - Accidentals are adjusted accordingly (this may involve calling `simple_abc_parser.py` to recalculate the key and accidentals for the new set of notes).

2. **Halving/Doubling Note Length**:
   - The length multiplier of each note is adjusted.
   - For example, a note with length multiplier 1 (quarter note) becomes 0.5 (eighth note) when halved, or 2 (half note) when doubled.
   - This does not change the pitch, only the duration.

## GUI Integration

- These features are accessible via the toolbar (transpose up/down buttons) and the menu (Tools -> Transpose, Tools -> Halve Note Length, Tools -> Double Note Length).
- When invoked, the application:
  1. Gets the current tune(s) (either the active tune or all tunes in the book).
  2. Calls the appropriate function in `tune_actions.py`.
  3. Updates the internal tune representation.
  4. Refreshes the score display and ABC text editor.

## Effects on Other Features

- **Playback**: After transposition, the MIDI output will reflect the new pitches. After halving/doubling, the playback speed changes.
- **Score Display**: The rendered sheet music updates to show the transposed notes and the new key signature, or the altered note lengths.
- **ABC Text**: The ABC code in the editor is updated to reflect the changes (e.g., changed K: field, altered note lengths).

## Dependencies

- These functions rely on the internal tune representation (the `AbcTune` class and related structures) and do not directly call external tools.
- However, the correctness of the transposition is verified by ensuring that the resulting ABC, when processed by external tools like `abcm2ps` and `abc2midi`, produces the expected output.

## Example

Original ABC snippet:
```
K: C
C D E F |
```

After transposing up 2 semitones (to D major):
```
K: D
D E F G |
```

After halving note lengths (assuming original lengths were quarter notes):
```
K: C
C/2 D/2 E/2 F/2 |
```
(Note: The actual ABC output may use different representations for the same duration.)

This feature allows users to easily adapt tunes for different instruments or to adjust the pacing of a piece.
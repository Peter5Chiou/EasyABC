---
type: feature
title: ABC Assist
description: Documentation of the ABC Assist feature that provides contextual guidance while editing ABC notation.
tags: [feature, abc_assist, contextual guidance]
---

# ABC Assist

The ABC Assist feature in EasyABC provides real-time contextual guidance and information about the ABC notation as the user types or moves the cursor in the ABC text editor. It helps users understand the meaning of ABC fields, symbols, and note sequences.

## Overview

ABC Assist is displayed in a panel (often at the bottom of the main window or in a side pane) and shows information relevant to the current cursor position in the ABC text. This includes:

- Explanation of ABC fields (e.g., what K: key means)
- Information about the current note or chord under the cursor
- Warnings or suggestions for incorrect or unusual ABC syntax
- Contextual help for music symbols and ornaments

## Implementation

The ABC Assist functionality is implemented in the `abc_assist_panel.py` module. This module defines the `AbcAssistPanel` class (or similar) which is a wxPython panel that gets updated based on events from the ABC text editor.

### Key Components

- **Event Handling**: The panel listens for cursor movement and text change events from the ABC editor (likely a `wx.stc.StyledTextCtrl`).
- **Parsing**: For the current cursor position, the module parses the surrounding ABC text to determine the context (e.g., inside a header field, in a note sequence, etc.).
- **Lookup**: Based on the context, it looks up information from a built-in database of ABC field meanings, music symbols, and syntax rules.
- **Display**: The panel updates its content to show the relevant help text.

## Integration with the Editor

- The ABC text editor (Scintilla-based) sends notifications when the cursor moves or the text changes.
- The `AbcAssistPanel` registers to receive these notifications.
- When an event is received, the panel:
  1. Determines the current line and character position.
  2. Analyzes the ABC text around that position to identify the current token (e.g., field identifier, note, symbol).
  3. Retrieves the appropriate help text.
  4. Updates the panel's display.

## Features

### Field Help
When the cursor is in an ABC header field (like T:, C:, M:, L:, K:, etc.), ABC Assist shows:
- The full name of the field (e.g., "Title" for T:)
- A description of what the field does
- Possible values or formats for the field

### Note and Chord Help
When the cursor is on a note or chord, ABC Assist shows:
- The pitch of the note (or pitches in a chord)
- The duration of the note (based on the default length and any length modifiers)
- Any accidentals or ornamentation applied to the note

### Symbol Help
When the cursor is on a music symbol (e.g., slur, tie, ornament, dynamic marking), ABC Assist shows:
- The meaning of the symbol
- How it affects playback or notation

### Error Detection
ABC Assist can also detect common mistakes:
- Unknown field names
- Invalid note lengths
- Misplaced symbols
- It may show warnings or suggestions for correction.

## Configuration

The ABC Assist panel can typically be shown or hidden via the View menu. Its content may be configurable (e.g., level of detail) in the settings.

## Benefits

- Helps beginners learn ABC notation by providing instant reference.
- Assists experienced users in remembering less common field meanings or symbol definitions.
- Reduces errors by providing real-time feedback on the ABC being typed.

## Dependencies

- The ABC Assist panel does not rely on external tools; it uses an internal database of ABC field definitions and music symbols.
- It integrates with the Scintilla text editor via wxPython events.

This feature enhances the usability of EasyABC by making ABC notation more accessible and reducing the need to constantly refer to external documentation.
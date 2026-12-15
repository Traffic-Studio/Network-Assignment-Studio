# Network Assignment Studio 2.21.0

- O-D demand: the matrix grid shows origin, destination and grand totals (Σ), and a new ⇩ CSV action exports the active matrix's stored values.
- Calibration: DUPLICATE makes an editable copy of a dataset. Every sidebar tab panel now scrolls, so the lower part of long Calibration, Runs and Scenario panels can be reached in small windows and at browser zoom.
- Map labels: a new LABEL SIZE setting (S, M, L, XL) in LAYERS scales flow, length, Select Link, desire-line and Trip Statistics labels without overlap.
- Palette editor: every colour row offers named choices (Warm paper, Hot paper or Custom) next to the colour picker.
- Safer editing: the link popup asks before a direction switch or action button drops changed fields. O-D text import is one undo step, marks the project unsaved and rejects cells that are not numbers. One key press undoes once, and Undo and Redo respect the Base lock.
- Saving and recovery: changes made while a save is running stay marked unsaved, a saved project no longer offers a restore at the next start, and a kept recovery copy is no longer replaced by the next edit.
- TomTom: time ranges can be split into 5, 10, 15 or 20 minute steps, and ranges of 5 minutes or longer are accepted. Flow Matrix results record their time zone, dates and time window. Results never land in a project that replaced the one that asked for them, and nothing is sent when the Base is locked.
- Accessibility and exports: darker small text and visible form-field borders, focus kept inside every dialog, and reduced motion respected by the flow animation and the UNSAVED indicator. Spreadsheet CSV exports neutralise text a spreadsheet would run as a formula. Project schema remains 10 and project file version remains 5.

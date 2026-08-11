# Vision and Scope

## Vision

The goal of the Darkroom Timer project is to create a modern printing assistant for traditional black-and-white darkroom work on Android and iOS.

The application is intended to go beyond a conventional enlarger timer. It should help photographers plan, execute, refine, record, and reproduce complex printing workflows while preserving the practical and artistic principles of traditional darkroom printing.

Rather than requiring the photographer to think primarily in seconds, the application should allow printing decisions to be expressed using photographic concepts such as:

- Base exposure
- Relative exposure
- Photographic stops
- Burning
- Dodging
- Print regions
- Brightness
- Contrast

The application should translate these decisions into clear, executable timing instructions.

Over time, the application may evolve from a timer into a broader darkroom assistant that combines printing instructions, reusable print definitions, workflow guidance, calibration, measurement, and historical records.

---

# Product Principles

## 1. Photography before timing

The application should reflect how photographers think about a print.

The user should be able to describe the intended result in photographic and artistic terms. The application should perform the calculations required to convert those decisions into exposure times, transitions, notifications, and enlarger-control actions.

Timing is an essential part of execution, but it should not be the only model through which the photographer describes a print.

---

## 2. Relative exposure

The Base Exposure is the primary reference for exposure calculations.

Whenever practical, exposure corrections should be represented as relationships to the Base Exposure, particularly in photographic stops.

This makes printing instructions easier to understand and allows them to remain reusable when exposure conditions change.

For example, regional burning and dodging relationships may remain valid when:

- Print magnification changes
- The Base Exposure is recalculated
- A different aperture is selected
- A different printing setup is used

Absolute times may still be supported where they are useful, but the application should preserve the photographic relationship behind the timing whenever possible.

---

## 3. Separation of artistic intent from execution

The application should separate the photographer’s intended result from the technical sequence used to produce it.

Conceptually:

```text
Print Definition
        ↓
Exposure Translation
        ↓
Exposure Sequences
        ↓
Execution Instructions
        ↓
Timer and Enlarger Control
```

The user describes what should happen in the print.

The application determines how that intent can be represented as:

- Timed exposure periods
- Stop Points
- Burning and dodging instructions
- Filter or contrast changes
- Pauses
- Audio notifications
- Enlarger-control commands

The same execution engine should support both automatically generated and manually created exposure sequences.

---

## 4. Reproducibility

A successful print should be reproducible.

The application should preserve enough information to reproduce not only the timing, but also the practical sequence of actions used to create the print.

This may include:

- Base exposures
- Relative regional exposure corrections
- Burning and dodging instructions
- Contrast settings
- Filter changes
- Enlarger settings
- Print size and magnification
- Materials
- Processing information
- Operator notes

When conditions change, the application should help the photographer adapt the print while preserving the original artistic relationships whenever possible.

---

## 5. Progressive complexity

The application should be useful at several levels of experience.

A beginner should be able to use it as a clear and reliable enlarger timer.

An experienced printer should be able to define:

- Stop-based exposure relationships
- Multiple exposure sequences
- Regional corrections
- Complex burning and dodging workflows
- Split-grade printing instructions
- Manually controlled exposure plans

Advanced capabilities should be introduced progressively and should not make basic timer workflows unnecessarily complicated.

---

## 6. Assistance rather than replacement

The application should support the photographer’s judgement rather than attempt to replace it.

Darkroom printing remains an interpretive and physical craft. The application can provide:

- Accurate timing
- Calculations
- Workflow guidance
- Reproducible instructions
- Calibration support
- Measurements
- Suggestions

The photographer remains responsible for deciding how the final print should look.

---

# Core Concepts

The detailed domain model will be defined separately and expanded throughout the project. At the vision level, the application is based on the following concepts.

## Negative

A Negative represents the photographic source from which prints are made.

It provides a stable identifier for a frame, sheet, or other photographic original.

Examples include:

- 35 mm roll 12, frame 24
- 120 roll 4, frame 8
- 4×5 sheet 17

A Negative may have multiple artistic interpretations and multiple printing histories.

---

## Print Definition

A Print Definition describes one intended interpretation of a Negative.

The same Negative may have several Print Definitions, for example:

- Work print
- Final print
- Exhibition print
- High-contrast interpretation
- Low-contrast interpretation
- Split-grade interpretation
- Experimental version
- Print prepared for a particular size or paper

A Print Definition should preserve the artistic relationships used to produce the print rather than only the resulting exposure times.

---

## Exposure Sequence

An Exposure Sequence is an executable part of the printing process associated with one Base Exposure.

It contains timed transitions, exposure periods, and instructions that can be followed sequentially during printing.

Depending on the printing approach, a Print Definition may produce:

- One Exposure Sequence
- Two Exposure Sequences
- Several manually defined Exposure Sequences

Exposure Sequences form the common execution model used by the timer.

---

## Exposure Period

An Exposure Period represents the timed interval between two transition points.

It may contain instructions such as:

- Hold a dodging tool over the face
- Continue normal exposure
- Burn the sky
- Move the mask continuously
- Feather the mask edge
- Prepare for the next exposure

Exposure Periods describe what the photographer should do while the timer is running.

---

## Stop Point

A Stop Point represents a timed transition during an Exposure Sequence.

When a Stop Point is reached, the application may:

- Play an audio notification
- Display a new instruction
- Continue timing
- Pause execution
- Switch off the enlarger
- Wait for user confirmation
- Complete the Exposure Sequence

---

# Printing Approaches

The application should support several ways of describing and executing a print.

These approaches should share the same underlying execution model.

## 1. Classic Printing

Classic Printing uses a fixed paper grade or contrast filter for an Exposure Sequence.

The photographer defines regional exposure corrections relative to a Base Exposure.

These corrections are translated into burning, dodging, and normal-exposure periods.

A typical result is one Exposure Sequence containing:

- The Base Exposure
- Dodge transitions before the Base Exposure is complete
- Burn periods after the Base Exposure
- Operator instructions
- Audio or pause actions

This approach reflects traditional single-grade printing methods.

---

## 2. Split-Grade Printing

Split-Grade Printing uses variable-contrast paper with separate low-contrast and high-contrast exposures.

The photographer determines the Base Exposures for the selected contrast components, typically with the assistance of test strips.

A Print Definition may then contain regional adjustments affecting:

- Brightness
- Highlight rendering
- Shadow rendering
- Local contrast
- Low-contrast exposure
- High-contrast exposure

The application may translate these artistic adjustments into two or more Exposure Sequences.

Early implementations may allow direct control over the low-contrast and high-contrast sequences. More advanced versions may provide higher-level brightness and contrast controls.

---

## 3. Manual Printing

Manual Printing allows the photographer to define Exposure Sequences directly.

The user may create any number of sequences and decide:

- Base Exposure
- Stop Points
- Exposure Periods
- Contrast filters
- Enlarger settings
- Burning and dodging instructions
- Pauses and notifications
- Sequence order

The application provides timing, stop calculations, workflow assistance, and optional enlarger control without attempting to interpret the photographer’s artistic intent.

---

# Staged Development

The application should be designed broadly but implemented incrementally. Each stage should produce a useful and testable result.

## Stage 1 — Core Exposure Timer

The first stage establishes the execution foundation.

Scope includes:

- Exposure Sequence creation
- Base Exposure
- Stop Points
- Photographic stop calculations
- Absolute-time calculations
- Exposure Period annotations
- Timer execution
- Start, Pause, Continue, Cancel, and Repeat
- Audio notifications
- Darkroom-friendly user interface
- Manual enlarger operation

The result should be a polished standalone enlarger timer.

---

## Stage 2 — Test Strip Workflows

The third stage supports systematic Base Exposure selection.

Scope may include:

- Test strip templates
- Stop-based test strips
- Configurable patch counts
- Configurable stop increments
- Automatic Stop Point generation
- Test strip execution guidance
- Selection of a preferred patch
- Transfer of the selected result into a Print Definition

The result should integrate test-strip creation with the normal printing workflow.

---

## Stage 3 — Enlarger Control

The fourth stage introduces external hardware integration.

Scope may include:

- Bluetooth controllers
- Wi-Fi controllers
- Connection setup
- Controller testing
- Automatic lamp switching
- Pause and resume control
- Emergency stop
- Connection-loss handling
- Lamp warm-up correction
- Timing calibration

Manual operation must remain available when no controller is configured.

---

## Stage 4 — Print Definitions and Multiple Sequences

The second stage introduces reusable print structures.

Scope may include:

- Negative identification
- Print Definitions
- Multiple Exposure Sequences
- Classic Printing workflow
- Initial Split-Grade workflow
- Sequence ordering
- Regional exposure instructions
- Reuse and revision of existing Print Definitions

The result should allow a complete printing method to be stored and executed.

---

## Stage 5 — Darkroom Records and Knowledge

The fifth stage expands the application beyond execution.

Scope may include:

- Printing history
- Session records
- Materials and process recipes
- Paper and film profiles
- Chemical and processing information
- Import and export
- Backup
- Voice assistance
- Reference images
- Print notes and results

The result should provide a reusable personal darkroom knowledge base.

---

## Future Measurement and Calibration

Later versions may use smartphone sensors and cameras to assist with objective measurement and calibration.

Possible capabilities include:

- Negative tonal analysis
- Estimation of negative density range
- Paper-response measurement
- Analysis of printed calibration targets
- Enlarger and lamp calibration
- Exposure comparison
- Assistance with selecting an initial paper contrast or split-grade balance
- Improved transfer of Print Definitions between different print sizes or setups

These capabilities should support the photographer’s judgement and improve reproducibility. They should not make automatic aesthetic decisions on the photographer’s behalf.

Detailed measurement methods, calibration models, and related domain concepts will be specified separately.

---

# Scope Boundaries

The project initially focuses on black-and-white enlarger printing.

The early stages do not aim to provide:

- Automatic interpretation of image content
- Fully automatic print design
- Automatic recognition of burning and dodging regions
- Guaranteed color darkroom support
- Laboratory-grade densitometry using an uncalibrated phone
- Automatic compensation for every paper, developer, enlarger, or lamp
- Replacement for the photographer’s visual evaluation of test prints

These capabilities may be explored later where technically practical and photographically useful.

---

# Long-Term Goal

The long-term objective is to create an intelligent darkroom assistant that allows photographers to describe how a print should look rather than manually calculate every exposure interval.

The application should translate photographic intent into practical and reproducible printing instructions while preserving the hands-on nature of traditional darkroom work.

Its evolution may progress from:

```text
Timer
  ↓
Exposure Workflow Assistant
  ↓
Print Definition and Reproduction Tool
  ↓
Darkroom Knowledge and Calibration Assistant
```

The application should remain faithful to established darkroom practice while using modern mobile technology to improve accuracy, repeatability, documentation, and usability.

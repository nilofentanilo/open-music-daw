# ARCHITECTURE

## Open Music DAW

### 1. General architecture

A shared, modular audio engine with platform-specific user interfaces.

### 2. Core technologies

- C++ for the audio engine.
- JUCE as a candidate cross-platform audio framework.
- Swift and SwiftUI for Apple interfaces.
- Linux audio support through ALSA, JACK and PipeWire.

### 3. Audio engine

- Real-time audio processing.
- Multitrack audio.
- MIDI sequencing.
- Synthesizers and samplers.
- Effects processing.
- Automation.
- Mixing and routing.

### 4. Modular system

Users will be able to connect instruments, effects and audio modules freely.

### 5. Low-resource mode

- Reduced CPU usage.
- Configurable audio buffer sizes.
- Lightweight interface.
- Efficient memory management.
- Support for older computers where technically possible.

### 6. Platforms

- Linux.
- macOS.
- iOS.
- iPadOS.
- Windows in a future phase.

### 7. Open standards

Prioritize open project formats and interoperable audio technologies.

### 8. Development principle

The audio engine must remain independent from the user interface.

### 9. Current status

Architecture proposal. Technologies and compatibility targets require validation.

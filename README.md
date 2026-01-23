# AudioEngine

This project is a C++ audio engine, accompanied by a complete graphical editing interface. It enables real-time mixing, DSP processing, and sound spatialization on the Windows platform.

Built natively on the **XAudio2** and **X3DAudio** APIs, the engine is designed to deliver minimal latency and precise 3D audio management.

## Technical Architecture

- **Asynchronous Audio Streaming:** This architecture utilizes a pure streaming system. Audio files are decoded and read on-the-fly from the disk, ensuring a negligible memory footprint (RAM), regardless of track size or duration.
    
- **Real-Time Processing (DSP):** The entire audio pipeline (playback, mixing, effect application) is calculated in real-time.
    
- **Technologies:**
    
    - Language: C++
        
    - Audio Backend: Microsoft XAudio2 & X3DAudio
        
    - Interface: Dear ImGui (Docking)
        
    - Timeline: Sequentity
        

## Key Features

### Mixing and Routing

- **Multi-track Playback:** Support for simultaneous playback of multiple audio sources.
    
- **Dynamic Routing:** Ability to redirect audio streams between different channels (Submix voices) and modify the processing chain on the fly.
    
- **Sequencer:** Timeline interface to organize sound events over time.
    

### Effects Chain (DSP)

The engine integrates a suite of custom-developed modular effects:

- **Spatializer:** 3D sound spatialization using X3DAudio to simulate source position, distance, and orientation.
    
- **Delay:** Echo effect with feedback control, dry/wet mix, and a circular buffer algorithm.
    
- **Tremolo:** Cyclic amplitude modulation with variable waveforms (Sine, Square, etc.) based on interpolation curves (Tweens).
    
- **Panomatic:** Auto-panner for automated spatial movement.
    
- **MiniEQ:** Parametric equalization for frequency filtering.
    
- **VolumeMeter:** Real-time output level analysis and display (dB).
    

### Visualization

- **Audio Visualizer:** Graphical rendering of the audio signal synchronized with playback for debugging and frequency analysis.
    

## Installation and Usage

1. Download the `AudioEngineV1.zip` archive below.
    
2. Extract the archive.
    
3. Run `AudioEngine.exe`.

# Parameters

This page describes all available controls of the **Drawbar Drone Synth**.

---

## Core Controls
- **Power**  
  Master on/off switch. When off, no audio is produced.  
- **Master**  
  Overall volume scaling (0–1).

---

## Pitch & Tuning
- **Note**  
  Chromatic note selector (C … B).  
- **Octave**  
  Selects octave range (0–8).  
- **A4 Ref [Hz]**  
  Concert pitch reference, 390–470 Hz (integer steps).  
- **Fine [cents]**  
  Fine-tune adjustment ±50 cents.  
- **Legacy Octave**  
  - Off = *Scientific Pitch Notation* (C4 = 261 Hz, A4 = 440 Hz).  
  - On = *Legacy convention* (C3 = 261 Hz).  

---

## Temperament
- **Temperament**  
  - *Just Intonation* (JI) for pure harmonic ratios.  
  - *Equal Temperament* (ET) for modern tuning.  

---

## Drawbars
Nine additive drawbars modeled on Hammond organ footages:  

| Control | Footage | Harmonic |
|---------|---------|----------|
| db1     | 16′     | Sub-octave (fundamental ÷2) |
| db2     | 5 1/3′  | Subharmonic twelfth         |
| db3     | 8′      | Fundamental                 |
| db4     | 4′      | Octave above                |
| db5     | 2 2/3′  | Fifth harmonic              |
| db6     | 2′      | Two octaves above           |
| db7     | 1 3/5′  | Third harmonic (two oct + M3) |
| db8     | 1 1/3′  | Fifth harmonic (two oct + P5) |
| db9     | 1′      | Three octaves above         |

Values: **0–8**, higher = louder.  
The amplitude curve is slightly non-linear for smoother buildup.

---

## Modulation
- **Vibrato Rate / Depth**  
  Low-frequency pitch modulation (depth default = 0 for exact intonation).  
- **Static Cents**  
  Adds constant L/R detuning for stereo width.  
- **Shimmer TremDepth / TremRate**  
  Slow amplitude tremolo, adds “breathing” quality.

---

## Stereo
- **Stereo Spread**  
  Distributes partials between left/right channels.  
  0 = mono, 1 = full width.

---

## Output
- **Output Gain [dB]**  
  Extra gain control (–12 to +24 dB).  
- **Soft Clip**  
  Optional safety limiter (arctan curve).  
- **Knee**  
  Adjusts softness of the limiter.

---
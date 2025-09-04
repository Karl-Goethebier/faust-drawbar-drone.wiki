

This page explains how tuning and temperament are handled in the **Drawbar Drone Synth**.

---

## Reference Pitch

- **A4 Ref [Hz]** sets the base concert pitch.  
  - Default = 440 Hz.  
  - Range = 390–470 Hz (integer steps).  
- **Fine [cents]** provides small adjustments ±50 cents.  
- Together these define the “anchor” frequency from which all other pitches are calculated.

---

## Octave Mapping

Two conventions exist for labeling octaves:

- **Scientific Pitch Notation (default)**  
  - Middle C = C4 (≈261.63 Hz).  
  - A4 = 440 Hz.  
  - Matches modern music theory and most tuners.  

- **Legacy Mapping**  
  - Middle C = C3.  
  - A4 = 440 Hz becomes “A5” in this system.  
  - Provided for compatibility with older organ/notation conventions.

---

## Equal Temperament (ET)

- Divides the octave into 12 equal logarithmic steps.  
- Every semitone is exactly the 12th root of 2 apart.  
- Advantages:  
  - Works in any key.  
  - Matches most modern instruments.  
- Drawback:  
  - Intervals are slightly “out of tune” compared to pure harmonic ratios.  

Example (relative to C4):  
- Major third (E4) = 400 cents (≈1.2599 ratio).  
- Perfect fifth (G4) = 700 cents (≈1.4983 ratio).

---

## Just Intonation (JI)

- Based on simple whole-number ratios of the harmonic series.  
- Intervals sound purer and more consonant, but only in one key.  

Example (relative to C4):  
- Major third (E4) = 5:4 (≈386 cents).  
- Perfect fifth (G4) = 3:2 (≈702 cents).  

---

## Switchable Temperament

In the synth:  
- **ET mode** → semitone ratios from –12 to +36 semitones relative to the fundamental.  
- **JI mode** → fixed harmonic ratios (0.5, 1.5, 1, 2, 3, … 8).  

The temperament toggle lets you hear the same drawbar settings in both tuning systems.

---

## Practical Use

- **ET mode**:  
  - Best when playing along with modern instruments (piano, orchestra).  
- **JI mode**:  
  - Best for pure drones, meditative practice, or highlighting harmonic stability.  
- **A4 Ref**:  
  - Try 443 Hz (modern orchestra), 440 Hz (standard), or 415 Hz (Baroque pitch).  

---

## Further Reading
- [Equal temperament – Wikipedia](https://en.wikipedia.org/wiki/Equal_temperament)  
- [Just intonation – Wikipedia](https://en.wikipedia.org/wiki/Just_intonation)  
- [Concert pitch – Wikipedia](https://en.wikipedia.org/wiki/Concert_pitch)  
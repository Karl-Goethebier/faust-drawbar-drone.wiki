This page collects technical notes, quirks, and open questions encountered during the development of the **Drawbar Drone Synth**.

---

## Web IDE / iPad Quirks

- **Diagram not available**  
  The Faust Web IDE sometimes shows *"Diagram not available"* instead of the scope.  
  This does not affect sound output.

- **Audio panel missing**  
  On some iOS devices, the lower console/scope panel does not appear.  
  Workaround: use the [Faust Web Editor](https://fausteditor.grame.fr/) instead of the IDE.

---

## Parameter Design
- **Integers for tuning controls**  
  - `A4 Ref` in integer Hz (390–470).  
  - `Fine` in integer cents (–50…+50).  
  This avoids slider bugs in the Faust IDE where floats sometimes disappear.

- **Legacy Octave mapping**  
  Included because some environments (organs, notation systems) still treat C3 as middle C.  
  Default = Scientific Pitch Notation (C4 = 261 Hz).

- **Soft Clip**  
  Implemented with an arctan curve (`atan(k*x)`) to prevent overload when drawbars are pulled high.

---

## Current Limitations
- **UI layout**  
  Faust’s auto-generated UI packs labels and sliders tightly.  
  True layout control requires exporting to WebAudio and designing a custom frontend.

- **No persistence**  
  Presets are not saved inside the Faust IDE.  
  Users must re-enter settings manually.

---

## Future Work
- **Preset system**  
  Add predefined settings (Orchestra 443 Hz, Baroque 415 Hz, Pure Drone).  
  Could be embedded as parameter defaults or in a custom web frontend.

- **Better UI grouping**  
  Separate blocks for *Drawbars*, *Tuning*, *Temperament*, *Modulation*, *Output*.

- **Web frontend**  
  Export as WebAudio Worklet and design a clean HTML/Bootstrap interface.

- **Server integration (optional)**  
  Rust/Axum backend to serve presets or render audio offline.

---

## Known Issues
- Web IDE on iOS sometimes fails to start DSP entirely.  
- Some parameters (e.g. Equal/Just switch) display labels too close to controls.  
- Scope/Spectrogram not always reliable in mobile browsers.
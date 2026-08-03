# Component Dictionary (English)

This document lists all **213** components available in the Attic catalog, grouped by category and subcategory. Names, descriptions and parameter documentation are in English only.

## Entrées

### Audio

- **Audio input** `entree-audio`
  - Summary: Loads an audio file and passes it to its output.
  - Documentation: Loads an audio file (WAV, MP3, FLAC, OGG…) from the inspector and decodes it into a signal usable by other blocks.
  - Inputs: none
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Path (text) default "" — Path of the audio file loaded from the inspector.

- **MIDI Capture** `capture-midi`
  - Summary: Records a performance played on a connected MIDI keyboard or controller.
  - Documentation: Records a performance played on a USB-connected MIDI keyboard or controller. Pick the device, click Record, play, then Stop: the played notes become a MIDI file, synthesized to audio and passed through as-is on the MIDI output (chainable to a Transposer, Quantizer or Arpeggiator). Requires the browser/system MIDI permission on first use.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default -1 — SoundFont preset to use, or Follow MIDI to use the program/bank changes already in the MIDI file.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **MIDI Player** `lecteur-midi`
  - Summary: Loads a MIDI file from the inspector, synthesizes it and passes the MIDI along.
  - Documentation: Loads a MIDI file from the inspector and synthesizes it to audio (FM or SoundFont). The MIDI file is also passed on the MIDI output, allowing it to be connected to a Transposer/Quantizer, an Arpeggiator or a MIDI Output.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Path (text) default "" — Path of the MIDI file loaded from the inspector.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default -1 — SoundFont preset to use, or Follow MIDI to use the program/bank changes already in the MIDI file.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Music explorer** `explorateur-musique`
  - Summary: Loads an audio file from the explorer.
  - Documentation: Browses a project music folder and loads the chosen file as an audio source (Electron).
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Path (text) default "music collection" — Directory to scan, relative to project folder.

- **Recorder** `enregistreur-audio`
  - Summary: Passes a microphone recording as audio source.
  - Documentation: Records from the microphone or line input. Pick the device, start then stop recording: the captured sound becomes the block's audio source.
  - Inputs: none
  - Outputs: Audio (audio / stereo)
  - Parameters:
    none

- **System Audio Capture** `capture-systeme-audio`
  - Summary: Captures system audio (other app, browser, etc.).
  - Documentation: Captures system audio (what comes out of the speakers). On start, Windows opens a screen share dialog: select the screen or window, and make sure « Share audio » is checked. Audio from any application (browser, player, game) is then captured. Click Stop to finish.
  - Inputs: none
  - Outputs: Audio (audio / stereo)
  - Parameters:
    none

### Génération

- **Advanced Drum Sequencer** `sequenceur-batterie-avance`
  - Summary: Programs an 8-track drum pattern with per-step velocity (synthesized).
  - Documentation: Programs an advanced drum pattern on 8 tracks (kick, snare, closed hi-hat, open hi-hat, clap, crash, low tom, high tom). Click a cell to increase velocity (0 to 9); hold Shift to decrease. Higher velocity makes the cell brighter and the sound louder. Sounds are synthesized (drum-machine style), no SoundFont. Set tempo, number of steps (16 or 32), swing and bars; the audio output loops the pattern.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Steps (choice) default "16" options: 16 / 32 — Steps per bar.
    - Swing (number) default 0 % [0..60] — Delays off-beats for a shuffle groove.
    - Bars (number) default 2 [1..8] step 1 — Number of pattern repetitions.
    - Volume (number) default 90 % [0..100] — Output level, from 0 (silence) to 100%.
    - Pattern (text) default "9000000090000000|0000900000009000|9090909090909090|0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000" — Encoded pattern (edited via the grid): 8 step rows separated by « | », each step 0 (off) or 1–9 (velocity).

- **Cantor Rhythm** `rythme-cantor`
  - Summary: Generates a self-similar rhythmic groove by recursively removing beats from a grid.
  - Documentation: Generates a self-similar rhythmic groove by Cantor recursion on a 64-step grid per bar. At each depth level, the central (or left/right/random) part of each remaining interval is removed. Surviving steps trigger drums: in 'All' mode, kick = levels 0, 3, 6…, snare = levels 1, 4…, hi-hat = levels 2, 5…, creating a fractal rhythmic texture.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] — Groove speed in beats per minute.
    - Depth (number) default 3 [1..6] step 1 — Number of recursion levels of beat removal (higher = more fractal).
    - Subdivision (choice) default "3" options: 3 / 5 / 7 — Number of segments each interval is divided into at each recursion.
    - Removed part (choice) default "Center" options: Center / Left / Right / Random — Part of the interval removed at each recursion level.
    - Instrument (choice) default "All" options: Kick / Snare / Hi-hat / All — Drum(s) played by the surviving steps.
    - Bars (number) default 2 [1..8] step 1 — Number of bars generated.
    - Swing (number) default 0 % [0..100] — Offset of odd beats for a swing/shuffle feel.
    - Volume (number) default 80 % [0..100] — Output volume of the groove.

- **Cellular automaton** `automate-cellulaire`
  - Summary: Generates a musical sequence from a 1D or 2D cellular automaton.
  - Documentation: Generates a musical sequence from a 1D cellular automaton (Wolfram rules 30, 90, 110, 126, 150). Each cell generation becomes a time step. Active cells are mapped to a chosen scale and key to form chords (Polyphony mode) or a melody (Melody mode). Audio + MIDI output. Rules 90 and 150 produce fractal structures; rules 30 and 110 yield more chaotic patterns.
  - Inputs: none
  - Outputs: Audio (audio / stereo), MIDI (midi)
  - Parameters:
    - Topology (choice) default "1D" options: 1D / 2D Conway / 2D Highlife — 1D: elementary rules 0-255. 2D Conway/Highlife: Game of Life and variants.
    - Rule (choice) default "90" options: Custom / 18 / 22 / 26 / 30 / 45 / 54 / 60 / 62 / 73 / 90 / 102 / 105 / 110 / 122 / 126 / 150 / 160 / 184 / 204 / 225 / 232 / 240 / 250 — Classic 1D rule. Choose Custom to use the numeric value below.
    - Custom rule (number) default 90 [0..255] step 1 — 1D rule number used when Rule = Custom. Ignored in 2D mode.
    - Voice mode (choice) default "Polyphony" options: Polyphony / Melody / Arpeggio — Polyphony plays all active cells. Melody picks one per step. Arpeggio plays them in order.
    - Mapping (choice) default "Pitch" options: Pitch / Velocity / Duration / Pitch + velocity — What the position of active cells represents. Pitch + velocity combines both.
    - Width (number) default 16 cellules [4..64] step 1 — Number of cells per row.
    - Height (number) default 16 cellules [4..64] step 1 — Grid height in 2D mode. In 1D, use Generations.
    - Generations (number) default 32 pas [4..256] step 1 — Number of steps / generations of the automaton (1D) or grid iterations (2D).
    - Seed (number) default 0 [0..9999] step 1 — 0 = simple centered seed. Otherwise random initialization.
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Key of the scale used to map cells to notes.
    - Scale (choice) default "Major pentatonic" options: Major / Natural minor / Major pentatonic / Minor pentatonic / Chromatic — Scale used to convert cell positions into note pitches.
    - Octave (number) default 4 [1..6] step 1 — Base octave of the generated MIDI notes.
    - Note duration (number) default 0.2 s [0.05..2] step 0.05 — Base duration of each step in seconds.
    - Velocity (number) default 100 [1..127] step 1 — Base MIDI velocity of the generated notes (1-127).
    - Volume (number) default 80 % [0..100] step 1 — Output level, from 0 (silence) to 100%.
    - Max density (number) default 4 [1..16] step 1 — Maximum number of simultaneous notes in polyphony mode.
    - Mutation probability (number) default 0 [0..0.5] step 0.01 — Probability of randomly flipping a cell at each generation.
    - Synthesis (choice) default "FM/Oscillators" options: FM/Oscillators / SoundFont — Audio engine for rendering: built-in FM/oscillators or loaded global SoundFont.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Chord Generator** `generateur-accords`
  - Summary: Generates a chord progression.
  - Documentation: Generates a chord progression from the key, scale and genre. Each chord is arpeggiated across three octaves.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the scale.
    - Scale (choice) default "major" options: Major / minor — Scale used to pick notes (major, minor, pentatonic…).
    - Genre (choice) default "pop" options: Pop / Rock / Jazz / Blues / Classical / Electronic / Hip-hop / Reggae / Ambient / Custom — Style determines the chord progression.
    - Progression (text) default "I-IV-V-I" — Custom progression in Roman numerals. I=tonic, IV=subdominant, V=dominant. Ex: I-IV-V-I, ii-V-I, I-V-vi-IV.
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Chord duration (number) default 2 temps [1..8] step 1 — Duration per chord in beats.
    - Chord count (number) default 8 [2..32] step 1 — Total number of chords.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Custom Sampler** `sampler-personnalise`
  - Summary: Plays an audio sample as a melodic instrument.
  - Documentation: Uses an audio sample as a melodic instrument: the sample is pitched to play a melody in the chosen scale.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Root note (tonic) of the scale.
    - Scale (choice) default "Major" options: Major / Natural minor / Harmonic minor / Major pentatonic / Minor pentatonic — Scale used to pick notes (major, minor, pentatonic…).
    - Tempo (number) default 100 BPM [40..240] — Speed in beats per minute (BPM).
    - Duration (number) default 4 s [1..60] — Generated duration, in seconds.
    - Reference note (number) default 60 [21..108] — MIDI note for the original pitch of the sample.

- **Drum Machine** `boite-rythmes`
  - Summary: Generates a drum pattern.
  - Documentation: Generates a drum track from a pattern (Rock, Funk, House…), with per-drum volume control.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Pattern (choice) default "Rock" options: Rock / Four-on-the-floor / Funk / Hip-hop / Jazz / Reggae / Samba / House / Techno / Drum & Bass / Trap / Disco / Ska / Bossa Nova / Tango / Calypso / Military march / Pop ballad / Pop dance / Pop latin / Pop folk / Pop R&B / Pop punk / Waltz / Bolero / Afrobeat / Rumba / Flamenco / Merengue / Breakbeat / Electro / Detroit techno / Minimal / Dubstep / Moombahton / Dembow / Reggaeton / Cumbia / Bachata / Blues shuffle / Gospel / Metal / Punk / Grunge / Trance / Hardstyle / Lo-fi hip hop / Boom bap / Drill / Trip hop / Amapiano / Salsa / Highlife / Baile funk / Tech house — Preset rhythmic pattern.
    - Bars (number) default 2 [1..8] step 1 — Number of bars to generate.
    - Kick (number) default 80 % [0..100] — Kick drum volume, from 0 to 100%.
    - Snare (number) default 70 % [0..100] — Snare volume, from 0 to 100%.
    - Hi-hat (number) default 60 % [0..100] — Hi-hat volume, from 0 to 100%.

- **Drum Sequencer** `sequenceur-batterie`
  - Summary: Programs a drum pattern on a step grid (synthesized).
  - Documentation: Programs a drum pattern on a step grid: click cells to trigger each instrument (kick, snare, hi-hats, clap) on each step. Sounds are synthesized (drum-machine style), no SoundFont. Set tempo, number of steps, swing and bars; the audio output loops the pattern.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Steps (choice) default "16" options: 8 / 16 / 32 — Steps per bar (rhythmic resolution).
    - Swing (number) default 0 % [0..60] — Slightly delays off-beats for a shuffle groove.
    - Bars (number) default 2 [1..8] step 1 — Number of pattern repetitions.
    - Volume (number) default 90 % [0..100] — Output level, from 0 (silence) to 100%.
    - Pattern (text) default "1000000010000000|0000100000001000|1010101010101010|0000000000000000|0000000000000000" — Encoded pattern (edited via the node grid): 5 step rows separated by « | », each step 1 (on) or 0.

- **FM / AM Synth** `fm-synth`
  - Summary: Generates a note with frequency modulation (FM) or amplitude modulation (AM).
  - Documentation: Generates a note using frequency modulation (FM) or amplitude modulation (AM) via Tone.js. Choose the mode, note, duration, harmonicity, modulation index and ADSR envelope. The sound is rendered offline.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Mode (choice) default "FM" options: FM / AM — Modulation type: FM (frequency) or AM (amplitude).
    - Note (text) default "C4" — Note to play (e.g. C4, G5).
    - Duration (number) default 1.5 s [0.1..5] step 0.1 — Total duration of the generated buffer.
    - Volume (number) default 80 % [0..100] step 1 — Output level of the sound.
    - Harmonicity (number) default 3 [0.1..10] step 0.1 — Frequency ratio between carrier and modulator.
    - Modulation index (number) default 10 [0..100] step 1 — Modulation depth (FM only).
    - Attack (number) default 0.01 s [0..1] step 0.001 — Envelope attack time (0 = instantaneous).
    - Decay (number) default 0.1 s [0..2] step 0.01 — Envelope decay time to the sustain level.
    - Sustain (number) default 0.3 niveau [0..1] step 0.01 — Envelope sustain level (0 = silence, 1 = maximum).
    - Release (number) default 0.5 s [0..3] step 0.01 — Envelope release time after the note ends.

- **Fractal Music** `generateur-fractal`
  - Summary: Generates a fractal melody from a repeated motif and scale.
  - Documentation: Builds a piece by recursively applying an interval motif over several depth levels, producing a self-similar structure. Audio output + MIDI output for chaining to other MIDI nodes.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Motif (choice) default "Major triad" options: Major triad / Minor triad / 7th arpeggio / Cantus firmus / Custom — Base interval motif repeated recursively.
    - Intervals (text) default "0.3.7.10" — Intervals of the custom motif, in semitones separated by commas (e.g. 0,3,7,10).
    - Depth (number) default 3 [1..6] step 1 — Number of recursion levels (higher = denser structure).
    - Duration (number) default 8 s [2..60] — Generated duration, in seconds.
    - Tempo (number) default 80 BPM [40..240] — Speed in beats per minute (BPM).
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Root note (tonic) of the scale.
    - Scale (choice) default "Major" options: Major / Natural minor / Harmonic minor / Major pentatonic / Minor pentatonic — Scale used to pick notes (major, minor, pentatonic…).
    - Timbre (choice) default "Soft" options: Soft / Bright / Percussive — Tone color of the synthesis (soft, bright, percussive).
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Fractal Spectrogram** `spectrogramme-fractal`
  - Summary: Generates a fractal spectrogram and its associated audio.
  - Documentation: Generates a spectrogram whose pattern is fractal noise (sum of octaves of pseudo-random noise). The image represents time horizontally and frequency vertically; the intensity at each point determines the spectral amplitude. The sound is resynthesized by short-term inverse Fourier transform with overlap-add and a Hann window. Image output + audio output.
  - Inputs: none
  - Outputs: Image (image), Audio (audio)
  - Parameters:
    - Duration (number) default 4 s [0.5..30] step 0.5 — Total duration of the generated sound and image.
    - FFT (choice) default "2048" options: 512 / 1024 / 2048 / 4096 — FFT window size: larger = finer frequency resolution, coarser time resolution.
    - Octaves (number) default 4 [1..8] step 1 — Number of fractal noise octaves.
    - Roughness (number) default 0.5 [0..1] step 0.05 — Influence of high-frequency noise (0 = smooth, 1 = rough).
    - Scale (choice) default "Logarithmic" options: Logarithmic / Linear — Vertical distribution of frequencies in the image.
    - Seed (number) default 42 [0..999999] step 1 — Seed to reproduce the same fractal texture.
    - Format (choice) default "PNG" options: PNG / JPEG — Output image format.

- **Frequency Generator** `generateur-frequence`
  - Summary: Generates a pure tone at a given frequency (Hz) or note.
  - Documentation: Generates a pure tone at a precise frequency. Two input modes: in Hertz (20-20000 Hz) or as a musical note (format A4, C#5, Bb3). Four waveforms: sine (single frequency, pure), square (odd harmonics, rich), sawtooth (all harmonics, bright) and triangle (soft odd harmonics). A 10 ms fade in/out avoids clicks. Ideal for ear training, testing filters, tuning an instrument or as a reference. Connect it to the Oscillator or Spectrum Analyzer to visualize the waveform and spectrum.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Input (choice) default "Frequency (Hz)" options: Frequency (Hz) / Note — Input mode: in Hz (e.g. 440) or as a musical note (e.g. A4, C#5).
    - Frequency (number) default 440 Hz [20..20000] step 1 — Frequency in Hertz (used when « Input » = Frequency). 440 = reference A4.
    - Note (text) default "A4" — Musical note (used when « Input » = Note). Format: letter + accidental + octave, e.g. A4, C#5, Bb3.
    - Waveform (choice) default "Sine" options: Sine / Square / Saw / Triangle — Waveform. Sine = pure (single frequency); Square = odd harmonics; Saw = all harmonics; Triangle = soft odd harmonics.
    - Duration (number) default 2 s [0.1..30] step 0.1 — Duration of the generated signal.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Groove Box** `boite-groove`
  - Summary: Generates a groove loop: deterministic chord progression + reservoir melody + drums.
  - Documentation: Generates a complete loop: deterministic chord progression (style or custom Roman numeral progression) + emergent melody from a neural reservoir + drums. The reservoir melody is snapped to the current chord tones to stay consonant. Stereo audio output + four separate MIDI outputs (drums, chords, bass, melody). In FM mode, drums are synthesized by the internal drum synth; in SoundFont mode, the melodic parts are rendered with the loaded SoundFont. Same seed = same random melody.
  - Inputs: none
  - Outputs: Audio (audio / stereo), MIDI drums (midi), MIDI chords (midi), MIDI bass (midi), MIDI melody (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the harmonic grid.
    - Scale (choice) default "major" options: major / minor — Scale used to build chords.
    - Genre (choice) default "pop" options: Pop / Rock / Jazz / Blues / Classical / Electronic / Hip-hop / Reggae / Ambient / Custom — Style that determines the chord progression. Choose « Custom » to enter the progression.
    - Progression (text) default "I-V-vi-IV" — Custom progression in Roman numerals (e.g. I-V-vi-IV, ii-V-I). Used only when Genre = Custom.
    - Tempo (number) default 110 BPM [40..240] step 1 — Speed in beats per minute.
    - Chord duration (number) default 2 temps [1..8] step 1 — Duration of each chord in beats (4 beats = 1 4/4 bar).
    - Chord count (number) default 8 [2..32] step 1 — Total number of chords / loop length.
    - Rhythm style (choice) default "Pop dance" options: Rock / Four-on-the-floor / Funk / Hip-hop / Jazz / Reggae / House / Techno / Pop dance / Bossa Nova — Drum pattern applied to the loop.
    - Neurons (number) default 15 [5..50] step 1 — Number of neurons in the melodic reservoir. Few = short patterns; many = complex patterns.
    - Connectivity (number) default 30 % [0..100] step 1 — Probability of connection between neurons.
    - Memory (number) default 30 % [0..100] step 1 — Leaking rate. High = long memory.
    - Spectral radius (number) default 90 % [50..150] step 1 — Network spectral radius. <100% = stable, >100% = chaotic.
    - Octave (number) default 4 [2..6] step 1 — Starting octave of the reservoir melody.
    - Density (number) default 70 % [0..100] step 1 — Probability of producing a melodic note at each step.
    - Repetition (number) default 25 % [0..100] step 1 — Tendency to repeat the previous melodic note.
    - Silence (number) default 10 % [0..50] step 1 — Probability of melodic silence at each step.
    - Seed (number) default 0 [0..99999] step 1 — Reservoir seed (0 = random each run). Same seed = same melody.
    - Volume (number) default 80 % [0..100] step 1 — General volume for melodic and harmonic parts.
    - Drum volume (number) default 100 % [0..200] step 1 — Drum volume. Drums are always synthesized by the internal drum synth to remain audible, even in SoundFont mode.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. Drums always use the internal drum synth.
    - Instrument (sf2instrument) default -1 — SoundFont preset to use, or Follow MIDI to use the program/bank changes already in the MIDI file.

- **Koch Snowflake Arpeggiator** `arpege-koch`
  - Summary: Generates a polyrhythmic arpeggio from the Koch snowflake.
  - Documentation: Generates a polyrhythmic arpeggio from the Koch snowflake. The three sides of the base triangle (root, third, fifth) are interpreted as three independent voices. Each voice is recursively subdivided according to the Koch rule: an interval is replaced by four segments, the middle segment forming a peak of adjustable height. The notes are spread over the total duration, creating a self-similar texture. Audio output + MIDI output.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Reference note (tonic) of the base chord.
    - Scale (choice) default "Major" options: Major / Natural minor / Harmonic minor / Major pentatonic / Minor pentatonic / Chromatic — Scale used to quantize the arpeggio notes.
    - Octave (number) default 4 [1..6] step 1 — Base octave of the chord.
    - Chord (choice) default "Major" options: Major / Minor / Augmented / Diminished / Sus4 — Triad type forming the base triangle of the snowflake.
    - Depth (number) default 3 [1..6] step 1 — Number of recursive subdivisions of the Koch snowflake.
    - Direction (choice) default "alternating" options: alternating / outward / inward — Direction of the Koch peaks on each voice.
    - Height (number) default 3 demi-tons [1..12] step 1 — Height of the Koch bump in semitones.
    - Tempo (number) default 100 BPM [40..240] — Tempo of the arpeggio in beats per minute.
    - Bars (number) default 2 mesures [1..8] step 1 — Number of bars over which the arpeggio is spread.
    - Note duration (number) default 0.25 s [0.05..1] step 0.05 — Maximum duration of each note.
    - Timbre (choice) default "Soft" options: Soft / Bright / Percussive — Waveform for FM synthesis.
    - Volume (number) default 80 % [0..100] — Output volume of the audio.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Mandelbrot Mapper** `mappeur-mandelbrot`
  - Summary: Generates a melody from the Mandelbrot set.
  - Documentation: Generates a melody by sampling points from the Mandelbrot set. For each point, the algorithm iterates z = z² + c and counts iterations before divergence. The iteration count is mapped to degrees of the chosen scale. Escape time mode = faster divergence yields higher, louder notes. Dwell mode = points close to the set (slow divergence) are loudest. Octave mode = vertical position selects the octave. Audio output + MIDI output.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Center X (number) default -0.5 [-2.5..1] step 0.01 — Real X coordinate of the view center in the Mandelbrot plane.
    - Center Y (number) default 0 [-1.5..1.5] step 0.01 — Imaginary Y coordinate of the view center in the Mandelbrot plane.
    - Zoom (number) default 1 [0.1..100] step 0.1 — Zoom factor on the selected region (higher = closer).
    - Max iterations (number) default 200 [50..2000] step 10 — Maximum number of z = z² + c iterations before considering the point in the set.
    - Mode (choice) default "Escape time" options: Escape time / Dwell / Octave — Escape time = fast divergence → higher/louder notes. Dwell = close to the set → louder. Octave = Y position selects the octave.
    - Notes (number) default 32 notes [8..256] step 1 — Number of points sampled in the plane, hence notes generated.
    - Note duration (number) default 0.5 [0.05..2] step 0.05 — Duration of each note expressed as a fraction of a beat (1 = one beat/quarter note, 0.5 = eighth note, 0.25 = sixteenth note). Tempo (BPM) determines the actual duration.
    - Tempo (number) default 100 BPM [40..240] — Tempo of the melody in beats per minute.
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Reference note (tonic) of the scale.
    - Scale (choice) default "Major" options: Major / Natural minor / Harmonic minor / Major pentatonic / Minor pentatonic / Chromatic — Scale used to quantize note pitches.
    - Octave (number) default 4 [1..6] step 1 — Base octave of the generated MIDI notes.
    - Sensitivity (number) default 1 [0.1..5] step 0.1 — Multiplier applied to the iteration count to select the scale degree.
    - Timbre (choice) default "Soft" options: Soft / Bright / Percussive — Waveform used for FM synthesis.
    - Volume (number) default 80 % [0..100] — Output volume of the audio.
    - Seed (number) default 42 [0..999999] step 1 — Seed for the pseudo-random distribution of sampling points.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Mathematical Audio Generator** `generateur-audio-mathematique`
  - Summary: Generates an audio signal from a mathematical expression.
  - Documentation: Generates an audio signal from scratch using a mathematical expression. Variables: t (time in s), i (sample index), c (channel), ch (channel count), sr (sample rate). For example, sin(t * 2 * pi * 440) generates a 440 Hz sine. The output is scaled by the Volume parameter.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Formula (text) default "sin(t * 2 * ft * 440)" — Mathematical expression giving the sample value. Available variables: t (time in s), i (index), c (channel), ch (channel count), sr (sample rate).
    - Duration (number) default 2 s [0.1..30] step 0.1 — Duration of the generated signal.
    - Channels (choice) default "Stereo" options: Mono / Stereo — Number of output channels.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Melodic Sequencer** `sequenceur-melodique`
  - Summary: Programs a melody on a step-by-step piano-roll grid (synthesized).
  - Documentation: Programs a melody on a step-by-step piano-roll grid: each row is a scale note (high at top, low at bottom), each column is a step. Click cells to activate notes. Notes are synthesized with a choice of triangle, square, sawtooth or sine waveform, or with a loaded global SoundFont. Choose the key, scale (major, minor, pentatonic, blues), starting octave, tempo, swing and number of bars; the audio output loops the pattern. In SoundFont mode, an Instrument parameter lets you pick the preset (default program 0). The MIDI output reproduces the same pattern for chaining to other MIDI nodes. The root note is highlighted in yellow in the labels.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute.
    - Steps (choice) default "16" options: 8 / 16 / 32 — Steps per bar (rhythmic resolution).
    - Swing (number) default 0 % [0..60] — Slightly delays off-beats for a shuffle groove.
    - Bars (number) default 2 [1..8] step 1 — Number of pattern repetitions.
    - Volume (number) default 85 % [0..100] — Output level, from 0 (silence) to 100%.
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the scale.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues — Scale used for the available notes in the grid.
    - Octave (number) default 3 [2..6] step 1 — Starting octave (rows span about 2 octaves above).
    - Timbre (choice) default "Triangle" options: Triangle / Square / Saw / Sine — Synthesis waveform. Triangle = soft ; Square = 8-bit/retro ; Saw = rich/harmonic ; Sine = pure.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Pattern (text) default "0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000|0000000000000000|1000000000000000|0000000000000000|0010000000100000|0000000000000000" — Encoded pattern (edited via the node grid): 13 rows (low to high pitch) of steps separated by « | ».

- **Melody Keyboard** `clavier-melodie`
  - Summary: Plays a keyboard-recorded sequence and also exports a MIDI file.
  - Documentation: Replays a sequence of notes recorded on the block's virtual keyboard and synthesizes it to audio.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Tempo (slider) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Membrane Synth** `membrane-synth`
  - Summary: Generates a synthetic kick drum with Tone.js.
  - Documentation: Generates a synthetic kick drum using Tone.js MembraneSynth. The sound is rendered offline to directly produce an audio buffer. Adjust the note (pitch), duration, volume, pitch decay, octave range, decay and release.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Note (text) default "C2" — Base note of the kick (e.g. C2, A1). Lower notes produce a bigger kick.
    - Duration (number) default 1.5 s [0.1..5] step 0.1 — Total duration of the generated buffer. The sound is extended if the envelope exceeds this value.
    - Volume (number) default 80 % [0..100] step 1 — Output level of the sound.
    - Pitch decay (number) default 0.05 s [0.001..1] step 0.001 — Pitch envelope decay time.
    - Octaves (number) default 4 oct [0..10] step 0.1 — Pitch drop range in octaves.
    - Decay (number) default 0.4 s [0.01..2] step 0.01 — Amplitude envelope decay time.
    - Release (number) default 1.4 s [0.01..3] step 0.01 — Amplitude envelope release time.

- **Metal Synth** `metal-synth`
  - Summary: Generates a metallic sound (hi-hat, bell, cymbal) with Tone.js.
  - Documentation: Generates an inharmonic metallic sound (hi-hat, bell, cymbal) using Tone.js MetalSynth. The sound is rendered offline to directly produce an audio buffer. Adjust the note (pitch), duration, volume, harmonicity, modulation index, resonance, filter octaves and envelope.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Note (text) default "C5" — Base note (e.g. C5, G5). A high note sounds like a hi-hat; a lower note sounds like a bell.
    - Duration (number) default 2 s [0.1..5] step 0.1 — Total duration of the generated buffer.
    - Volume (number) default 80 % [0..100] step 1 — Output level of the sound.
    - Harmonicity (number) default 5.1 [0.1..10] step 0.1 — Frequency ratio between modulator and carrier.
    - Modulation index (number) default 32 [1..100] step 1 — Intensity of frequency modulation.
    - Resonance (number) default 4000 Hz [100..7000] step 10 — Base cutoff frequency of the highpass filter.
    - Octaves (number) default 1.5 oct [0..8] step 0.1 — Filter sweep range during the envelope.
    - Attack (number) default 0.001 s [0.001..0.5] step 0.001 — Envelope attack time (0 = instantaneous).
    - Decay (number) default 1.4 s [0.01..3] step 0.01 — Envelope decay time to the sustain level.
    - Release (number) default 0.2 s [0.01..3] step 0.01 — Envelope release time after the note ends.

- **Metronome** `metronome`
  - Summary: Generates a steady metronome click at a given tempo.
  - Documentation: Generates a metronome audio signal: a steady click at a given tempo (40-240 BPM), with time signature (4/4, 3/4, 2/4, 6/8, 5/4, 7/8). The first beat of each bar is accented (louder and higher). Three timbres: Click (short transient, noise), Woodblock (woody resonance) and Beep (brief sine). Useful for practice, setting a reference tempo or generating a click track for recording.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 120 BPM [40..240] step 1 — Speed in beats per minute.
    - Time signature (choice) default "4/4" options: 4/4 / 3/4 / 2/4 / 6/8 / 5/4 / 7/8 — Time signature. The first beat of each bar is accented.
    - Duration (number) default 10 s [1..60] step 1 — Total duration of the metronome.
    - Timbre (choice) default "Click" options: Click / Woodblock / Beep — Click sound. Click = short transient; Woodblock = woody resonance; Beep = brief sine.
    - Volume (number) default 90 % [0..100] — Output level, from 0 (silence) to 100%.

- **Multi-reservoir** `multi-reservoirs`
  - Summary: Multiple neural reservoirs in network (melody, bass, harmony, rhythm) — polyphonic emergence.
  - Documentation: Four neural reservoirs in network, each with a distinct musical role: melody (lead voice, octave 4), bass (low octave, long memory), harmony (held notes, sparse) and rhythm (determines when others play). The reservoirs influence each other via the « Influence » parameter: rhythm filters the active steps of other voices, creating emergent polyphonic coherence. The node outputs a stereo audio mix + four independent MIDI files (melody, bass, harmony, rhythm) to drive other synthesizers or drum machines. The rhythm MIDI track uses standard GM drum notes (kick, snare, hi-hat, etc.) and the « Drum kit » parameter selects the SoundFont preset for it. Each reservoir has its own parameters (neurons, connectivity) + global parameters (key, scale, tempo, timbre, seed). No training — emergence arises from interaction between random networks. Inspired by Allendia/EVY, pushed towards polyphony.
  - Inputs: none
  - Outputs: Audio (audio), Melody MIDI (midi), Bass MIDI (midi), Harmony MIDI (midi), Rhythm MIDI (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the scale.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues — Scale used to map activations to notes.
    - Tempo (number) default 120 BPM [40..240] step 1 — Speed in beats per minute.
    - Resolution (choice) default "1/8" options: 1/4 / 1/8 / 1/16 — Time division. 1/4 = quarter, 1/8 = eighth, 1/16 = sixteenth.
    - Bars (number) default 4 [1..64] step 1 — Number of bars to generate.
    - Timbre (choice) default "Triangle" options: Sine / Square / Saw / Triangle — Synthesis waveform.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new network each run).
    - Mel. neurons (number) default 15 [5..40] step 1 — Melody reservoir neurons.
    - Mel. connectivity (number) default 30 % [0..100] step 1 — Melody reservoir connectivity.
    - Mel. memory (number) default 30 % [0..100] step 1 — Melody reservoir memory.
    - Bass neurons (number) default 10 [5..30] step 1 — Bass reservoir neurons.
    - Bass connectivity (number) default 25 % [0..100] step 1 — Bass reservoir connectivity.
    - Bass octave (number) default 2 [1..4] step 1 — Bass octave.
    - Harm. neurons (number) default 8 [5..30] step 1 — Harmony reservoir neurons (held notes).
    - Harm. connectivity (number) default 20 % [0..100] step 1 — Harmony reservoir connectivity.
    - Rhythm neurons (number) default 12 [5..30] step 1 — Rhythm reservoir neurons (determines when others play).
    - Rhythm density (number) default 50 % [10..100] step 1 — Rhythm pattern density.
    - Drum kit (sf2instrument) default 16384 — Preset of the loaded global SoundFont to use for the rhythm MIDI track. Select a percussion kit (bank 128).
    - Drum transpose (number) default 0 demi-tons [-36..36] step 1 — Transpose the drum MIDI notes if the SoundFont drum kit is not mapped to General MIDI notes.
    - Influence (number) default 50 % [0..100] step 1 — Cross-influence of rhythm on other voices. 0 = independent, 100% = others only play on rhythmic steps.

- **Music Generator** `generateur-musical`
  - Summary: Generates a multi-track composition from a descriptive script. Audio output + three MIDI outputs (one per instrument).
  - Documentation: Script: genre=pop, tempo=120, cle=C, gamme=majeur, duree=30
  - Inputs: none
  - Outputs: Audio (audio / stereo), MIDI 1 (midi), MIDI 2 (midi), MIDI 3 (midi)
  - Parameters:
    - Genre (choice) default "pop" options: pop / rock / jazz / blues / classic / electro / hip hop / reggae / ambient — Musical style, which guides the harmonic and rhythmic choices.
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the scale.
    - Scale (choice) default "major" options: Major / minor — Scale used to pick notes (major, minor, pentatonic…).
    - Tempo (number) default 120 BPM [40..240] — Speed in beats per minute (BPM).
    - Duration (number) default 30 s [4..120] — Generated duration, in seconds.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.
    - Instrument 1 (choice) default "Piano" options: Piano / Electric piano / Acoustic guitar / Electric guitar / Organ / Harpsichord / Vibraphone / Marimba / Cords / Pad — Layer 1 — chords.
    - Instrument 2 (choice) default "Fretless bass" options: Fretless bass / Acoustic bass / Electric bass / Synth bass / Double bass / Slap bass — Layer 2 — bass.
    - Instrument 3 (choice) default "Marimba" options: Marimba / Flute / Trumpet / Sax alto / Nylon guitar / Violin / Lead synth / Music box / Xylophone / Cords — Layer 3 — melody.

- **MusicGen** `musicgen`
  - Summary: Generates music from a text prompt using Xenova/musicgen-small, an ONNX-converted version of Meta's MusicGen Small text-to-audio model, optimized to run locally in JavaScript environments via Transformers.js.
  - Documentation: Generates music from a text prompt using MusicGen-small (facebook/musicgen-small, 300M parameters), run in ONNX via Transformers.js. The model auto-downloads from HuggingFace on first use (~300 MB, cached by the browser). Generation is auto-regressive (sequential) and runs in a Web Worker to avoid blocking the UI. Write a descriptive prompt in English (e.g. « A happy upbeat pop song with electric guitars »), set the duration (3-30 s) and guidance (conditioning strength). First run is slower (download + model loading). Ideally connected to an « Audio Output » node to listen to the result.
  - Inputs: Prompt (text)
  - Outputs: Audio (audio / mono)
  - Parameters:
    - Prompt (text) default "A happy upbeat pop song with electric guitars" — Text description of the music to generate (English for best results).
    - Duration (slider) default 10 s [3..30] step 1 — Duration of the generated audio (3 to 30 seconds). Longer durations mean slower generation.
    - Guidance scale (slider) default 3 [0..10] step 0.5 — Strength of adherence to the text prompt. Higher values = more faithful but less varied.

- **Neural Reservoir** `reservoir-musical`
  - Summary: Generates emergent melody via random neural networks (inspired by Allendia/EVY). Audio output + MIDI output.
  - Documentation: Generates emergent melody via random neural networks (Reservoir Computing), inspired by Allendia's EVY plugin (Inria startup). A "reservoir" of a few neurons with fixed random weights (untrained) circulates a rhythmic impulse. Activations are mapped to a scale to produce melodic patterns. No training, no dataset, no copyright — patterns emerge from the random network structure, like a kaleidoscope. The node now has an audio output (rendered locally with the chosen timbre and volume) and a MIDI output (a MIDI file that can be connected to a Transposer/Quantizer, Arpeggiator or MIDI Output). Parameters: neuron count (5-50, few = catchy patterns, many = complex), connectivity, memory (leaking), spectral radius (<100% = stable, >100% = chaotic), scale, key, octave, tempo, resolution, note density, repetition, silence, seed, timbre, volume and instrument. Non-zero seed = same network = same melody. Seed 0 = new random network each run.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Neurons (number) default 15 [5..50] step 1 — Number of neurons in the reservoir. Few = short repetitive patterns; many = complex chaotic patterns.
    - Connectivity (number) default 30 % [0..100] step 1 — Probability of connection between neurons. Low = simple patterns; high = dense patterns.
    - Memory (number) default 30 % [0..100] step 1 — Leaking rate. High = long memory, slowly evolving patterns; low = brief reactions.
    - Spectral radius (number) default 90 % [50..150] step 1 — Network spectral radius. <100% = stable (converges); >100% = chaotic (diverges). 90% = melodic sweet spot.
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note (tonic) of the scale.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues / chromatic — Scale used to map network activations to notes.
    - Octave (number) default 4 [2..6] step 1 — Starting octave (notes can span 2 octaves above).
    - Tempo (number) default 120 BPM [40..240] step 1 — Speed in beats per minute.
    - Resolution (choice) default "1/8" options: 1/4 / 1/8 / 1/16 — Time division. 1/4 = quarter, 1/8 = eighth, 1/16 = sixteenth.
    - Bars (number) default 4 [1..64] step 1 — Number of bars to generate.
    - Timbre (choice) default "Triangle" options: Sine / Square / Saw / Triangle — Synthesis waveform.
    - Density (number) default 70 % [0..100] step 1 — Probability of producing a note at each step. High = dense melody; low = sparse melody.
    - Repetition (number) default 25 % [0..100] step 1 — Tendency to repeat the previous note. High = catchy patterns; low = continuous variation.
    - Silence (number) default 10 % [0..50] step 1 — Probability of silence at each step. Creates breathing room in the melody.
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new random network each run). Same seed = same network = same melody.
    - Volume (number) default 85 % [0..100] — Output level, from 0 (silence) to 100%.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Noise Generator** `generateur-bruit`
  - Summary: Generates white, pink or brownian noise.
  - Documentation: Generates noise — a random signal handy for testing filters and envelopes, or as raw sound material. White: all frequencies at equal level (flat, hissy spectrum). Pink: −3 dB per octave, perceptually balanced (rain-like). Brownian: −6 dB per octave, dark and muffled. Connect it to the Spectrum Analyzer or Spectrogram to visualize the coloration.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Type (choice) default "White" options: White / Pink / Brownian — White = all frequencies at equal level (flat spectrum). Pink = −3 dB/octave (perceptually balanced). Brownian = −6 dB/octave (dark, muffled). Connect to the Spectrum Analyzer to see the difference.
    - Duration (number) default 2 s [0.2..10] step 0.1 — Generated duration, in seconds.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Oscillator** `oscillateur`
  - Summary: Generates a pure waveform; the view shows the wave and its harmonics.
  - Documentation: Generates a pure waveform by additive synthesis (sum of harmonics, alias-free). The view shows a few periods of the wave on top and its harmonics below: a sine = a single bar; square/triangle = odd harmonics; sawtooth = all of them. Illustrates the timbre ↔ harmonics link.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Waveform (choice) default "Sine" options: Sine / Square / Sawtooth / Triangle — Waveform. Sine = a single frequency. Square/Triangle = odd harmonics. Sawtooth = all harmonics.
    - Frequency (number) default 220 Hz [20..4000] step 1 — Pitch (fundamental), in hertz.
    - Duration (number) default 1.5 s [0.2..5] step 0.1 — Duration of the generated tone.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Pluck Synth** `pluck-synth`
  - Summary: Generates a plucked string note using Karplus-Strong synthesis.
  - Documentation: Generates a plucked string note using Karplus-Strong synthesis with Tone.js PluckSynth. Adjust the note, attack noise, dampening, resonance and release. The sound is rendered offline.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Note (text) default "C4" — Plucked string note (e.g. C4, G3).
    - Duration (number) default 2 s [0.1..5] step 0.1 — Total duration of the generated buffer.
    - Volume (number) default 80 % [0..100] step 1 — Output level of the sound.
    - Attack noise (number) default 1 [0.1..20] step 0.1 — Amount of noise at the attack.
    - Dampening (number) default 4000 Hz [100..7000] step 10 — Cutoff frequency of the comb filter's lowpass.
    - Resonance (number) default 0.7 [0..1] step 0.01 — Resonance / sustain duration.
    - Release (number) default 1 s [0..3] step 0.01 — Time for the resonance to ramp down to zero.

- **Poly Synth** `poly-synth`
  - Summary: Generates a polyphonic chord with an ADSR envelope.
  - Documentation: Generates a polyphonic chord using Tone.js PolySynth. Each voice uses a simple oscillator (sine, square, sawtooth, triangle) with a full ADSR envelope. Enter notes separated by commas. The sound is rendered offline to directly produce an audio buffer.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Notes (text) default "C4,E4,G4" — Chord notes, comma-separated (e.g. C4,E4,G4).
    - Note duration (number) default 0.5 s [0.05..5] step 0.05 — Duration each note is held before release.
    - Volume (number) default 80 % [0..100] step 1 — Output level of the sound.
    - Waveform (choice) default "triangle" options: sine / square / sawtooth / triangle — Oscillator waveform.
    - Attack (number) default 0.01 s [0..1] step 0.001 — Envelope attack time (0 = instantaneous).
    - Decay (number) default 0.1 s [0..2] step 0.01 — Envelope decay time to the sustain level.
    - Sustain (number) default 0.3 niveau [0..1] step 0.01 — Envelope sustain level (0 = silence, 1 = maximum).
    - Release (number) default 1 s [0..3] step 0.01 — Envelope release time after the note ends.

- **Random Melody** `melodie-aleatoire`
  - Summary: Generates a random melody.
  - Documentation: Composes a random melody in the chosen key and scale, over the given number of bars. Audio output + MIDI output for chaining to other MIDI nodes.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / Eb / E / F / F# / G / G# / A / Bb / B — Root note (tonic) of the scale.
    - Scale (choice) default "Major" options: Major / Natural minor / Harmonic minor / Major pentatonic / Minor pentatonic — Scale used to pick notes (major, minor, pentatonic…).
    - Time signature (choice) default "4/4" options: 4/4 / 3/4 / 6/8 — Time signature (4/4, 3/4, 6/8…).
    - Tempo (number) default 100 BPM [40..240] — Speed in beats per minute (BPM).
    - Bars (number) default 4 [1..32] step 1 — Number of bars to generate.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Stable Audio 3** `stable-audio-3`
  - Summary: Generates stereo music from a text prompt using Stable Audio 3 (ONNX).
  - Documentation: Generates stereo music at 44.1 kHz from a text prompt using Stable Audio 3 small-music. The ONNX model (~640 MB) runs in the main process. Generation is slow (several minutes). Use an English prompt and the small-music model (music only).
  - Inputs: Prompt (text)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Prompt (text) default "A rhythmic electronic loop with deep bass and crisp drums" — Text description of the music to generate (English for best results).
    - Duration (slider) default 10 s [3..30] step 1 — Duration of the generated audio (seconds). The model adds 6 s of internal headroom.
    - Steps (slider) default 8 [1..20] step 1 — Number of ping-pong sampler steps. 8 = quality/speed sweet spot.
    - Seed (slider) default -1 [-1..999999] step 1 — Random seed. -1 = random.
    - Model path (text) default "" — Absolute or relative path of the Stable Audio 3 bundle (empty = bundled public/oonx/stable-audio-3-small-music).

- **Text → MIDI** `texte-vers-midi`
  - Summary: Converts a text notation (one note/chord per line) into MIDI + audio.
  - Documentation: Renders a simple text notation into a MIDI file and synthesized audio. One line = « note octave duration [velocity] », e.g. « C4 0.5 » or « C4+E4+G4 1 » (chord), « rest 0.5 » for a rest, « TEMPO 120 » at the top. Text comes from the input (blue port) or the parameter. Ideal after an AI node (Ollama, GPT-2) prompted to output this format.
  - Inputs: Text (text)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Notation (text) default "TEMPO 120
C4 0.5
E4 0.5
G4 0.5
C5 1
rest 0.5
A4+C5+E5 1" — Notation to convert, used when no text input is connected. One note/chord per line.
    - Tempo (number) default 120 BPM [40..240] step 1 — Default tempo (beats → seconds). A « TEMPO n » line in the text overrides it.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] step 1 — Synthesized audio volume.

### Image

- **Image input** `entree-image`
  - Summary: Loads an image file and passes it to its output.
  - Documentation: Loads an image file (PNG, JPEG…) from the inspector and passes it on its 'Image' output. Connect it to an Image Renderer to preview, to a Pixeltone to sonify, or to an Image Export to save.
  - Inputs: none
  - Outputs: Image (image)
  - Parameters:
    - Path (text) default "" — Path of the image file loaded from the inspector.

- **SVG Reader** `lecteur-svg`
  - Summary: Loads an SVG file and rasterizes it to a PNG image.
  - Documentation: Loads an SVG file from the inspector and rasterizes it to a PNG image at the chosen dimensions. The 'Image' output can be connected to an Image Renderer, a Pixeltone, or an Image Export.
  - Inputs: none
  - Outputs: Image (image)
  - Parameters:
    - Path (text) default "" — Path to the SVG file (updated automatically by the file selector).
    - Width (number) default 512 px [1..4096] step 1 — Width of the output PNG image.
    - Height (number) default 512 px [1..4096] step 1 — Height of the output PNG image.

### Text to Speech

- **Kokoro TTS** `tts-kokoro`
  - Summary: Local English text-to-speech with Kokoro-82M (ONNX).
  - Documentation: Local English text-to-speech using Kokoro-82M (ONNX, Transformers.js). Connect a « Text Source » node to the text input (blue port). Pick a voice (US or British English) and adjust the speed. The model downloads from HuggingFace on first use (~80 MB in q8, cached). Runs in a Web Worker.
  - Inputs: Text (text)
  - Outputs: Audio (audio / mono)
  - Parameters:
    - Voice (choice) default "af_heart" options: af_heart / af_alloy / af_aoede / af_bella / af_jessica / af_kore / af_nicole / af_nova / af_river / af_sarah / af_sky / am_adam / am_echo / am_eric / am_fenrir / am_liam / am_michael / am_onyx / am_puck / am_santa / bf_alice / bf_emma / bf_isabella / bf_lily / bm_daniel / bm_fable / bm_george / bm_lewis — Kokoro voice to use. The model (~82 M parameters) and voice are downloaded from HuggingFace on first use.
    - Speed (slider) default 1 [0.5..2] step 0.1 — Speaking speed (1 = normal speed).

- **MMS-TTS Multilingual** `tts-mms`
  - Summary: Multilingual text-to-speech (Meta MMS, 10+ languages).
  - Documentation: Multilingual text-to-speech using Meta MMS (Massively Multilingual Speech). Connect a « Text Source » node to the text input (blue port). Choose from 10+ languages (English, French, Spanish, German, Italian, Portuguese, Dutch, Romanian, Polish, Russian). Each language uses a dedicated MMS model that downloads on first use (~60 MB each, cached). Runs in a Web Worker.
  - Inputs: Text (text)
  - Outputs: Audio (audio)
  - Parameters:
    - Language (choice) default "English" options: English / French / Spanish / German / Italian / Portuguese / Dutch / Romanian / Polish / Russian — Language of the text to synthesize. Determines which MMS model is used.

- **Piper TTS** `tts-piper`
  - Summary: Local multilingual text-to-speech via Piper TTS (ONNX).
  - Documentation: Local multilingual text-to-speech using Piper TTS (ONNX). Connect a « Text Source » node to the text input (blue port). Choose a voice (Russian, English, French, German, Spanish). The ONNX voice model is downloaded from HuggingFace the first time, then cached.
  - Inputs: Text (text)
  - Outputs: Audio (audio)
  - Parameters:
    - Voice (choice) default "RU-irina-medium" options: RU-irina-medium / RU-ruslan-medium / EN-libritts_r-medium / FR-siwis-medium / DE-thorsten-medium / ES-davefx-medium — Piper voice to use. Russian voices are recommended for Russian. The ONNX voice model is downloaded from HuggingFace on first use, then cached.

- **SpeechT5 TTS** `tts-speecht5`
  - Summary: High-quality text-to-speech (Microsoft SpeechT5, English).
  - Documentation: High-quality text-to-speech using Microsoft SpeechT5. Connect a « Text Source » node to the text input (blue port). The model generates English speech with a natural voice. Choose from 7 preset voices (CMU Arctic embeddings): 2 US females (SLT, CLB), 2 US males (BDL, RMS), 1 Canadian male (JMK), 1 Scottish male (AWB) and 1 Indian male (KSP). The model downloads from HuggingFace on first use (~150 MB, cached). Runs in a Web Worker.
  - Inputs: Text (text)
  - Outputs: Audio (audio)
  - Parameters:
    - Voice (choice) default "US male (BDL)" options: US male (BDL) / US female (SLT) / US female (CLB) / US male (RMS) / Canadian male (JMK) / Scottish male (AWB) / Indian male (KSP) — Preset voice (CMU Arctic embeddings). BDL/RMS = US males; SLT/CLB = US females; JMK = Canadian male; AWB = Scottish male; KSP = Indian male.

- **Text Input** `source-texte`
  - Summary: Outputs user-entered text on its text output.
  - Documentation: Outputs user-entered text on its text output (blue port). Connect it to a text-to-speech node (SpeechT5, MMS-TTS), an AI script generator or any node accepting a text input.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Text (text) default "Hello, this is a test text." — Text to output. Will be sent on the text output (blue port).

## Traitement

### Analyse

- **Harmonic Analysis** `tonal-analyse`
  - Summary: Detects the key of a song and suggests a chord progression.
  - Documentation: Analyses audio and estimates its global key, then suggests a fitting progression (Pop, Jazz, Blues). « Key » output = estimated key with confidence, « Progression » = suggested roman numerals, « Detected chords » = chords detected over time. Connect the « Progression » output to « Chord Grid » to generate an accompaniment.
  - Inputs: Audio (audio)
  - Outputs: Key (text), Progression (text), Detected chords (text)
  - Parameters:
    - Style (choice) default "Pop" options: Pop / Jazz / Blues — Suggested progression style.

### Conversion

- **MIDI Transcriber** `transcripteur-midi`
  - Summary: Transcribes an audio signal into MIDI notes.
  - Documentation: Transcribes audio into MIDI notes, via monophonic pitch detection (FFT) or polyphonic (Basic Pitch ONNX).
  - Inputs: Audio (audio)
  - Outputs: MIDI (midi)
  - Parameters:
    - Method (choice) default "Monophonic (FFT)" options: Monophonic (FFT) / Polyphonic (Basic Pitch ONNX) — Transcription algorithm.
    - Onset threshold (number) default 10 % [1..50] — Note attack detection sensitivity.
    - Min note (number) default 36 [21..120] — Lowest MIDI note to detect.
    - Max note (number) default 96 [21..127] — Highest MIDI note to detect.
    - MIDI tempo (number) default 120 BPM [40..240] — Tempo of the generated MIDI file.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **MP3 → WAV** `convertisseur-mp3-wav`
  - Summary: Converts an audio stream to downloadable WAV.
  - Documentation: Makes the signal available as a downloadable WAV, while passing it through on the audio output.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Duration (control)
  - Parameters:
    none

- **WAV → MP3** `convertisseur-audio`
  - Summary: Converts an audio stream to downloadable MP3.
  - Documentation: Encodes the signal into a downloadable MP3 at the chosen quality, while passing it through on the audio output.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Duration (control)
  - Parameters:
    - Quality (number) default 192 kbps [64..320] — MP3 encoding bitrate, in kbps (higher = better quality, larger file).

### Effets

- **ADSR Envelope** `enveloppe-adsr`
  - Summary: Shapes the sound's volume over time (attack, decay, sustain, release).
  - Documentation: Shapes the sound's volume over time with four controls: Attack (rise time to peak), Decay (fall to the sustain level), Sustain (held level, not a duration) and Release (return to silence at the end). Short attack = percussive; long = swelling. The curve updates live.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Attack (number) default 10 ms [0..2000] step 1 — Rise time from silence to peak. Short = percussive; long = swelling sound.
    - Decay (number) default 100 ms [0..2000] step 1 — Fall time from peak to the sustain level.
    - Sustain (number) default 70 % [0..100] step 1 — Level (not a duration!) held through the body of the sound.
    - Release (number) default 200 ms [0..3000] step 1 — Time to return to silence at the end (the sound's « tail »).

- **AI Separator** `separateur-ia`
  - Summary: Separates audio sources via AI (Demucs 4/6 stems, MDX-Net).
  - Documentation: Splits a track into stems. Demucs (HT) = 4 stems (drums, bass, vocals, other). Demucs 6s = 6 stems (drums, bass, vocals, other, guitar, piano). MDX-Net = vocals + instrumental. Default models are bundled (public/oonx/) and loaded automatically. You may also load your own .onnx via the node button or provide a URL.
  - Inputs: Audio (audio)
  - Outputs: Drums (audio), Bass (audio), Vocals (audio), Other (audio), Guitar (audio), Piano (audio)
  - Parameters:
    - Model (choice) default "Demucs 6s" options: Demucs 6s / Demucs (HT) / MDX-Net — Separation architecture. Demucs (HT) = 4 stems, Demucs 6s = 6 stems (+ guitar + piano), MDX-Net = vocals/instrumental.
    - Model URL (text) default "" — URL of an .onnx model. Empty = default model from public/oonx/.

- **Amplifier** `amplificateur`
  - Summary: Amplification/ attenuation of the signal.
  - Documentation: Applies a constant gain in decibels to amplify or attenuate the whole signal.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Gain (number) default 0 dB [-60..60] — Gain applied to the signal, in decibels.

- **Audio Inverter** `inverseur-audio`
  - Summary: Inverts the signal.
  - Documentation: Reverses the signal in time: the track plays from end to start.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Auto-pan** `auto-pan`
  - Summary: Automatic left/right sweep (animated panning).
  - Documentation: Automatic stereo sweep: the sound moves periodically between left and right. Adjust the rate (sweep speed, 0.1 to 20 Hz) and depth (amplitude, 0 to 100%). At low frequencies, creates a floating effect; at high frequencies, approaches a Leslie/vibrato stereo effect.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 2 Hz [0.1..20] step 0.1 — Sweep speed (round trips per second).
    - Depth (slider) default 80 % [0..100] step 1 — Sweep depth (0% = static, 100% = extreme left to extreme right).

- **Beat Repeat / Stutter** `beat-repeat`
  - Summary: Captures and repeats a short segment at rhythmic intervals (stutter effect).
  - Documentation: Beat Repeat / Stutter: captures a short audio segment at rhythmic intervals synchronized to the tempo and repeats it several times with decay. Creates stutter, glitch and rhythmic repeat effects typical of electronic productions. Parameters: Tempo, Capture interval, Segment size, Repeats, Feedback and Mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Tempo (slider) default 120 BPM [40..240] step 1 — Tempo used to synchronize intervals and segments.
    - Interval (choice) default "1/4" options: 1/1 / 1/2 / 1/4 / 1/8 / 1/16 / 1/32 — Interval between two captures. 1/4 = one capture per beat, 1/8 = one per half beat, etc.
    - Size (choice) default "1/16" options: 1/32 / 1/16 / 1/8 / 1/4 / 1/2 — Length of the captured and repeated segment.
    - Repeats (slider) default 4 [1..8] step 1 — Number of times the captured segment is repeated at each interval.
    - Feedback (slider) default 40 % [0..95] step 1 — Attenuation of each repeat (0% = constant volume, 95% = fast decay).
    - Mix (slider) default 100 % [0..100] step 1 — Dry/wet balance.

- **Bitcrusher** `bitcrusher`
  - Summary: Bit quantization + downsampling (lo-fi).
  - Documentation: Simulates the low resolution of old D/A converters by reducing the bit depth (quantization) and sample rate (downsampling). At 8 bits, you get the 8-bit console sound; at 4 bits, the sound becomes very crunchy and aliased. Reducing the sample rate adds characteristic aliasing (spectral folding). Ideal for a retro, lo-fi or destructive effect. The mix controls the dry/wet balance.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Bits (number) default 8 [1..16] step 1 — Bit resolution (1-16). 8 = retro 8-bit sound; 4 = very crunchy.
    - Rate (number) default 22050 Hz [1000..44100] step 100 — Simulated sample rate. Lower = more broken/aliased sound.
    - Mix (number) default 100 % — Dry/wet balance. 100% = effect only.

- **Center/Side Extract** `extraction-centre-cote`
  - Summary: Separates stereo center from sides.
  - Documentation: Separates the center component (mono, common to both channels) from the side components, with independent balance.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Center (number) default 50 % — Center channel level.
    - Side (number) default 50 % — Side channel level.

- **Chopper** `chopper`
  - Summary: Rhythmic gate that chops the sound periodically (stutter/DJ effect).
  - Documentation: Rhythmic gate that chops the sound periodically — stutter/DJ effect. Adjust the rate (cuts per second, 0.5 to 20 Hz), ON segment length (1% = very short, 50% = square, 99% = near continuous) and type (Hard = abrupt, Soft = smooth). Ideal for pumping effects, rhythmic gating or extreme tremolo.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 4 Hz [0.5..20] step 0.5 — Chop speed (cuts per second).
    - Length (slider) default 50 % [1..99] step 1 — ON ratio in cycle (1% = very short, 50% = square, 99% = near continuous).
    - Type (choice) default "Hard" options: Hard / Soft — Hard = abrupt cut, Soft = smooth transition.

- **Chorus** `chorus`
  - Summary: Modulated stereo doubling.
  - Documentation: Layers slightly detuned, modulated copies of the signal to thicken and widen it in stereo.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Mix (number) default 40 % — Dry/wet balance.
    - Speed (number) default 0.8 Hz — LFO modulation speed.
    - Depth (number) default 5 ms — Detuning depth in ms.

- **Click Removal** `suppression-clics`
  - Summary: Click detection and removal.
  - Documentation: Detects brief clicks and crackles and replaces them with an interpolation of the neighbouring signal.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Threshold (number) default 5 × [1..50] step 1 — Detection sensitivity (multiple of median derivative). Higher = less sensitive (only big clicks). Lower = more sensitive.
    - Window (number) default 5 ms — Replacement window width.

- **Compressor** `compresseur`
  - Summary: Feed-forward compressor.
  - Documentation: Reduces dynamics by attenuating passages above the threshold, according to the chosen ratio, attack and release.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Threshold (number) default -20 dB [-60..0] step 1 — Level above which compression engages.
    - Ratio (number) default 4 ∶1 [1..20] step 0.5 — Compression ratio.
    - Attack (number) default 5 ms [0..200] step 1 — Compressor attack time.
    - Release (number) default 100 ms [5..1000] step 5 — Compressor release time.
    - Gain (number) default 0 dB [-12..24] step 1 — Output makeup gain.

- **Convolution Reverb (IR)** `reverbe-convolution`
  - Summary: Convolution reverb with synthetic IR (adjustable) or external IR file.
  - Documentation: Convolution reverb: generates a synthetic impulse response (IR) from your settings (room type, size, decay, pre-delay, damping) and convolves it with the signal. The IR is the « acoustic signature » of a space: the convolver superimposes it onto the signal to recreate its acoustics. You can also load an external IR file (WAV) via the node button — in that case the synthesis parameters are ignored. Adjust the mix to balance dry and wet signals.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Type (choice) default "Hall" options: Room / Hall / Plate / Spring / Cathedral — Room = small room (short, dense). Hall = large space (long tail). Plate = metallic reverb (dense, linear). Spring = spring reverb (characteristic, oscillating). Cathedral = very long, spectral.
    - Size (number) default 50 % [0..100] step 1 — Size of the simulated space. Affects reflection duration and density.
    - Decay (number) default 2 s [0.1..10] step 0.1 — Reverb tail decay time (approximate RT60).
    - Pre-delay (number) default 20 ms [0..200] step 1 — Delay before the first reflection. Separates dry signal from reverb (sense of space).
    - Damping (number) default 30 % [0..100] step 1 — High-frequency absorption. High = darker/muffled sound. Low = bright sound.
    - Mix (number) default 50 % [0..100] step 1 — Dry/wet balance.

- **DDSP Tone Transfer** `ddsp-tone-transfer`
  - Summary: Transfers the timbre of an audio clip to an instrument via a DDSP model (violin, flute, saxophone, trumpet).
  - Documentation: Transfers the timbre of an audio clip to another instrument via DDSP (Differentiable Digital Signal Processing). The SPICE model extracts pitch and loudness from the input audio, then a pretrained DDSP model resynthesizes the signal with the chosen timbre (violin, flute, tenor saxophone, trumpet). Requires an Internet connection to download SPICE and the instrument model (~3-4 MB). Output is mono at 48 kHz.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Instrument (choice) default "Violin" options: Violin / Flute / Tenor saxophone / Trumpet — Target instrument for the timbre transfer. The model downloads on first use (~3-4 MB).
    - Model URL (text) default "" — Custom URL of a DDSP checkpoint. If set, it overrides the selected instrument.

- **De-esser** `de-esser`
  - Summary: Dynamic sibilance compression.
  - Documentation: Dynamically attenuates sibilants (s, ch, sh, t, z) that stand out too much in a vocal recording. Works like a compressor targeted at a narrow frequency band (typically 5-9 kHz): a bandpass filter extracts the target band's energy, and when it exceeds the threshold, a reducing gain is applied to the full signal. Set the center frequency and band width, threshold (activation level), ratio (reduction strength), attack and release. Short attack = precise reaction to transients; medium release = natural transition.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Frequency (number) default 7000 Hz [2000..12000] step 100 — Center frequency of the target band (sibilances: 5-9 kHz).
    - Width (number) default 2000 Hz [200..6000] step 100 — Width of the target band (Q = frequency/width).
    - Threshold (number) default -20 dB [-60..0] step 1 — Band level above which attenuation engages.
    - Ratio (number) default 3 ∶1 [1..10] step 0.5 — Sibilance reduction ratio.
    - Attack (number) default 1 ms [0.1..50] step 0.1 — Reaction time (short = precise, long = smooth).
    - Release (number) default 50 ms [5..500] step 1 — Recovery time to normal gain.

- **Dereverb** `dereverberation`
  - Summary: Reverb attenuation.
  - Documentation: Attenuates the reverberation of a recording via spectral processing, tightening an overly reverberant sound.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Reduction (number) default 60 % — Reverb reduction strength.

- **Distortion** `distorsion`
  - Summary: Saturation / overdrive.
  - Documentation: Saturates the signal to add harmonics and grit, from light overdrive to full distortion.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Gain (number) default 50 % — Amount of saturation drive.

- **Drum Synth** `drum-synth`
  - Summary: Receives MIDI and plays it with percussion synthesizers (no SoundFont).
  - Documentation: Receives a MIDI file as input and renders it to audio with drum synthesizers (MembraneSynth, MetalSynth, NoiseSynth). General MIDI notes are mapped: kick (36), snare (38), hi-hat (42/46), crash (49), toms (45/47/48/50). Audio output + identical MIDI output for chaining. Ideal for avoiding dependency on a drum SoundFont.
  - Inputs: MIDI (midi)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - MIDI channel (number) default 10 [1..16] step 1 — MIDI channel containing the drum notes (10 = GM drum channel).
    - Volume (number) default 80 % [0..100] step 1 — Output level of the drum kit.

- **Echo** `echo`
  - Summary: Ping-pong delay/echo with feedback.
  - Documentation: Ping-pong delay/echo with feedback. Time sets the interval between repetitions, feedback controls how many repetitions occur, and spread controls the stereo sweep. Dry and wet signals are mixed at the output.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Time (slider) default 350 ms [50..2000] step 10 — Delay time between repetitions.
    - Feedback (slider) default 40 % [0..95] step 1 — Amount of signal fed back into the delay (more = more repetitions).
    - Spread (slider) default 50 % [0..100] step 1 — Stereo width of the echo (0% = mono, 100% = maximum left/right sweep).

- **Equalizer** `equaliseur`
  - Summary: 9-band equalizer.
  - Documentation: Nine-band equalizer: independently adjusts the gain of the 32 Hz, 64 Hz, 125 Hz, 250 Hz, 500 Hz, 1 kHz, 2 kHz, 4 kHz and 8 kHz bands. Ideal for finely sculpting a track's timbre.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - 32 Hz (number) default 0 dB [-24..24] step 1 — 32 Hz band gain.
    - 64 Hz (number) default 0 dB [-24..24] step 1 — 64 Hz band gain.
    - 125 Hz (number) default 0 dB [-24..24] step 1 — 125 Hz band gain.
    - 250 Hz (number) default 0 dB [-24..24] step 1 — 250 Hz band gain.
    - 500 Hz (number) default 0 dB [-24..24] step 1 — 500 Hz band gain.
    - 1 kHz (number) default 0 dB [-24..24] step 1 — 1 kHz band gain.
    - 2 kHz (number) default 0 dB [-24..24] step 1 — 2 kHz band gain.
    - 4 kHz (number) default 0 dB [-24..24] step 1 — 4 kHz band gain.
    - 8 kHz (number) default 0 dB [-24..24] step 1 — 8 kHz band gain.

- **Exciter / Aural Enhancer** `exciter`
  - Summary: Adds presence via harmonic distortion in the high mids.
  - Documentation: Adds presence and brightness via asymmetrical harmonic distortion in the high frequencies. Useful for bringing out a vocal, guitar or a master lacking definition. Amount controls saturation intensity, Frequency sets the high-pass cutoff, and Mix controls the dry/wet balance.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Amount (number) default 50 % [0..100] step 1 — Intensity of the asymmetrical distortion.
    - Frequency (number) default 3000 Hz [500..10000] step 100 — High-pass cutoff after distortion.
    - Mix (number) default 30 % [0..100] step 1 — Dry/wet balance.

- **Fade** `fondu`
  - Summary: Fade in/out.
  - Documentation: Applies a fade-in at the start and a fade-out at the end of the track, with adjustable durations.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - In (number) default 0.5 s — Fade-in duration.
    - Out (number) default 0.5 s — Fade-out duration.

- **Filter + Response** `reponse-filtre`
  - Summary: Filters the signal AND displays the frequency response curve.
  - Documentation: Filters the signal by the chosen type (lowpass, highpass, bandpass, notch) with adjustable cutoff frequency and resonance (Q). The view displays the filter's frequency response curve (gain in dB per frequency) in real time — useful to visually understand what the filter does to the spectrum. The curve updates instantly as you change parameters, even before execution.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Type (choice) default "Lowpass" options: Lowpass / Highpass / Bandpass / Notch — Filter type. Lowpass passes lows, highpass passes highs, bandpass keeps a band, notch removes a band.
    - Cutoff (number) default 1000 Hz [20..20000] step 1 — Filter hinge frequency (cutoff or band center).
    - Resonance (number) default 0.7 Q [0.5..12] step 0.1 — Quality factor Q: higher = a sharper peak at the cutoff.

- **Flanger** `flanger`
  - Summary: Variable delay modulation.
  - Documentation: Modulates a short variable delay to produce the characteristic jet-plane sweep.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Mix (number) default 50 % — Dry/wet balance.
    - Speed (number) default 0.5 Hz — LFO modulation speed.
    - Depth (number) default 3 ms — Modulation depth in ms.

- **Formant Shift** `shift-formants`
  - Summary: Formant shifting via LPC — change pitch and timbre independently (voice conversion).
  - Documentation: Formant shifting via LPC analysis. Separates voice into glottal source (pitch) and vocal tract filter (formants). Change pitch and formants independently — no helium effect. For male→female: Pitch +12, Formants 120%. For female→male: Pitch −12, Formants 80%.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Pitch (number) default 0  ½-ton [-12..12] step 1 — Pitch transposition in semitones. +12 = 1 octave higher. Applied to the glottal source without changing formants.
    - Formants (number) default 100 % [50..200] step 1 — Formant shift (vocal tract filter) in %. 100% = no change. >100% = higher formants (brighter/higher voice). <100% = lower formants (darker/lower voice). For male→female: Pitch +12, Formants 120%. For female→male: Pitch −12, Formants 80%.

- **Fractal Reverb** `reverb-fractale`
  - Summary: Convolution reverb whose impulse response is generated by a fractal pattern.
  - Documentation: Convolution reverb whose impulse response is built from a Cantor dust. Reflections are placed recursively: at each level, the time interval is divided into three and reflections are kept only on the outer thirds. Density controls the recursion depth, attenuation sets the amplitude decay per level, and diffusion spreads reflections in stereo. Adjust the mix to balance dry and wet signals.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Decay (number) default 3 s — Total duration of the impulse response.
    - Pre-delay (number) default 20 ms — Delay before the first reflections arrive.
    - Density (number) default 5 [1..8] step 1 — Fractal recursion depth (1-8). Higher = more reflections.
    - Decay gain (number) default 70 % [10..95] step 5 — Amplitude attenuation at each recursion level.
    - Diffusion (number) default 60 % — Stereo spread of reflections.
    - Damping (number) default 30 % — High-frequency absorption.
    - Mix (number) default 40 % — Dry/wet balance.

- **Gate/Expander** `gate-expandeur`
  - Summary: Dynamic gate or expander (cuts or attenuates signal below a threshold).
  - Documentation: Two dynamic effects in one node. Gate: cuts the signal when it drops below a threshold (useful for removing background noise between phrases, hiss, reverb tails). Expander: gradually attenuates signal below threshold by a ratio (reverse compressor — gentler than a gate). Set the threshold (in dB), attack and release (transition times), maximum floor attenuation (cut level in Gate mode, limit in Expander mode) and ratio (Expander mode only). Ideal for cleaning up a vocal or instrumental recording.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Mode (choice) default "Gate" options: Gate / Expander — Gate = cuts signal below threshold (fixed attenuation to floor). Expander = gradually attenuates signal below threshold by ratio (reverse compressor).
    - Threshold (number) default -40 dB [-80..0] step 1 — Level below which the gate/expander engages.
    - Ratio (number) default 4 ∶1 [1..20] step 0.5 — Expander only: expansion ratio below threshold. Ignored in Gate mode.
    - Attack (number) default 1 ms [0.1..100] step 0.1 — Reaction time when signal drops below threshold.
    - Release (number) default 100 ms [1..1000] step 1 — Recovery time when signal rises above threshold.
    - Attenuation (number) default 40 dB [0..80] step 1 — Maximum floor attenuation. Gate = cut level; Expander = attenuation limit.

- **Granular Freeze** `granular-freeze`
  - Summary: Loops a grain with size and pitch control.
  - Documentation: Extracts a small grain at the chosen position and loops it across the whole duration. Control grain size, pitch transposition and mix. Useful for creating drone textures, freeze effects or abstract granular sounds.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Grain size (number) default 50 ms [5..500] step 1 — Size of the looped grain.
    - Pitch (number) default 0 st [-24..24] step 1 — Grain pitch shift in semitones.
    - Position (number) default 0 % [0..100] step 1 — Position in the file where the grain is extracted.
    - Mix (number) default 50 % [0..100] step 1 — Dry/wet balance.

- **Harmonizer / Octaver** `harmonizer`
  - Summary: Adds pitch-shifted voices (octave, fifth…) under the original.
  - Documentation: Adds up to two pitch-shifted voices under the original signal. Set each voice's interval in semitones (12 = octave up, -12 = octave down, 7 = fifth) and its mix level. Perfect for thickening a guitar or creating simple harmonies.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Voice 1 (number) default 12 st [-24..24] step 1 — Interval of first voice in semitones. 12 = octave up, -12 = octave down, 7 = fifth.
    - Mix 1 (number) default 30 % [0..100] step 1 — Level of first voice.
    - Voice 2 (number) default -12 st [-24..24] step 1 — Interval of second voice in semitones.
    - Mix 2 (number) default 30 % [0..100] step 1 — Level of second voice.

- **Limiter** `limiteur`
  - Summary: Peak limiter for mastering.
  - Documentation: Peak limiter for mastering: instant attack, adjustable release and output ceiling. Reduces peaks above the threshold with an infinite ratio, then applies makeup gain so the ceiling reaches the target value. Ideal for gaining loudness without clipping.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Threshold (number) default -3 dB [-40..0] step 1 — Level above which limiting engages.
    - Release (number) default 50 ms [1..1000] step 1 — Time to return to normal gain after a peak.
    - Ceiling (number) default -1 dB [-40..0] step 0.5 — Maximum output level.

- **Logistic auto-pan** `auto-pan-logistique`
  - Summary: Left-to-right sweep following a logistic curve.
  - Documentation: Progressive automatic stereo sweep: the panning moves from left to right following a logistic curve. The Center (0-100%) sets the moment of the fastest transition, Steepness (0.1-50) controls the curve's sharpness (higher = more abrupt), and Mix sets the dry/wet balance. Useful for panning movements that appear slowly then accelerate, or vice versa.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Center (slider) default 50 % [0..100] step 1 — Midpoint of the logistic transition (0% = start, 100% = end).
    - Steepness (slider) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve (higher = very fast transition).
    - Mix (slider) default 100 % [0..100] step 1 — Dry/wet balance.

- **Logistic chopper** `chopper-logistique`
  - Summary: Rhythmic gate whose depth grows following a logistic curve.
  - Documentation: Rhythmic gate whose chopping depth rises along a logistic curve: the effect is inaudible at the start, then the gate becomes more and more pronounced up to its maximum depth. Adjust the rate (cuts per second, 0.5 to 20 Hz), ON segment length, type (Hard/Soft), maximum depth (0 to 100%), center (midpoint of the transition), steepness and mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 4 Hz [0.5..20] step 0.5 — Chop speed (cuts per second).
    - Length (slider) default 50 % [1..99] step 1 — ON ratio in cycle (1% = very short, 50% = square, 99% = near continuous).
    - Type (choice) default "Hard" options: Hard / Soft — Hard = abrupt cut, Soft = smooth transition.
    - Depth (slider) default 50 % [0..100] step 1 — Maximum gate depth reached at the end of the transition (0% = no effect, 100% = full gate).
    - Center (slider) default 50 % [0..100] step 1 — Midpoint of the logistic transition (0% = start, 100% = end).
    - Steepness (slider) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve (higher = very fast transition).
    - Mix (slider) default 100 % [0..100] step 1 — Dry/wet balance.

- **Logistic echo** `echo-logistique`
  - Summary: Echo whose feedback grows following a logistic curve.
  - Documentation: Echo whose feedback rises along a logistic curve: the effect is inaudible at the start, then repetitions become more and more present up to the maximum feedback. Adjust the delay between repetitions (50 to 2000 ms), the maximum feedback (0 to 95%), the center (midpoint of the transition), the steepness and the mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Time (slider) default 350 ms [50..2000] step 10 — Delay time between repetitions.
    - Feedback (slider) default 40 % [0..95] step 1 — Maximum feedback reached at the end of the transition (0% = single repeat, 95% = long tail).
    - Center (slider) default 50 % [0..100] step 1 — Midpoint of the logistic transition (0% = start, 100% = end).
    - Steepness (slider) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve (higher = very fast transition).
    - Mix (slider) default 50 % [0..100] step 1 — Dry/wet balance.

- **Logistic Paulstretch** `paulstretch-logistique`
  - Summary: Extreme time-stretch that grows in progressively.
  - Documentation: Logistic Paulstretch: extreme time-stretch grows in progressively following a logistic curve. At the start the signal is intact, then it gradually transforms into a stretched texture up to the maximum factor. Parameters: max Stretch, Window, Center, Steepness and Mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Stretch (number) default 8 × [1..100] step 1 — Maximum stretch factor reached at the end of the transition.
    - Window (number) default 0.25 s [0.01..1] step 0.01 — STFT window size in seconds.
    - Center (number) default 50 % [0..100] step 1 — Midpoint of the logistic transition.
    - Steepness (number) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve.
    - Mix (number) default 100 % [0..100] step 1 — Dry/wet balance.

- **Logistic tremolo** `tremolo-logistique`
  - Summary: Tremolo whose depth grows following a logistic curve.
  - Documentation: Tremolo whose modulation depth rises along a logistic curve: the effect is inaudible at the start, then grows to its maximum depth. Adjust the rate (speed, 0.1 to 20 Hz), the maximum depth (0 to 100%), the center (midpoint of the transition), the steepness and the mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 5 Hz [0.1..20] step 0.1 — Modulation rate (vibrations per second).
    - Depth (slider) default 50 % [0..100] step 1 — Maximum modulation depth (0% = no effect, 100% = volume fully cut).
    - Center (slider) default 50 % [0..100] step 1 — Midpoint of the logistic transition (0% = start, 100% = end).
    - Steepness (slider) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve (higher = very fast transition).
    - Mix (slider) default 100 % [0..100] step 1 — Dry/wet balance.

- **Logistic vibrato** `vibrato-logistique`
  - Summary: Vibrato whose depth grows following a logistic curve.
  - Documentation: Vibrato whose modulation depth rises along a logistic curve: the vibrato is inaudible at the start, then grows to its maximum depth. Adjust the rate (speed, 0.1 to 20 Hz), the maximum depth (0 to ±2 semitones), the center (midpoint of the transition), the steepness and the mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 5 Hz [0.1..20] step 0.1 — Modulation speed (oscillations per second).
    - Depth (slider) default 50 % [0..100] step 1 — Maximum pitch modulation depth (0% = none, 100% = ±2 semitones).
    - Center (slider) default 50 % [0..100] step 1 — Midpoint of the logistic transition (0% = start, 100% = end).
    - Steepness (slider) default 10 [0.1..50] step 0.1 — Steepness of the logistic curve (higher = very fast transition).
    - Mix (slider) default 100 % [0..100] step 1 — Dry/wet balance.

- **Loop** `simple-boucle`
  - Summary: Repeats the whole signal a given number of times.
  - Documentation: Replays the whole input « Repeats » times in a row. The Fade parameter can smooth each join; at 0 ms the join is hard.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Repeats (number) default 4 [1..32] step 1 — Number of times the input is replayed in a row.
    - Fade (number) default 0 ms [0..100] — Crossfade at each join between two repetitions. 0 = no crossfade (hard join).

- **MIDI Arpeggiator** `arpegiateur-midi`
  - Summary: Arpeggiates chords from a MIDI file according to a pattern and direction.
  - Documentation: Turns chords from a MIDI file into arpeggios. Detects simultaneous notes (chords) and arpeggiates them according to a direction (up, down, up-down, random), an intra-chord repetition pattern (1232, 1321…), a speed (1/8, 1/16, 1/32, triplets) and an octave span (1-4, each octave adds +12 semitones). Note length is adjustable (staccato to legato). The transformed file is output on the MIDI port — connect it to a « MIDI Output » node to listen.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Direction (choice) default "Up" options: Up / Down / UpDown / DownUp / Random — Order in which chord notes are played. Up = low to high ; Down = high to low ; UpDown = back and forth ; Random = random order.
    - Pattern (choice) default "Straight" options: Straight / 1232 / 12321 / 1321 / 1213 — Intra-chord repetition pattern (1=low note, 2=mid, 3=high). « Straight » = plays notes in the direction order.
    - Speed (choice) default "1/16" options: 1/8 / 1/16 / 1/32 / 1/8 triplet / 1/16 triplet — Arpeggio speed (time division).
    - Octaves (number) default 1 [1..4] step 1 — Number of octaves the arpeggio spans (each octave adds +12 semitones).
    - Note length (number) default 50 % [10..100] step 5 — Length of each arpeggiated note as a percentage of the step time. 100% = legato, 50% = staccato.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **MIDI Sampler** `sampler-midi`
  - Summary: Plays incoming MIDI notes with an audio sample loaded from the inspector.
  - Documentation: Receives MIDI notes at the input and plays them with an audio sample loaded from the inspector. Each MIDI note is transposed from the « Reference note » (the original pitch of the sample). The audio output contains the melody played with the sample's timbre. The MIDI output passes notes through unchanged, allowing chaining to other MIDI nodes. Connect a MIDI Player, a sequencer or a MIDI reservoir to the input, then load a short audio file (percussion, voice, instrument) in the inspector.
  - Inputs: MIDI (midi)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Volume (number) default 80 % [0..100] step 1 — Output volume.
    - Reference note (number) default 60 [21..108] step 1 — MIDI note matching the original pitch of the sample (60 = middle C).

- **MIDI Transposer/Quantizer** `transposeur-quantiseur-midi`
  - Summary: Transposes and/or quantizes a MIDI file.
  - Documentation: Takes a MIDI file and transforms it: transposition (±24 semitones) and/or rhythmic quantization (snapping note onsets to a grid: 1/4, 1/8, 1/16, 1/32, triplets). Option to also quantize note ends. The transformed file is output on the MIDI port — connect it to a « MIDI Output » node to listen. Useful for correcting imprecise human recordings or adapting a melody to another key.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Transpose (number) default 0  ½-ton [-24..24] step 1 — Transposition in semitones (−24 to +24). 0 = no transposition.
    - Quantization (choice) default "1/16" options: None / 1/4 / 1/8 / 1/16 / 1/32 / 1/8 triplet / 1/16 triplet — Quantization grid for note onsets. Snaps notes to the chosen rhythmic grid.
    - Quantize ends (choice) default "No" options: No / Yes — If « Yes », note ends are also snapped to the grid (may shorten/lengthen notes).
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Multiband Compressor** `compresseur-multibande`
  - Summary: 3-band compressor with independent thresholds/ratios.
  - Documentation: Compressor split into three bands (low, mid, high). Each band is isolated by a crossover and compressed with its own threshold and ratio. Ideal for controlling lows without affecting highs, or adding punch to the mids without squashing the bass.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Low threshold (number) default -20 dB [-60..0] step 1 — Compressor threshold for the low band.
    - Low ratio (number) default 4 ∶1 [1..20] step 0.5 — Compressor ratio for the low band.
    - Mid threshold (number) default -20 dB [-60..0] step 1 — Compressor threshold for the mid band.
    - Mid ratio (number) default 4 ∶1 [1..20] step 0.5 — Compressor ratio for the mid band.
    - High threshold (number) default -20 dB [-60..0] step 1 — Compressor threshold for the high band.
    - High ratio (number) default 4 ∶1 [1..20] step 0.5 — Compressor ratio for the high band.
    - Attack (number) default 5 ms [0..200] step 1 — Common attack time for all bands.
    - Release (number) default 100 ms [5..1000] step 5 — Common release time for all bands.
    - Low freq (number) default 250 Hz [40..1000] step 10 — Crossover between low and mid bands.
    - High freq (number) default 4000 Hz [1000..12000] step 100 — Crossover between mid and high bands.

- **Noise Profile** `profil-bruit`
  - Summary: Captures the spectral profile of a noise.
  - Documentation: Analyses a noise-only passage and produces a spectral profile, to feed into « Noise Reduction ».
  - Inputs: Audio (audio)
  - Outputs: Profile (control)
  - Parameters:
    none

- **Noise Reduction** `reduction-bruit`
  - Summary: Spectral noise subtraction.
  - Documentation: Subtracts background noise from the signal using a noise profile captured on a silent passage (« Noise Profile » block).
  - Inputs: Audio (audio), Profile (control)
  - Outputs: Audio (audio)
  - Parameters:
    - Mode (choice) default "Spectral" options: Spectral / Notches — Spectral = standard power subtraction. Notches = dynamic notch filters on the strongest profile frequencies (useful for hum/buzz).
    - Reduction (number) default 100 % [0..100] step 1 — (Spectral mode) Percentage of the noise power subtracted from the signal. 100% = full subtraction, 0% = no effect.
    - Floor (number) default 1 % [0..100] step 1 — (Spectral mode) Minimum residual power level (percentage of the noisy signal power). 0% = maximum denoising, may create musical artifacts.
    - Notches (number) default 50 [1..100] step 1 — (Notches mode) Maximum number of notch filters applied. Increase if the hum has many harmonics.
    - Q (number) default 10 [1..50] step 1 — (Notches mode) Notch filter selectivity. Higher Q = narrower removed band. For close harmonics, leave Q = 10.

- **Normalizer** `normaliseur`
  - Summary: Level normalization.
  - Documentation: Adjusts overall gain to bring the signal peak to the target level, without changing dynamics.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Level (number) default -3 dB [-40..0] step 0.5 — Target peak level in dB.

- **Octaver** `octaver`
  - Summary: Adds an upper and/or lower octave.
  - Documentation: Generates up to TWO extra voices — hence the two sliders: "Octave up" sets the volume of the voice one octave above, "Octave down" the voice one octave below. Set either to 0 to add a single voice. "Mix" then balances the original against the added voices. Monophonic technique (analog pedal style): works best on single-note sources (voice, bass, lead).
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Octave up (slider) default 50 % [0..100] step 1 — Volume of the added voice one octave ABOVE (frequency doubled by rectification).
    - Octave down (slider) default 50 % [0..100] step 1 — Volume of the added voice one octave BELOW (period doubled by polarity flipping).
    - Mix (slider) default 50 % [0..100] step 1 — Dry / added-voices balance. 0% = dry only, 100% = octaves only.

- **Paulstretch** `paulstretch`
  - Summary: Extreme phase-randomization time-stretch (stereo).
  - Documentation: Paulstretch: extreme time-stretch by randomizing the phases of the STFT. The signal is sliced into large windows, phases are randomized in each window, then the pieces are overlap-added. This produces a smooth, floating sound texture, ideal for drones or ambient textures. Each channel is processed independently: a stereo input stays stereo. Parameters: Stretch (stretch factor, 1 to 100×) and Window (STFT window size in seconds, 0.01 to 1 s).
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Stretch (number) default 8 × [1..100] step 1 — Stretch factor. 1 = no effect, 8 = 8× longer.
    - Window (number) default 0.25 s [0.01..1] step 0.01 — STFT window size in seconds. Large = smooth texture, small = more transients.

- **Phase Vocoder Pitch** `phase-vocoder-tonalite`
  - Summary: Transposes pitch via phase vocoder (frequency-domain), without changing duration.
  - Documentation: Transposes pitch via phase vocoder (FFT frequency-domain processing), without changing the track duration. The algorithm stretches the signal in time then resamples it back to the original length. Alternative to native pitch-shift for creative effects.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Pitch (number) default 0 st [-12..12] step 0.5 — Pitch shift in semitones. 0 = original, +12 = one octave up, -12 = one octave down.

- **Phase Vocoder Tempo** `phase-vocoder-tempo`
  - Summary: Changes tempo via phase vocoder (frequency-domain), with transient detection.
  - Documentation: Changes tempo via phase vocoder (FFT frequency-domain processing). The « transients » option enables transient detection to preserve drum/pluck attacks. Alternative to native time-stretch and SoundTouch for smoother results at extreme ratios.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 1 x [0.25..4] step 0.01 — Tempo factor. 1 = original, 2 = 2x faster, 0.5 = 2x slower.

- **Phaser** `phaser`
  - Summary: All-pass filter cascade modulated by LFO (sweeping effect).
  - Documentation: All-pass filter cascade with a LFO-modulated cutoff frequency. Creates moving peaks and notches in the spectrum — the "sweeping" effect characteristic of analog synths and guitars (Van Halen, Pink Floyd). Adjust rate, depth, number of stages (2 to 8, more = stronger) and mix.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 0.5 Hz [0.05..10] step 0.05 — Modulation speed (sweeps per second).
    - Depth (slider) default 80 % [0..100] step 1 — Frequency sweep range.
    - Stages (slider) default 4 [2..8] step 1 — Number of all-pass stages (more = stronger effect).
    - Mix (slider) default 50 % [0..100] step 1 — Mix between dry and wet signal.

- **Ping-Pong Echo** `echo-ping-pong`
  - Summary: Stereo ping-pong echo.
  - Documentation: Echo whose repeats bounce alternately between the left and right channels.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Time (number) default 250 ms — Delay between repeats.
    - Feedback (number) default 35 % — Amount fed back.
    - Pan (number) default 80 % — Left/right balance.

- **Pitch Glissando** `glissando-tonalite`
  - Summary: Pitch glissando from one pitch to another.
  - Documentation: Pitch glissando: the transposition continuously evolves between the start and end values (in semitones), while keeping the total duration. The effect is produced by a variable-speed playback whose rate is normalized across the track length. If both pitches are equal, the node behaves like a static pitch shift.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Start (number) default 0 st [-24..24] step 0.5 — Start pitch in semitones.
    - End (number) default 12 st [-24..24] step 0.5 — End pitch in semitones.

- **Pitch Shift** `changement-tonalite`
  - Summary: Pitch shift.
  - Documentation: Transposes the pitch by a given number of semitones, without changing the track duration.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Semitones (number) default 2 [-24..24] step 1 — Transposition in semitones.

- **Progressive Reverb** `reverb-progressive`
  - Summary: Progressive reverb (dry→wet).
  - Documentation: Reverb whose mix gradually evolves from dry to wet over an adjustable fade duration.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Size (number) default 50 — Simulated room size.
    - Start (number) default 0 — Wet mix at start (0=dry only).
    - End (number) default 50 — Wet mix after fade completes.
    - Fade (number) default 8 s — Duration of the progressive fade.

- **Pure Data** `pure-data`
  - Summary: Runs a Pure Data patch (.pd) on the input audio.
  - Documentation: Runs a Pure Data patch (.pd) on the input audio. The patch is interpreted by libpd in a WebAssembly AudioWorklet. Load the .pd file from the node button. The input audio is sent to [adc~] objects and the output is captured from [dac~] objects. Choose the object library (vanilla, cyclone, else, full) depending on the objects used by the patch.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Libraries (choice) default "vanilla" options: vanilla / cyclone / else / full — Set of Pd objects available to the patch. vanilla = core objects, cyclone/else = common externals, full = everything.
    - Output channels (slider) default 2 ch [1..8] step 1 — Number of channels of the audio output. The patch must write to the matching dac~ channels.
    - Bang on start (choice) default "yes" options: yes / no — Send a bang to the [loadbang] object when audio starts.
    - Patch (text) default "" — Identifier of the loaded patch (updated automatically by the file picker). Used to invalidate the cache when the file changes.

- **Random Slice** `decoupe-aleatoire`
  - Summary: Slices a track into equal parts and rearranges them (random, original or reverse order).
  - Documentation: Slices an audio track into equal parts and rearranges the slices in a chosen order. Random mode = random order, Original = original order, Reverse = reversed order. The Parts parameter sets the number of slices (2 to 64), Crossfade adds a short fade at the joints to avoid clicks, and Seed lets you reproduce the same random order (0 = new order on each run). Useful for creating rhythmic variations, glitch or remix effects.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Parts (slider) default 8 [2..64] step 1 — Number of equal slices the track is cut into.
    - Crossfade (slider) default 5 ms [0..100] step 1 — Crossfade duration between slices to avoid clicks.
    - Mode (choice) default "Random" options: Random / Original / Reverse — Rearrangement order: random, original or reversed.
    - Seed (slider) default 0 [0..9999] step 1 — Random seed (0 = new order each run). Same seed = same slice order.

- **Resonance Audio** `resonance-audio`
  - Summary: Binaural 3D spatialization of a sound using Resonance Audio (HRTF + room model).
  - Documentation: Spatializes a sound in 3D using the Resonance Audio SDK (Google). The input is mixed to mono, positioned in a 3D space with a configurable room model, and rendered as binaural stereo (HRTF). Parameters: source X/Y/Z position, room dimensions, wall material.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Source X (slider) default 2 [-10..10] step 0.1 — Left/right position of the source (meters).
    - Source Y (slider) default 0 [-10..10] step 0.1 — Up/down position of the source (meters).
    - Source Z (slider) default 0 [-10..10] step 0.1 — Front/back position of the source (meters).
    - Width (slider) default 20 [1..100] step 0.5 — Room width (meters).
    - Height (slider) default 10 [1..100] step 0.5 — Room height (meters).
    - Depth (slider) default 20 [1..100] step 0.5 — Room depth (meters).
    - Material (choice) default "plaster-smooth" options: transparent / acoustic-ceiling-tiles / brick-bare / brick-painted / concrete-block-coarse / concrete-block-painted / curtain-heavy / fiber-glass-insulation / glass-thin / glass-thick / grass / linoleum-on-concrete / marble / metal / plywood / plaster-smooth / wood-panel — Material applied to the six room surfaces.

- **Reverb** `reverberation`
  - Summary: Convolution reverb.
  - Documentation: Simulates room acoustics via convolution. Size and decay set the extent and length of the reverb tail.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Size (number) default 50 % — Simulated room size.
    - Decay (number) default 2 s — Reverb decay time.
    - Mix (number) default 50 % — Dry/wet balance.

- **Reverse Echo** `echo-inverse`
  - Summary: Reverse echo: attenuated repetitions build up before the main sound.
  - Documentation: Reverse echo: attenuated repetitions build up BEFORE the main sound. Principle: reverse the signal, apply a normal echo, then reverse the result. This produces a build-up of pre-echos that grow louder until the main sound hits. Adjust the time between repetitions and the feedback (number and decay of repetitions).
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Time (slider) default 350 ms [50..2000] step 10 — Delay time between repetitions.
    - Feedback (slider) default 40 % [0..95] step 1 — Amount of signal fed back (more = more repetitions and longer build-up).

- **Ring Modulator** `ring-modulator`
  - Summary: Ring modulation (carrier multiplication).
  - Documentation: Multiplies the signal by a sine wave (carrier), producing sidebands — the sum and difference frequencies between the signal and the carrier. At a given carrier frequency (e.g. 200 Hz), a 440 Hz note produces components at 240 and 640 Hz. Characteristic effect of telephone rings, metallic/robotic voices and alien textures. Set the carrier frequency (1-8000 Hz) and mix (100% = effect only).
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Frequency (number) default 200 Hz [1..8000] step 1 — Carrier frequency. Produces sum and difference frequencies (sidebands).
    - Mix (number) default 100 % — Dry/wet balance.

- **Sample Formula** `formule-echantillons`
  - Summary: Applies a mathematical expression to each sample of the signal.
  - Documentation: Applies a mathematical expression to each sample of the signal. Variables: x (current value), t (time in s), i (index), c (channel), ch (channel count), sr (sample rate). For example, y = x * 0.5 halves the volume; y = sin(t * 2 * pi * 440) + x adds a 440 Hz sine. The output is scaled by the Volume parameter.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Formula (text) default "sin(t * 2 * ft * 440) + x" — Mathematical expression giving the output value of each sample. Variables: x (current value), t (time in seconds), i (sample index), c (channel), ch (channel count), sr (sample rate).
    - Volume (number) default 80 % [0..100] — Output gain.

- **Slide Stretch** `etirement-glissant`
  - Summary: Time-stretch with a factor that gradually changes from start to end.
  - Documentation: Time-stretch with a factor that gradually changes from start to end. Creates a continuous acceleration or deceleration effect ("slide"). Set the start and end factors (0.25x to 4x): e.g. start=1 (normal) and end=4 (slow) creates a gradual slowdown. The algorithm slices the signal into segments, applies a phase vocoder with an interpolated factor, and rejoins segments with a crossfade.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Start (slider) default 1 x [0.25..4] step 0.05 — Stretch factor at the start (0.25 = 4x faster, 1 = normal, 4 = 4x slower).
    - End (slider) default 2 x [0.25..4] step 0.05 — Stretch factor at the end.

- **SoundTouch Pitch** `soundtouch-tonalite`
  - Summary: Changes pitch while preserving duration (quality pitch-shift).
  - Documentation: Transposes audio pitch while preserving duration, using the SoundTouch algorithm (advanced phase vocoder). Higher-quality alternative to the native « Pitch Change » node, especially on voice.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Pitch (number) default 0 st [-12..12] step 0.5 — Pitch shift in semitones. 0 = original, +12 = one octave up, -12 = one octave down.

- **SoundTouch Rate** `soundtouch-rate`
  - Summary: Changes playback rate (tempo + pitch together), like a tape player.
  - Documentation: Changes audio playback rate (tempo + pitch together), like a tape player or sampler. Uses the SoundTouch algorithm. At 2×, the track lasts half as long and sounds one octave higher.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Rate (number) default 1 x [0.25..4] step 0.01 — Overall playback rate. 1 = original, 2 = 2x faster and higher, 0.5 = 2x slower and lower.

- **SoundTouch Tempo** `soundtouch-tempo`
  - Summary: Changes tempo while preserving pitch (quality time-stretch).
  - Documentation: Changes audio tempo while preserving pitch, using the SoundTouch algorithm (advanced phase vocoder). Higher-quality alternative to the native « Tempo Change » node, especially on voice and harmonic signals.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Tempo (number) default 1 x [0.25..4] step 0.01 — Tempo factor. 1 = original, 2 = 2x faster, 0.5 = 2x slower.

- **Spectral Formula** `formule-spectrale`
  - Summary: Modifies the signal spectrum by mathematical expressions on magnitude and phase.
  - Documentation: Modifies the signal spectrum by mathematical expressions applied to each frequency bin. Variables: mag (current magnitude), phase (current phase), freq (frequency in Hz), bin (bin index), N (FFT size), sr (sample rate). For example, mag * 2 doubles the spectral gain; mag * (freq > 1000) keeps only frequencies above 1 kHz. Uses STFT with overlap-add.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Magnitude (text) default "mag * 2" — Expression for the magnitude of each spectral bin. Variables: mag, phase, freq (Hz), bin, N (FFT size), sr.
    - Phase (text) default "" — Expression for the phase of each bin (leave empty to leave unchanged). Variables: mag, phase, freq, bin, N, sr.
    - FFT (number) default 2048 éch. [64..8192] step 64 — FFT size (rounded up to next power of 2).

- **Stereo Delay** `delay-stereo`
  - Summary: Independent left/right delay.
  - Documentation: Repeats the signal with an independently adjustable left/right delay, creating a stereo echo. Feedback sets the number of repeats.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Time L (number) default 250 ms — Left channel delay.
    - Time R (number) default 375 ms — Right channel delay.
    - Feedback (number) default 40 % — Amount of signal fed back.
    - Mix (number) default 35 % — Dry/wet balance.

- **Stereo Spatialization** `spatialisation-stereo`
  - Summary: Positions the sound in stereo space (left/right).
  - Documentation: Positions a mono or stereo sound in stereo space. Uses an HRTF PannerNode for realistic binaural spatialization. Position (-100% to 100%) controls left/right, Width (0% to 100%) controls the effect range. Useful for placing an instrument in a mix or creating a spatial movement effect.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Position (slider) default 0 % [-100..100] step 1 — Stereo position (-100% = left, 0% = center, 100% = right).
    - Width (slider) default 100 % [0..100] step 1 — Spatial width (0% = mono, 100% = full spatialization).

- **Stereo Width / MS** `largeur-stereo`
  - Summary: Adjusts stereo width and Mid level.
  - Documentation: Stereo width and Mid/Side balance control. Decodes the signal into center (Mid = L+R) and sides (Side = L-R), adjusts their gain, then re-encodes to L/R. Width = 0% gives mono, 100% preserves the original stereo image, 200% widens it. The Mid parameter lets you boost or cut the center independently (useful to make room for a vocal or kick).
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Width (number) default 100 % [0..200] step 1 — Stereo width. 0% = mono, 100% = original, 200% = widened stereo.
    - Mid (number) default 100 % [0..200] step 1 — Mid channel gain.

- **Swap Channels** `echange-canaux`
  - Summary: Swaps left/right channels.
  - Documentation: Swaps the left and right channels of a stereo signal.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Tempo Change** `changement-tempo`
  - Summary: Time-stretch via phase vocoder.
  - Documentation: Speeds up or slows down the track while preserving pitch (phase vocoder). Duration changes inversely to speed.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Tempo (%) (number) default 100 % [25..400] step 5 — Target tempo. 100=normal, 50=half, 200=double.
    - Window (number) default 50 ms — Analysis window size.

- **Transient Shaper** `transient-shaper`
  - Summary: Independent attack and sustain control.
  - Documentation: Independent control of a sound's attack and sustain. Two envelope detectors (fast for attacks, slow for the body) let you boost or cut transients and sustain separately. Essential for adding punch to drums or shortening an overly long snare.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Attack (number) default 0 dB [-12..12] step 0.5 — Gain applied to transient attacks. Positive = more punch; negative = less aggressive.
    - Sustain (number) default 0 dB [-12..12] step 0.5 — Gain applied to the sustain body. Positive = more sustain; negative = shorter.
    - Attack time (number) default 1 ms [0.1..50] step 0.1 — Transient detector reaction time.
    - Sustain time (number) default 100 ms [10..500] step 1 — Sustain detector reaction time.

- **Tremolo** `tremolo`
  - Summary: Amplitude modulation (periodic volume variations).
  - Documentation: Amplitude modulation: varies the volume periodically. Adjust the rate (vibration speed, 0.1 to 20 Hz), depth (intensity, 0 to 100%) and waveform shape (sine, square, triangle, sawtooth). A classic effect for guitars and organs.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 5 Hz [0.1..20] step 0.1 — Modulation rate (vibrations per second).
    - Depth (slider) default 50 % [0..100] step 1 — Modulation depth (0% = no effect, 100% = volume fully cut).
    - Shape (choice) default "Sine" options: Sine / Square / Triangle / Sawtooth — LFO waveform shape.

- **Vibrato** `vibrato`
  - Summary: Pitch modulation by LFO (note oscillation).
  - Documentation: Pitch modulation by LFO: the note oscillates around its original pitch. Different from pitch shift (which transposes statically) — vibrato varies the pitch periodically. Adjust the rate (speed, 0.1 to 20 Hz) and depth (amplitude, 0 to ±2 semitones). Uses a modulated delay to preserve timbre.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 5 Hz [0.1..20] step 0.1 — Modulation speed (oscillations per second).
    - Depth (slider) default 50 % [0..100] step 1 — Pitch modulation depth (0% = none, 100% = ±2 semitones).

- **Vocoder** `vocoder`
  - Summary: Filterbank vocoder: modulator + carrier → robot voice effect.
  - Documentation: Filterbank vocoder. Connect a voice (or any modulator) to the Modulator input and a synthesizer (or any harmonic-rich carrier) to the Carrier input. The modulator's spectrum controls the volume of each carrier band, producing the classic robot effect. Adjust the number of bands, frequency range and Q.
  - Inputs: Modulator (audio), Carrier (audio)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Bands (number) default 8 [4..16] step 1 — Number of vocoder filter bands. More bands = more spectral precision.
    - Min freq (number) default 100 Hz [80..1000] step 10 — Lowest band frequency.
    - Max freq (number) default 8000 Hz [2000..16000] step 100 — Highest band frequency.
    - Q (number) default 2 [0.5..12] step 0.1 — Bandpass filter quality factor. Higher = narrower bands.
    - Mix (number) default 50 % [0..100] step 1 — Dry/wet balance.

- **Voice Changer** `voice-changer`
  - Summary: Transforms a voice with preset effects: chipmunk, monster, robot, phone, alien, helium, ghost.
  - Documentation: Transforms a voice with preset effects from a dropdown: Chipmunk (high/cartoon), Monster (low/demonic), Robot (lowered formants + modulation), Phone (telephone bandwidth), Alien, Helium and Ghost. The processing combines pitch-shift and formant shifting for natural-sounding results.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Effect (choice) default "Chipmunk" options: Chipmunk / Monster / Robot / Phone / Alien / Helium / Ghost — Voice transformation preset.

- **Wah-wah** `wahwah`
  - Summary: Modulated bandpass filter (wah pedal effect).
  - Documentation: Bandpass filter with a LFO-modulated center frequency — the classic wah-wah pedal effect. The center frequency oscillates between 200 Hz and 2500 Hz. Adjust the rate (0.1 to 10 Hz), depth (sweep range), resonance (filter Q, high = pronounced wah) and mix. Ideal on electric guitars and keyboards.
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo)
  - Parameters:
    - Rate (slider) default 2 Hz [0.1..10] step 0.1 — Modulation speed (sweeps per second).
    - Depth (slider) default 100 % [0..100] step 1 — Frequency sweep range (0% = static, 100% = full wah).
    - Resonance (slider) default 5 Q [0.5..20] step 0.5 — Filter resonance (high Q = pronounced wah, low Q = gentle).
    - Mix (slider) default 100 % [0..100] step 1 — Mix between dry and wet signal (100% = wah only).

### Génération

- **Chord Grid** `tonal-grille`
  - Summary: Generates a full accompaniment in text-to-MIDI format.
  - Documentation: Generates a full accompaniment in text-to-MIDI format. Connect its « Notation » output to the « Text → MIDI » node to get a MIDI/audio file. Accepts a progression in roman numerals (I V vi IV) or chord symbols (C Am F G). Parameters: key, tempo, duration per chord, octave and Block/Arpeggio mode.
  - Inputs: Progression (text)
  - Outputs: Notation (text), Chords (text)
  - Parameters:
    - Key (text) default "C" — Grid key (e.g. C, G, Dm, F#).
    - Progression (text) default "I V vi IV" — Roman numeral progression. Also accepts a space-separated list of chord symbols (e.g. C Am F G).
    - Tempo (number) default 120 BPM [40..240] step 1 — Accompaniment tempo.
    - Duration (number) default 1 t [0.25..4] step 0.25 — Duration of each chord in beats.
    - Octave (number) default 3 [2..5] step 1 — Base octave for chords.
    - Mode (choice) default "Block" options: Block / Arpeggio — Block plays all notes at once, Arpeggio plays them as eighth notes.

### Image

- **OCR** `ocr`
  - Summary: Recognizes text in an image using Tesseract.js (multi-alphabet).
  - Documentation: Optical character recognition (OCR) using Tesseract.js (WASM). Connect an image (PNG, JPEG…) to the input. The node recognizes text in multiple alphabets (Latin, Cyrillic, Greek, Arabic, Hebrew by default). Each language downloads its model (~2-10 MB) from the Tesseract CDN on first use. The recognized text is emitted on the 'Text' output.
  - Inputs: Image (image)
  - Outputs: Texte (text)
  - Parameters:
    - Languages (text) default "eng+fra+deu+spa+rus+ell+ara" — Tesseract language codes separated by « + » (e.g. eng+fra+rus). Default: Latin, Cyrillic, Greek, Arabic. Each language downloads its model (~2-10 MB) from the Tesseract CDN.

### Montage

- **Add Silence** `ajouter-silence`
  - Summary: Adds silence at the beginning and/or end of the track.
  - Documentation: Adds silence at the beginning and/or end of the audio track. Independently set the silence durations before and after (in seconds, 0 to 60s). Useful for fitting a track in a mix, creating a silent intro/outro, or syncing with a reference.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Before (number) default 1 s [0..240] step 0.1 — Silence added at the beginning of the track (in seconds).
    - After (number) default 1 s [0..240] step 0.1 — Silence added at the end of the track (in seconds).

- **Audio Join** `jointure-audio`
  - Summary: Places two tracks one after the other with a crossfade.
  - Documentation: Puts two tracks end to end. The first fades out while the second fades in over an adjustable overlap. Zero overlap gives a plain concatenation.
  - Inputs: Track 1 (audio), Track 2 (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Overlap (number) default 2 s [0..30] step 0.1 — Crossfade duration between the end of track 1 and the start of track 2.

- **Extract duration** `extraire-duree`
  - Summary: Measures track duration and passes it along.
  - Documentation: Produces a start=0 / duration=length position usable by nodes that accept a control input.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Duration (control)
  - Parameters:
    none

- **Extract Zone** `extraire-zone`
  - Summary: Extracts a portion with fade and returns the Zone object.
  - Documentation: Cuts out a portion of the track from a start and a duration, with a slight fade at the edges to avoid clicks. Produces the cut audio and a « Zone » object (start + duration) usable by « Reinsert Zone ».
  - Inputs: Audio (audio / stereo)
  - Outputs: Audio (audio / stereo), Zone (control)
  - Parameters:
    - Start (number) default 0 s [0..600] step 0.1 — Start of the extracted zone.
    - Duration (number) default 5 s [0.1..600] step 0.1 — Duration of the extracted zone.
    - Fade (number) default 5 ms [0..100] step 1 — Crossfade duration at edges.

- **Extract Zones (Selector)** `extraire-zones-selecteur`
  - Summary: Cuts and concatenates the zones chosen in the multi-zone selector.
  - Documentation: Cuts and joins the zones chosen in the « Multi-Zone Selector ». Connect the selector's « Zones » output to this node's « Zones » input, and the selector's « Audio » output to the « Audio » input. Default mode keeps the selected zones and concatenates them (unselected parts disappear). Invert mode keeps only the parts between the selected zones. A fade at the edges of each extracted zone prevents clicks. « Audio » output = the joined clip; « Zones » output = the list of kept segments with their position in the new audio.
  - Inputs: Audio (audio), Zones (control)
  - Outputs: Audio (audio), Zones (control)
  - Parameters:
    - Mode (choice) default "Selected zones" options: Selected zones / Unselected zones — Keep the selected zones, or conversely the parts between them.
    - Fade (number) default 5 ms [0..100] — Fade at the edges of each extracted zone to avoid clicks.

- **MIDI Join** `jointure-midi`
  - Summary: Places two MIDI files one after another with an overlap.
  - Documentation: Concatenates two MIDI files end-to-end. The second file starts at the end of the first (overlap = 0) or before (overlap > 0), superimposing the notes. Events from each file are preserved, including program/instrument changes. The joined file is output on the MIDI port.
  - Inputs: MIDI 1 (midi), MIDI 2 (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Overlap (number) default 0 s [0..30] step 0.1 — Duration for which the second MIDI starts before the first ends. 0 = simple concatenation.

- **MIDI Loop** `boucle-midi`
  - Summary: Repeats a MIDI file a given number of times.
  - Documentation: Repeats a MIDI file several times in a row. The Fade parameter sets the overlap between two repetitions (in ms): 0 = hard join, repetitions follow each other without overlap; a positive value starts the next repetition before the previous one ends, creating an overlapping effect. The resulting loop is output on the MIDI port.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Repeats (number) default 4 [1..32] step 1 — Number of times the MIDI file is replayed in a row.
    - Fade (number) default 0 ms [0..1000] step 1 — Overlap between two repetitions. 0 = no overlap (hard join).

- **Mixer** `melangeur`
  - Summary: Mixes several tracks with adjustable levels.
  - Documentation: Mixes several tracks into a single output. Add as many inputs as needed.
  - Inputs: Track (audio)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Multi-Zone Selector** `selecteur-multi-zones`
  - Summary: Selects multiple audio zones and passes them as a list.
  - Documentation: Displays the waveform and lets you select several zones (drag then « Add »). The list of zones is passed on the « Zones » output.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Zones (control), Duration (control)
  - Parameters:
    none

- **Place sound on zones** `placer-sons-zones`
  - Summary: Inserts a copy of a sound at the center of each zone onto a target track, or onto a silent track of the given duration.
  - Documentation: Inserts a copy of the sound received on the « Sound » input at the center of each zone in the list. If a track is connected to the « Track » input, the sound is added onto that track. Otherwise, a silent track of the given duration is created. Connect the « Zones » and « Duration » outputs of the « Multi-Zone Selector » to get the zones and duration.
  - Inputs: Sound (audio), Track (audio), Zones (control), Duration (control)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Reinsert Zone** `reinserer-zone`
  - Summary: Reinserts a treated zone into the original track.
  - Documentation: Puts a processed zone back at its original position in the full track, with a crossfade at the joins. Connect the treated extract to the « Processed zone » input, the full track to « Track », and the zone object {start, duration} (for instance from the « Zones » output of the « Multi-Zone Selector » when a single zone is selected) to the « Zone » input.
  - Inputs: Track (audio), Processed zone (audio), Zone (control)
  - Outputs: Audio (audio)
  - Parameters:
    - Fade (number) default 15 ms [0..100] — Crossfade duration at joins, to avoid an audible click.

- **Track Aligner** `aligneur-piste`
  - Summary: Aligns a track to a reference length (silence or fade).
  - Documentation: Aligns a track's length to a reference. Input 1 (top) = reference (passed through unchanged). Input 2 (bottom) = track to align. If the track is too short: silence is added — at the start (« Before ») or end (« After »). If too long: a fade is applied — fade in (« Before », keeps the start) or fade out (« After », keeps the end). Output 1 = reference unchanged, output 2 = aligned track (same length as reference). Useful for synchronizing tracks of different durations before merging or comparing them.
  - Inputs: Reference (audio), Track (audio)
  - Outputs: Reference (audio), Aligned track (audio)
  - Parameters:
    - Position (choice) default "After" options: Before / After — Where to adjust the difference. If the track is too short: adds silence at the start (« Before ») or end (« After »). If too long: fade in (« Before », keeps the start) or fade out (« After », keeps the end).

- **Zone Mask** `masque-zones`
  - Summary: Depending on the option, mutes the selected zones or keeps only them.
  - Documentation: Applies the zone list (from the « Multi-Zone Selector ») as a mask on the audio. « Mute zones » option: sound is cut inside the zones, the rest is kept. « Keep zones » option: only the zones are kept, the rest is cut. The track keeps its duration; an edge fade avoids clicks.
  - Inputs: Audio (audio), Zones (control)
  - Outputs: Audio (audio)
  - Parameters:
    - Action (choice) default "Mute zones" options: Mute zones / Keep zones — « Mute » silences the zones and keeps the rest; « Keep » keeps only the zones and silences the rest. The two are complementary.
    - Fade (number) default 10 ms [0..100] — Fade applied at zone edges to avoid clicks.

## Sorties

### Export

- **Image Export** `export-image`
  - Summary: Saves an image to disk and returns its path.
  - Documentation: Saves an image file to the working directory. Connect the 'Image' output of a Songsee node or any other image-producing node. The saved file path is emitted on the 'Path' output. Requires Electron.
  - Inputs: Image (image)
  - Outputs: Chemin (text)
  - Parameters:
    - Name (text) default "export.png" — Output image filename (in the working directory). The extension is adapted to the actual image format.

- **SVG Export** `export-svg`
  - Summary: Saves an SVG file to disk and returns its path.
  - Documentation: Saves an SVG file to disk and returns its path. Connect an 'Image' output producing an SVG (e.g. the « SVG Reader ») to the input. The saved file path is emitted on the 'Path' output. The output extension is forced to .svg. Requires Electron.
  - Inputs: SVG (image)
  - Outputs: Chemin (text)
  - Parameters:
    - Name (text) default "export.svg" — Output SVG filename (in the working directory). The extension is forced to .svg.

### Écoute

- **A/B Comparator** `comparateur-ab`
  - Summary: Compares two signals at matched level; toggles A/B listening.
  - Documentation: Compares two sources (A and B) by toggling which one you hear, at matched level for a fair comparison (the louder one otherwise seems better). Ideal to judge the effect of a process: connect the original signal to A and the processed one to B.
  - Inputs: A (audio), B (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Listen (choice) default "A" options: A / B — Which input is sent to the output and heard.
    - Match levels (choice) default "Yes" options: Yes / No — Brings the heard signal to the same peak level, for a fair comparison (the louder one otherwise seems « better »).

- **Audio output** `sortie-audio`
  - Summary: Final output. Plays the received signal and enables export.
  - Documentation: Final output: plays the received signal, applies the volume and enables export. Also provides the track duration.
  - Inputs: Audio (audio)
  - Outputs: Duration (control)
  - Parameters:
    - Volume (number) default 100 % [0..100] — Output level, from 0 (silence) to 100%.

- **Listening Point** `point-ecoute`
  - Summary: Auditions the signal at a point in the chain without interrupting it.
  - Documentation: Intermediate listening point: lets you audition the signal at a spot in the chain without interrupting it.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **MIDI Listening Point** `point-ecoute-midi`
  - Summary: Auditions the MIDI without interrupting the chain.
  - Documentation: Intermediate listening point for MIDI: lets you audition the MIDI signal at a spot in the chain without interrupting it. The received MIDI is passed through unchanged to the output.
  - Inputs: MIDI (midi)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default -1 — SoundFont preset to use, or Follow MIDI to use the program/bank changes already in the MIDI file.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **MIDI output** `sortie-midi`
  - Summary: Receives a MIDI file, synthesizes it to audio and passes it along.
  - Documentation: Receives a MIDI file, synthesizes it to audio (FM or SoundFont) and passes along the audio, the MIDI and the duration.
  - Inputs: MIDI (midi)
  - Outputs: Audio (audio), MIDI (midi), Duration (control)
  - Parameters:
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default -1 — SoundFont preset to use, or Follow MIDI to use the program/bank changes already in the MIDI file.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.

- **Text Output** `sortie-texte`
  - Summary: Displays received text and allows copying or downloading.
  - Documentation: Displays the text received on its input (blue port). The text is shown in the node with a copy button (⧉) to paste elsewhere. Connect the output of an AI script generator, translator, chord detector, AI-generated lyrics or any other text-producing node.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    none

## Autres

### Génération

- **Camelot Wheel** `camelot`
  - Summary: Musical journey on the Camelot wheel to illustrate harmonic transitions.
  - Documentation: Travels the Camelot wheel to illustrate harmonic transitions used by DJs. Each slot (4B, 7A, 12B…) maps to a key (ring A = minor, B = major). The node generates an audio/MIDI journey plus an SVG visualization: full circle, compatible moves (+1, -1, same number, +7) or random walk. Chords are played as block or arpeggio. Connect the MIDI output to a MIDI output node to listen, or use the direct Audio output. The Image output can be connected to an Image Renderer or SVG Export.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi), Image (image)
  - Parameters:
    - Start (text) default "4B" — Starting code on the wheel (e.g. 4B, 7A, 12B). Ring A = minor, B = major.
    - Journey (choice) default "Full" options: Full / Neighbors / Random — Full = around the wheel; Neighbors = compatible moves (+1, -1, same number, +7); Random = random walk between neighbors.
    - Steps (number) default 12 [1..24] step 1 — Number of chords generated.
    - Octave (number) default 3 [2..5] step 1 — Base octave for chords.
    - Tempo (number) default 120 BPM [40..240] — Journey speed.
    - Note duration (number) default 0.75 [0.05..2] step 0.05 — Duration of each chord as a fraction of a beat (1 = quarter, 0.5 = eighth).
    - Mode (choice) default "Block" options: Block / Arpeggio — Block = chord notes together; Arpeggio = notes played sequentially.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] — Output volume.

- **Color → Sound AI** `couleur-suno-ia`
  - Summary: Generates a Suno/Udio script via AI from 1 or 2 colors with variability.
  - Documentation: Generates a Suno/Udio script via AI by combining color psychology and a LLM (DistilGPT-2). Select 1 or 2 colors — each color is mapped to a musical profile (emotion, mode, tempo, instruments, styles, vocals). The structured profile is then enriched by the LLM which generates a creative and unique prompt. Variability (0-100%) controls the LLM temperature: high = very creative and different scripts each time; low = scripts close to the template. The seed ensures reproducibility. The final script combines the structured profile + AI prompt + tags. Dependency: @huggingface/transformers (model download on first use, ~330 MB, cached).
  - Inputs: none
  - Outputs: Script (text)
  - Parameters:
    - Color 1 (choice) default "Blue" options: Red / Orange / Yellow / Green / Blue / Purple / Pink / Black / White / Brown / Grey — First color (psychological mapping → emotion, mode, tempo, instruments, styles).
    - Color 2 (choice) default "(none)" options: (none) / Red / Orange / Yellow / Green / Blue / Purple / Pink / Black / White / Brown / Grey — Optional second color. If present, profiles are fused.
    - Variability (number) default 70 % [0..100] step 1 — Controls variability of generated scripts. High = LLM is more creative; low = stays close to template.
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new script each run). Same seed = same script.

- **Color Looper** `color-looper`
  - Summary: Step sequencer where each step is a color.
  - Documentation: Step sequencer where each step is a color. Enter a list of colors (hex or rgb), comma-separated; the node loops over the colors and generates a note (or chord) per step. Hue determines the scale degree, lightness the octave, saturation the velocity. Parameters: color list, key, scale, mode, octave, range, tempo, note duration, number of bars, synthesis, instrument and volume. Audio output + MIDI output.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Colors (couleurs) default "#e63946,#2a9d8f,#e9c46a,#8e6fce" — Color palette. Each color = one step of the sequencer.
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note of the scale.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues / chromatonic — Scale used.
    - Mode (choice) default "Melody" options: Melody / Harmony — Melody = one note per step; Harmony = triad chord per step.
    - Octave (number) default 4 [2..6] step 1 — Base octave.
    - Range (number) default 2 [1..3] step 1 — Allowed octave variation from lightness.
    - Tempo (number) default 120 BPM [40..240] — Sequencer speed.
    - Note duration (number) default 0.5 [0.05..2] step 0.05 — Duration of each note as a fraction of a beat (1 = quarter, 0.5 = eighth, 0.25 = sixteenth).
    - Bars (number) default 2 [1..16] step 1 — Number of repetitions of the color pattern.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] — Output volume.

- **Harmonic Palette** `palette-harmonique`
  - Summary: Extracts dominant colors from an image and generates a melody or harmony.
  - Documentation: Extracts the dominant colors of an image and turns them into a musical sequence. Hue determines the scale degree, lightness chooses the octave, saturation affects velocity, and the horizontal position of the color determines when it plays. The node outputs audio and MIDI. Two modes: Melody (one note per color) and Harmony (triad chord per color). Parameters: key, scale, mode, octave, range (variation octaves), total duration, number of colors, reading order, synthesis (FM or SoundFont), instrument, volume and MIDI tempo.
  - Inputs: Image (image)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note of the scale used.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues / chromatonic — Scale used to map hues.
    - Mode (choice) default "Melody" options: Melody / Harmony — Melody = one note per color; Harmony = triad chord per color.
    - Octave (number) default 4 [2..6] step 1 — Base octave of generated notes.
    - Range (number) default 2 [1..3] step 1 — Number of octaves over which lightness can vary notes.
    - Duration (number) default 8 s [1..60] step 1 — Total duration of the audio/MIDI sequence.
    - Colors (number) default 4 [2..12] step 1 — Number of dominant colors to extract.
    - Order (choice) default "Horizontal" options: Horizontal / Vertical / Brightness / Saturation — Reading order of colors in the sequence.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] — Output volume.
    - Tempo (number) default 120 BPM [40..240] — Tempo of the MIDI file.

- **Julia Processor** `julia-processor`
  - Summary: Julia code editor with syntax highlighting for audio processing.
  - Documentation: Julia code editor with syntax highlighting for audio, MIDI and text processing. Same architecture as the Python Processor. Variables: ARGS[2] = input WAV, ENV["ATTIC_OUTPUT_PATH"] = output WAV, ENV["ATTIC_SAMPLE_RATE"], ENV["ATTIC_CHANNELS"]. Requires Julia + WAV.jl package installed.
  - Inputs: Audio (audio), MIDI (midi), Text (text)
  - Outputs: Audio (audio), MIDI (midi), Text (text)
  - Parameters:
    - Code (text) default "# Julia Processor — traitement audio
# Variables d'environnement :
# - ATTIC_OUTPUT_PATH : chemin du WAV de sortie
# - ATTIC_SAMPLE_RATE : fréquence d'échantillonnage (default: 44100)
# - ATTIC_CHANNELS : nombre de canaux (1=mono, 2=stereo)
# - ATTIC_TEXT_INPUT : texte d'entrée (si connecté)
# sys.argv[2] : chemin du WAV d'entrée (si connecté)

using WAV

input_path = length(ARGS) >= 2 ? ARGS[2] : nothing
output_path = get(ENV, "ATTIC_OUTPUT_PATH", "output.wav")
sample_rate = parse(Int, get(ENV, "ATTIC_SAMPLE_RATE", "44100"))
channels = parse(Int, get(ENV, "ATTIC_CHANNELS", "2"))

if input_path !== nothing
    audio, sr = wavread(input_path)
    audio = Float32.(audio)
else
    # Pas d'entrée — générer 2s de silence
    audio = zeros(Float32, sample_rate * 2, channels)
end

# === TRAITEMENT ===
# Exemple : doubler le volume
audio = audio .* 2.0
# Éviter l'écrêtage
audio = clamp.(audio, -1.0, 1.0)

# Écrire le WAV de sortie
wavwrite(audio, sample_rate, output_path)

println("Traité: $(size(audio, 1)) samples, $channels canaux")
" — Julia code to execute. Variables: ARGS[2] = input WAV, ENV["ATTIC_OUTPUT_PATH"] = output WAV, ENV["ATTIC_SAMPLE_RATE"], ENV["ATTIC_CHANNELS"]. Requires WAV.jl package.
    - Timeout (number) default 30 s [5..120] step 5 — Maximum script execution time (in seconds).

- **Pixeltone** `pixeltone`
  - Summary: Converts an image to sound by mapping R, G, B to frequencies.
  - Documentation: Converts an image to sound following the pixeltone.js principle: each pixel becomes a short sound slice whose red, green and blue channels are mapped to three frequency ranges. Adjust the duration per pixel and the RGB ranges to sculpt the result. Connect an image (generated or imported) to the input and get the audio on the output. Requires a browser environment to decode the image.
  - Inputs: Image (image)
  - Outputs: Audio (audio)
  - Parameters:
    - Pixel duration (number) default 0.01 s [0.001..0.5] step 0.001 — Duration in seconds assigned to each image pixel. Lower values make the sound shorter.
    - Max width (number) default 256 px [32..1024] step 1 — Maximum width of the resized image before sonification. Controls the total audio duration.
    - Red (Hz) (text) default "100,1000" — Frequency range for the red channel, comma-separated.
    - Green (Hz) (text) default "500,3000" — Frequency range for the green channel, comma-separated.
    - Blue (Hz) (text) default "1000,5000" — Frequency range for the blue channel, comma-separated.
    - Scan (choice) default "Horizontal" options: Horizontal / Vertical / Zigzag — Pixel reading order: row by row, column by column, or horizontal zigzag.
    - Channels (choice) default "Stereo" options: Mono / Stereo — Number of output audio channels.
    - Volume (number) default 80 % [0..100] — Output volume of the sound.

- **Python Processor** `python-processor`
  - Summary: Python code editor with syntax highlighting for audio processing.
  - Documentation: Python code editor with syntax highlighting for audio processing. Input audio is converted to a temporary WAV and passed to the script via sys.argv[1]. The script must write the result to the path given by os.environ['ATTIC_OUTPUT_PATH']. Available variables: ATTIC_SAMPLE_RATE, ATTIC_CHANNELS. The default code reads the WAV, doubles the volume and writes the result. Requires Python + numpy installed on the machine. Python detection is automatic (python, python3, py) or via the ATTIC_PYTHON environment variable. Adjustable timeout (5-120s).
  - Inputs: Audio (audio), MIDI (midi), Text (text)
  - Outputs: Audio (audio), MIDI (midi), Text (text)
  - Parameters:
    - Code (text) default "import numpy as np
import wave
import os
import sys

# input_path = sys.argv[1]  (WAV d'entrée)
# output_path = os.environ["ATTIC_OUTPUT_PATH"]  (WAV à produire)
# sample_rate = int(os.environ.get("ATTIC_SAMPLE_RATE", 44100))

input_path = sys.argv[1] if len(sys.argv) > 1 else None
output_path = os.environ.get("ATTIC_OUTPUT_PATH", "output.wav")
sample_rate = int(os.environ.get("ATTIC_SAMPLE_RATE", 44100))

# Lire le WAV d'entrée
if input_path:
    with wave.open(input_path, 'rb') as w:
        channels = w.getnchannels()
        sr = w.getframerate()
        frames = w.readframes(w.getnframes())
    audio = np.frombuffer(frames, dtype=np.int16).astype(np.float32) / 32768.0
    if channels > 1:
        audio = audio.reshape(-1, channels)
else:
    # Pas d'entrée — générer 2s de silence
    audio = np.zeros(sample_rate * 2, dtype=np.float32)
    channels = 1
    sr = sample_rate

# === TRAITEMENT ===
# Exemple : doubler le volume
audio = audio * 2.0
# Éviter l'écrêtage
audio = np.clip(audio, -1.0, 1.0)

# Écrire le WAV de sortie
if audio.ndim == 1:
    channels = 1
    audio_int = (audio * 32767).astype(np.int16)
else:
    channels = audio.shape[1]
    audio_int = (audio * 32767).astype(np.int16)

with wave.open(output_path, 'wb') as w:
    w.setnchannels(channels)
    w.setsampwidth(2)
    w.setframerate(sample_rate)
    w.writeframes(audio_int.tobytes())

print(f"Traité: {len(audio)} samples, {channels} canaux")
" — Python code to execute. Variables: sys.argv[1] = input WAV, ATTIC_OUTPUT_PATH = output WAV, ATTIC_SAMPLE_RATE, ATTIC_CHANNELS. Requires numpy + wave.
    - Timeout (number) default 30 s [5..120] step 5 — Maximum script execution time (in seconds).

- **RGB Color** `couleur-rgb`
  - Summary: Synthesizes an RGB color into three oscillators (R, G, B).
  - Documentation: Synthesizes an RGB color into three sine-wave oscillators. Each channel (red, green, blue) controls the frequency of one oscillator within an adjustable range. Ideal for hearing a color as a composite timbre: gray = three close frequencies, pure color = one dominant channel. Parameters: Red/Green/Blue (0-255), frequency ranges for each channel, duration, volume and output channels.
  - Inputs: none
  - Outputs: Audio (audio)
  - Parameters:
    - Red (number) default 128 [0..255] step 1 — Red channel intensity (0-255).
    - Green (number) default 128 [0..255] step 1 — Green channel intensity (0-255).
    - Blue (number) default 128 [0..255] step 1 — Blue channel intensity (0-255).
    - Red (Hz) (text) default "100,1000" — Frequency range for the red channel, comma-separated.
    - Green (Hz) (text) default "500,3000" — Frequency range for the green channel, comma-separated.
    - Blue (Hz) (text) default "1000,5000" — Frequency range for the blue channel, comma-separated.
    - Duration (number) default 4 s [0.1..60] step 0.1 — Duration of the generated sound.
    - Volume (number) default 80 % [0..100] — Output volume.
    - Channels (choice) default "Stereo" options: Mono / Stereo — Number of output audio channels.

- **Sound Drawing** `dessin-sonore`
  - Summary: Sonifies the colored shapes of a drawing image into notes or chords.
  - Documentation: Sonifies the colored shapes of a drawing image (Kandinsky style). The node first extracts a palette of dominant colors, then detects connected regions of each color. Each shape becomes a note (Melody mode), a chord (Harmony mode) or a broken chord played one note after another (Arpeggio mode). Horizontal position determines timing, vertical position and color affect pitch, and shape size controls duration and velocity. Audio output + MIDI output. Parameters: key, scale, mode, octave, range, duration, number of colors, minimum shape size, synthesis, instrument, volume and tempo.
  - Inputs: Image (image)
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Key (choice) default "C" options: C / C# / D / D# / E / F / F# / G / G# / A / A# / B — Root note of the scale.
    - Scale (choice) default "major" options: major / minor / major pentatonic / minor pentatonic / blues / chromatonic — Scale used to map hues.
    - Mode (choice) default "Melody" options: Melody / Harmony / Arpeggio — Melody = one note per shape; Harmony = triad chord per shape; Arpeggio = triad chord played one note after another.
    - Octave (number) default 4 [2..6] step 1 — Base octave.
    - Range (number) default 2 [1..3] step 1 — Allowed octave variation from lightness.
    - Duration (number) default 8 s [1..60] step 1 — Total duration of the sequence.
    - Colors (number) default 4 [2..12] step 1 — Number of dominant colors to detect.
    - Min size (number) default 0.5 % [0..20] step 0.1 — Minimum colored shape area to keep (percentage of image).
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] — Output volume.
    - Tempo (number) default 120 BPM [40..240] — Tempo of the MIDI file.

- **Visible Spectrum** `spectre-visible`
  - Summary: Transposes the frequency of a visible color (wavelength) into the audible range.
  - Documentation: Transposes a visible color (wavelength) into the audible range. The color is converted to an approximate wavelength, then the frequency of light is divided by powers of 2 until it becomes audible. The result is a drone whose pitch depends on the color: red = low frequency, violet = high frequency. Parameters: Red/Green/Blue (0-255), optional hex color, transposition octave, duration, volume and output channels.
  - Inputs: none
  - Outputs: Audio (audio), MIDI (midi)
  - Parameters:
    - Red (number) default 128 [0..255] step 1 — Red channel intensity.
    - Green (number) default 128 [0..255] step 1 — Green channel intensity.
    - Blue (number) default 128 [0..255] step 1 — Blue channel intensity.
    - Color (text) default "" — Optional hex color (#RRGGBB). If set, it overrides the RGB sliders.
    - Octave (number) default 3 [0..8] step 1 — Number of octaves to transpose down from the light frequency.
    - Duration (number) default 4 s [0.1..60] step 0.1 — Duration of the drone.
    - Volume (number) default 80 % [0..100] — Output volume.
    - Channels (choice) default "Stereo" options: Mono / Stereo — Number of output channels.

### Installation

- **Node Manager** `gestion-nodes`
  - Summary: Exports a node as .zip or imports a node from a .zip.
  - Documentation: Exports an existing node as a .zip archive or imports a node from a .zip. To export: enter the node ID, the system extracts the manifest, executer code, notice and detects dependencies, then generates a .zip. To import: select a .zip, the system decompresses, checks dependencies and installs the node in the catalog. Installed nodes are persisted and survive restarts.
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Action (choice) default "Export" options: Export / Import — Export = create a .zip of an existing node. Import = install a node from a .zip.
    - Node to export (choice) default "" options:  — Select the node to export from the 5 most recently created. The list updates on each run.

### Magenta

- **Magenta Continuation** `magenta-continuation`
  - Summary: Continues a MIDI melody with MusicRNN (melody_rnn).
  - Documentation: Continues a MIDI melody with @magenta/music (MusicRNN melody_rnn). The model downloads on first use (~3-4 MB). Connect a MIDI file to the input; the node appends the requested steps after the input melody. Adjustable temperature, steps and quantization.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 1 [0.1..1.5] step 0.05 — Continuation creativity.
    - Steps to generate (slider) default 32 [16..128] step 1 — Number of steps to generate (1 bar 4/4 = 16 steps).
    - Quantization (choice) default "1/16" options: 1/4 / 1/8 / 1/16 / 1/32 — Quantization resolution applied to the input melody before continuation.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Drums** `magenta-drums`
  - Summary: Generates a neural drum loop with MusicVAE (2 bars, repeatable).
  - Documentation: Generates a neural drum loop with @magenta/music (MusicVAE drums_2bar_nade_9_q2). The model downloads on first use (~28 MB). MIDI output; connect to a MIDI Output to listen. Temperature, Tempo and Bars parameters control the style and length.
  - Inputs: none
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 1 [0.1..1.5] step 0.05 — Sampling creativity. 0 = deterministic, 1 = creative, >1 = unpredictable.
    - Tempo (slider) default 120 BPM [60..200] step 1 — Tempo of the generated MIDI file.
    - Bars (slider) default 2 [1..8] step 1 — Number of bars generated. The model produces and concatenates 2-bar chunks.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Generate Drums** `magenta-generer-batterie`
  - Summary: Generates a drum loop with MusicVAE. An optional MIDI seed can guide the style.
  - Documentation: Generates a drum loop with @magenta/music (MusicVAE drums_2bar_nade). The model downloads on first use (~28 MB). Without input, the node generates a random pattern. With a MIDI seed, it produces a variation. Adjustable: temperature, tempo, bars, similarity.
  - Inputs: MIDI (optional) (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 1 [0.1..1.5] step 0.05 — Sampling creativity.
    - Tempo (slider) default 120 BPM [60..200] step 1 — Tempo of the generated MIDI file.
    - Bars (slider) default 2 [1..8] step 1 — Number of bars generated (ignored when a seed is connected).
    - Similarity (slider) default 0.5 [0..1] step 0.05 — Resemblance to the MIDI seed (0 = random, 1 = close to the seed).
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Generate Melody** `magenta-generer-melodie`
  - Summary: Generates a melody from a seed MIDI file with MusicRNN (melody_rnn).
  - Documentation: Generates a melody from a seed MIDI file with @magenta/music (MusicRNN melody_rnn). The model downloads on first use (~13 MB). Connect a MIDI to the input; the node appends the requested steps after the seed. Adjustable temperature, steps and quantization.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 1 [0.1..1.5] step 0.05 — Generation creativity.
    - Steps to generate (slider) default 32 [16..128] step 1 — Number of steps generated after the MIDI seed.
    - Quantization (choice) default "1/16" options: 1/4 / 1/8 / 1/16 / 1/32 — Quantization resolution applied to the MIDI seed before generation.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Humanize Groove** `magenta-humaniser-groove`
  - Summary: Humanizes a MIDI drum pattern with GrooVAE (velocity and timing variations).
  - Documentation: Humanizes a MIDI drum pattern with @magenta/music (GrooVAE). The model downloads on first use (~16 MB). Connect a drum MIDI to the input; the node adds velocity and timing variations. Adjustable temperature and quantization.
  - Inputs: MIDI (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 0.5 [0..1.5] step 0.05 — Amount of variation applied (0 = little, 1.5 = very expressive).
    - Quantization (choice) default "1/16" options: 1/4 / 1/8 / 1/16 / 1/32 — Quantization resolution of the input pattern.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Improvisation** `magenta-improvisation`
  - Summary: Generates a piano improvisation with Piano Genie (8 virtual buttons).
  - Documentation: Generates a piano improvisation with @magenta/music (Piano Genie). The model downloads on first use (~100 MB). Eight virtual buttons are driven by a pattern (random, walk, up, down, arpeggio) and mapped to 88 piano keys. MIDI output; connect to a MIDI Output to listen. Adjustable: duration, tempo, temperature, mode and seed.
  - Inputs: none
  - Outputs: MIDI (midi)
  - Parameters:
    - Duration (slider) default 8 s [1..30] step 0.5 — Improvisation duration in seconds.
    - Tempo (slider) default 120 BPM [60..200] step 1 — Tempo of the generated MIDI file.
    - Temperature (slider) default 1 [0..1.5] step 0.05 — Sampling creativity (0 = argmax, 1 = standard, >1 = random).
    - Mode (choice) default "Random" options: Random / Walk / Up / Down / Arpeggio — Piano Genie button sequence (0-7). Random = random buttons, Walk = drift, Up/Down/Arpeggio = patterns.
    - Seed (slider) default 0 [0..1000] step 1 — Random seed. 0 = random on every run.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

- **Magenta Interpolate MIDI** `magenta-interpoler-midi`
  - Summary: Generates an intermediate MIDI file between two MIDI files with MusicVAE.
  - Documentation: Generates an intermediate MIDI file between two MIDI files with @magenta/music (MusicVAE mel_2bar_small). The model downloads on first use (~18 MB). Connect two MIDI files to inputs A and B; choose the number of interpolations and the position. MIDI output.
  - Inputs: MIDI A (midi), MIDI B (midi)
  - Outputs: MIDI (midi)
  - Parameters:
    - Temperature (slider) default 1 [0.1..1.5] step 0.05 — Interpolation creativity.
    - Interpolations (slider) default 5 [3..11] step 2 — Number of interpolation steps between the two MIDI files (odd recommended).
    - Position (slider) default 0.5 [0..1] step 0.05 — Position of the intermediate between MIDI A (0) and MIDI B (1).
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.

### Speech to Text

- **Sherpa ASR** `sherpa-asr`
  - Summary: Local speech recognition via Sherpa-ONNX (multilingual Whisper tiny).
  - Documentation: Local speech recognition via Sherpa-ONNX (multilingual Whisper tiny). Connect audio to the green input. Transcribed text is emitted on the blue output. The ONNX model (~100 MB) downloads from HuggingFace on first use. Runs in a dedicated Web Worker.
  - Inputs: Audio (audio)
  - Outputs: Text (text)
  - Parameters:
    - Language (choice) default "Auto" options: Auto / English / French / Spanish / German / Italian / Portuguese / Dutch / Russian / Japanese / Chinese / Arabic / Hindi / Korean — Language of the speech to transcribe. « Auto » lets Whisper detect the language. The model is multilingual (99 languages).
    - Resampling quality (choice) default "High (Web Audio)" options: High (Web Audio) / Standard (linear) — Choose the resampling quality to 16 kHz. « High » uses Web Audio API (better quality) with automatic fallback to linear interpolation if needed. « Standard » keeps the original fast linear interpolation.
    - Model cache (choice) default "Auto (kept across sessions)" options: Auto (kept across sessions) / Clear and re-download — Manage the offline cache of the ONNX model. « Auto » keeps the downloaded model across sessions (IndexedDB). « Clear and re-download » deletes the cache and forces a fresh download.

- **Whisper (English)** `whisper-en`
  - Summary: English speech recognition (OpenAI Whisper base).
  - Documentation: English speech recognition using OpenAI Whisper (base). Connect an audio signal (green port) — e.g. an « Audio Input » or « Recorder » node. The model transcribes the speech to text and outputs it on the text output (blue port). The model downloads from HuggingFace on first use (~75 MB, cached). Runs in a Web Worker. Audio is automatically mixed to mono and resampled to 16 kHz.
  - Inputs: Audio (audio)
  - Outputs: Text (text)
  - Parameters:
    none

### Texte

- **AI Script Generator** `generateur-script-ia`
  - Summary: Generates a prompt for a music AI (Suno, Udio…) by randomly combining instruments, styles, emotions and vocal ranges.
  - Documentation: Generates a structured prompt for a music AI app (Suno, Udio…). Connect the text outputs of « Instrument Names », « Musical Styles », « Emotions » and « Vocal Ranges » nodes to the 4 corresponding inputs. The node randomly picks a configurable number of items from each list and composes a script with: style, instruments, emotions, vocals, a sentence prompt and tags. A seed allows reproducing a draw. Inputs are optional — if one is not connected, it is simply ignored.
  - Inputs: Instruments (text), Styles (text), Emotions (text), Tessituras (text)
  - Outputs: Script (text)
  - Parameters:
    - Instruments (number) default 3 [0..10] step 1 — Number of instruments to randomly pick from the input.
    - Styles (number) default 2 [0..5] step 1 — Number of musical styles to pick.
    - Emotions (number) default 2 [0..5] step 1 — Number of emotions to pick.
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = random each run).

- **Cover Art Generator** `generateur-pochette`
  - Summary: Generates procedural album cover art from a prompt + title.
  - Documentation: Generates procedural album cover art via canvas synthesis — offline, instant, no GPU or download. Enter a prompt (colors derived from keywords: fire/red, water/blue, nature/green, night/black, day/yellow, dream/purple, earth/brown…), a title and artist (inserted in the image with typography), choose a visual style (minimalist, geometric, waves, grain, concentric, bauhaus) and a seed. The canvas generates a downloadable 512×512 PNG. Ideal for quickly creating stylish covers in the indie/minimalist spirit. The seed allows reproducing the exact same cover.
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Prompt (text) default "dark ambient night mysterious" — Style description (colors derived from keywords: fire/red, water/blue, nature/green, night/black, day/yellow, dream/purple, earth/brown…).
    - Title (text) default "Album" — Album title (inserted in the image).
    - Artist (text) default "" — Artist name (inserted below the title).
    - Style (choice) default "Bauhaus" options: Minimalist / Geometric / Waves / Grain / Concentric / Bauhaus — Visual style. Minimalist = simple gradient; Geometric = shape grid; Waves = layered waves; Grain = noisy texture; Concentric = circles; Bauhaus = primary shapes.
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new each run). Same seed = same cover.

- **DistilGPT-2** `gpt2-paroles`
  - Summary: Generates text via AI (DistilGPT-2, English).
  - Documentation: Generates text via AI using DistilGPT-2 (Transformers.js, ONNX). Connect a « Text Source » or enter a prompt directly. The model generates text from the prompt (English for best results). Adjust length (30-300 tokens), creativity (temperature 0.1-1.5) and repetition penalty. The model downloads from HuggingFace on first use (~330 MB, cached). Runs in a Web Worker. Ideal for sparking inspiration or generating unusual text.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Prompt (text) default "Write a creative text about love and rain:
" — Seed prompt (English for best results). E.g. « Write a creative text about the ocean: »
    - Length (number) default 100  tokens [30..300] step 10 — Maximum number of generated tokens (~0.75 word/token).
    - Temperature (number) default 0.9 [0.1..1.5] step 0.1 — Temperature. High = more creative/random; low = more predictable.
    - Repetition penalty (number) default 1.3 [1..2] step 0.1 — Repetition penalty. High = avoids repeating the same words.

- **Emotions** `emotions`
  - Summary: Outputs a collection of human emotions by category as text.
  - Documentation: Outputs a collection of human emotions on its « Text » output (about 160, grouped by category: joy/happiness, sadness/melancholy, anger/frustration, fear/anxiety, love/tenderness, surprise/wonder, disgust/rejection, mixed/complex). Handy for track tagging, sentiment classification or as a text source.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Category (choice) default "All" options: All / Joy/Happiness / Sadness/Melancholy / Anger/Frustration / Fear/Anxiety / Love/Tenderness / Surprise/Wonder / Disgust/Rejection / Mixed/Complex — Filters the list by emotion category.
    - Format (choice) default "Comma" options: Comma / Newline / Bullets — Separator of the produced text.

- **Instrument Names** `noms-instruments`
  - Summary: Outputs a long list of musical instrument names as text.
  - Documentation: Outputs a list of musical instrument names on its « Text » output (about a hundred, grouped by family: strings, woodwinds, brass, percussion, keyboards, electronic, voice & world). Pick a family to filter, and the format (comma, newline, bullets). Handy as a text or reference source.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Family (choice) default "All" options: All / Strings / Woodwinds / Brass / Percussion / Keyboards / Electronic / Voice & World — Filters the list by instrument family.
    - Format (choice) default "Comma" options: Comma / Newline / Bullets — Separator of the produced text.

- **Lyrics Generator** `generateur-paroles`
  - Summary: Generates structured song lyrics (verse, chorus, bridge) without AI.
  - Documentation: Generates structured song lyrics (verse, chorus, bridge, outro) without an AI model — using templates and random word selection from dictionaries. Enter a theme, an emotion, choose the language (FR/EN) and the number of lines per section. The structure varies randomly (4 models). Each line is generated from 12 sentence templates combining subjects, verbs, objects, adjectives, places, emotions and connectors. The seed allows reproducing the exact same lyrics. Instant, offline, no download. Output to connect to a Text Output or TTS node.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Theme (text) default "Love" — Main theme of the song (e.g. love, the sea, freedom).
    - Emotion (text) default "hope" — Dominant emotion (e.g. hope, sadness, anger).
    - Language (choice) default "French" options: French / English — Language of generated lyrics.
    - Lines/section (number) default 4 [2..8] step 1 — Number of lines per section (verse, chorus).
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new each run). Same seed = same lyrics.

- **Multilingual Lyrics (AI)** `nllb-paroles`
  - Summary: Generates lyrics in English via DistilGPT-2 then translates them to the chosen language.
  - Documentation: Generates multilingual lyrics via AI in two steps: (1) DistilGPT-2 generates lyrics in English from the prompt, (2) OPUS-MT translates the lyrics to the chosen target language (French, Spanish, German, Italian, Portuguese, Russian, Japanese, Chinese, Arabic, Hindi). Connect a « Text Input » or enter a prompt in English for best results. First use downloads DistilGPT-2 (~330 MB) then the translation model (~30 MB), both cached. If translation fails, the English lyrics are returned. Runs in Web Workers.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Prompt (text) default "Write a song about the sea and freedom:
" — Seed prompt (English for best results).
    - Target language (choice) default "French" options: French / Spanish / German / Italian / Portuguese / Russian / Japanese / Chinese / Arabic / Hindi — Translation language. Lyrics are generated in English then translated.
    - Length (number) default 80  tokens [30..200] step 10 — Maximum number of generated tokens.
    - Temperature (number) default 0.9 [0.1..1.5] step 0.1 — Temperature. High = more creative; low = more predictable.

- **Musical Styles** `styles-musicaux`
  - Summary: Outputs a large collection of musical styles by category as text.
  - Documentation: Outputs a large collection of musical styles on its « Text » output (over 200, grouped by category: rock, metal, pop, electronic, hip-hop/rap, jazz, blues/soul/funk, country/folk, reggae/latin, classical/contemporary, world/traditional). Pick a category to filter, and the format (comma, newline, bullets). Handy as a text source, for tagging or classification.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Category (choice) default "All" options: All / Rock / Metal / Pop / Electronic / Hip-Hop/Rap / Jazz / Blues/Soul/Funk / Country/Folk / Reggae/Latin / Classical/Contemporary / World/Traditional — Filters the list by musical style category.
    - Format (choice) default "Comma" options: Comma / Newline / Bullets — Separator of the produced text.

- **Ollama LLM** `ollama-llm`
  - Summary: Generates text via a local Ollama model (Llama, Qwen, Mistral…).
  - Documentation: Queries a local Ollama server (port 11434). Install Ollama (ollama.com), run « ollama serve », then pull a model: « ollama pull llama3.2 » or « ollama pull qwen2.5 ». The prompt comes from the parameter, or from the text input if connected. Attic downloads no model — Ollama manages everything, outside the renderer.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Model (text) default "qwen3:4b" — Installed Ollama model name (see « ollama list »). E.g. llama3.2, qwen3:4b, mistral, phi3.
    - Prompt (text) default "Write the lyrics of a short song about the sea and freedom." — Instruction sent to the model. Ignored if a text input is connected.
    - Temperature (number) default 0.8 [0..2] step 0.1 — Creativity. High = more varied/random; low = more deterministic.
    - Max tokens (number) default 4096 [32..8192] step 32 — Maximum response length (num_predict). Models with thinking mode (Qwen3) need more tokens.
    - Timeout (number) default 600 s [30..1800] step 30 — Timeout before aborting. The FIRST call to a model must load it into memory: allow several minutes for a large model (Qwen3.6 = 24 GB). Subsequent calls are much faster while the model stays resident.

- **OPUS-MT Translation** `traduction-opus`
  - Summary: Translates text between language pairs (OPUS-MT, lightweight model).
  - Documentation: Translates text between language pairs using OPUS-MT (Helsinki-NLP, Marian models). Connect a « Text Source » node to the input (blue port). Choose the language pair (18 pairs available: French↔English, English↔Spanish, German, Italian, Japanese, Chinese, Russian, Portuguese, Dutch, Arabic, Hindi). Each pair uses a dedicated lightweight model (~30 MB) that downloads on first use and is cached. Runs in a Web Worker. Fast direct text→text translation.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Pair (choice) default "fr-en" options: French → English / English → French / English → Spanish / Spanish → English / English → German / German → English / English → Italian / Italian → English / English → Japanese / Japanese → English / English → Chinese / Chinese → English / English → Russian / Russian → English / English → Portuguese / English → Dutch / English → Arabic / English → Hindi — Source → target language pair. Each pair uses a dedicated OPUS-MT model (~30 MB).

- **Prompt → graph** `prompt-vers-graphe`
  - Summary: Generates a node graph from a natural language text prompt.
  - Documentation: Generates a node graph on the canvas from a natural language prompt. Enter a description (e.g. « stereo delay with short feedback on a hall reverb then compressor and output ») or connect a « Text Source » node. Two methods (Method parameter): Keywords (default, offline, recognizes ~40 keywords in French and English across sources, effects, analysis and outputs) or Ollama (AI) — a local model interprets free-form phrasing and picks the relevant blocks from the whole installed catalog itself; requires « ollama serve » and automatically falls back to Keywords on failure. Detected nodes are chained (source → effects → analysis → output) and added to the canvas. Magical for discovering the app's possibilities without knowing the catalog.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Prompt (text) default "stereo delay with feedback on hall reverberation, then compressor and audio output" — Natural language description of the graph to generate. The parser automatically recognizes all installed nodes (names, synonyms, aliases). Newly installed nodes (.zip or meta-components) are recognized without restart.
    - Method (choice) default "mots-cles" options: Keywords / Ollama (AI) — Keywords = fast, offline, literal matching (~40 keywords). Ollama = understands free-form phrasing via a local model, but requires « ollama serve ». On Ollama failure (unreachable server, invalid reply), automatically falls back to Keywords.
    - Model (text) default "qwen3:4b" — Ollama model to use (Ollama mode only). See « ollama list ».
    - Timeout (number) default 600 s [30..1800] step 30 — Timeout before aborting (Ollama mode only). The first call to a model must load it into memory.

- **Qwen2.5-0.5B** `qwen2.5-lyrics`
  - Summary: Generates text via AI using the Qwen2.5-0.5B model (multilingual).
  - Documentation: Generates text via AI using the Qwen2.5-0.5B model (Transformers.js, ONNX). Connect a « Text Input » or enter a prompt directly. The model supports several languages, but English works best. Adjust length (30-300 tokens), creativity (temperature 0.1-1.5) and repetition penalty. The model downloads from HuggingFace on first use (~500 MB, cached). Runs in a Web Worker. This is a separate model from DistilGPT-2, newer and multilingual.
  - Inputs: Text (text)
  - Outputs: Text (text)
  - Parameters:
    - Prompt (text) default "Write a creative text about love and rain:" — Seed prompt. English works best, but the model supports several languages.
    - Length (number) default 120  tokens [30..300] step 10 — Maximum number of generated tokens.
    - Temperature (number) default 0.9 [0.1..1.5] step 0.1 — Temperature. High = more creative; low = more predictable.
    - Repetition penalty (number) default 1.3 [1..2] step 0.1 — Repetition penalty. High = avoids repeating the same phrases.

- **Text Reservoir** `reservoir-textuel`
  - Summary: Generates text via random neural networks (emergence, no training).
  - Documentation: Generates text via random neural networks (Reservoir Computing), with no training or dataset. A reservoir of a few neurons with random weights circulates impulses. Activations are mapped to alphabet letters to produce emergent words. The result is « alien » text — words that don't exist but have a coherent phonetic structure. Inspired by Allendia/EVY applied to language. Parameters: neurons (5-50), connectivity, memory, word count, alphabet (Latin, vowels-first, French with accents), seed word and seed. Useful for generating song titles, phonetic lyrics or concrete poetry.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Neurons (number) default 15 [5..50] step 1 — Number of neurons. Few = short/repetitive words; many = complex words.
    - Connectivity (number) default 30 % [0..100] step 1 — Probability of connection between neurons. Low = simple words; high = dense words.
    - Memory (number) default 30 % [0..100] step 1 — Leaking rate. High = long memory, slowly evolving words; low = brief reactions.
    - Words (number) default 20 [5..100] step 1 — Number of words to generate.
    - Alphabet (choice) default "Full (a-z)" options: Full (a-z) / Vowels-first / French (a-z + accents) — Alphabet used for generation.
    - Seed word (text) default "" — Starting word (optional).
    - Seed (number) default 0 [0..99999] step 1 — Random seed (0 = new network each run).

- **Vocal Ranges** `tessitures-voix`
  - Summary: Outputs a collection of vocal ranges as text (men, women, children).
  - Documentation: Outputs a collection of vocal ranges on its « Text » output, grouped by category (men, women, children). Each range includes its approximate note span (low to high). Covers classical lyric categories (bass, baritone, tenor, contralto, mezzo-soprano, soprano and their subtypes) as well as children's voices.
  - Inputs: none
  - Outputs: Text (text)
  - Parameters:
    - Group (choice) default "All" options: All / Men / Women / Children — Filters the list by group: men, women or children.
    - Format (choice) default "Comma" options: Comma / Newline / Bullets — Separator of the produced text.

### Théorie

- **Chord** `tonal-accord`
  - Summary: Detects the chord name from its notes.
  - Documentation: Detects a chord name from a list of notes. Example: C E G → C major. Accepts notes separated by spaces, commas or semicolons.
  - Inputs: Notes (text)
  - Outputs: Name (text)
  - Parameters:
    - Notes (text) default "C E G" — Chord notes separated by spaces (e.g. C E G, F A C E).

- **Progression** `tonal-progression`
  - Summary: Generates a chord progression from a key and roman numerals.
  - Documentation: Generates a chord progression from a key and roman numerals. Example: C + I V vi IV → C G Am F. Roman numerals accept uppercase (major chords) and lowercase (minor chords).
  - Inputs: Tonic (text)
  - Outputs: Chords (text)
  - Parameters:
    - Key (text) default "C" — Progression key (e.g. C, G, Dm, F#).
    - Progression (text) default "I V vi IV" — Roman numeral progression (e.g. I V vi IV, ii V I).

- **Scale** `tonal-gamme`
  - Summary: Lists the notes of a scale from a tonic and a scale type.
  - Documentation: Lists the notes of a chosen scale. Example: C major → C D E F G A B. Available types include major, minor, dorian, mixolydian, lydian, phrygian and locrian.
  - Inputs: Tonic (text)
  - Outputs: Notes (text)
  - Parameters:
    - Tonic (text) default "C" — Starting tonic (e.g. C, D#, F#).
    - Type (choice) default "major" options: major / minor / dorian / mixolydian / lydian / phrygian / locrian — Scale type.

- **Transpose** `tonal-transposer`
  - Summary: Transposes a note or chord by a given interval.
  - Documentation: Transposes a note by a given interval. Example: C4 + 2M → D4. Uses Tonal interval notation (1P, 2m, 2M, 3m, 3M, 4P, 5P, 6m, 6M, 7m, 7M, 8P).
  - Inputs: Note (text)
  - Outputs: Transposed (text)
  - Parameters:
    - Note (text) default "C4" — Note to transpose (e.g. C4, D#3, F#5).
    - Interval (choice) default "2M" options: 1P / 2m / 2M / 3m / 3M / 4P / 4A / 5P / 6m / 6M / 7m / 7M / 8P — Transposition interval (2M = whole tone, 3m = minor third, 3M = major third, etc.).

## Collections

### Conversion

- **MIDI→MP3 conversion** `collection-midi-vers-mp3`
  - Summary: Converts a folder of MIDI files to MP3.
  - Documentation: Batch-processes a folder: synthesizes all MIDI files and exports them as MP3 in the output folder (Electron).
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Input folder (dossier) default "" — Folder containing the files to process.
    - Output folder (dossier) default "" — Folder where the converted files are written.
    - Synthesis (choice) default "Auto" options: Auto / FM/Oscillators / SoundFont — Auto = SoundFont if an SF2 file is loaded, else FM. FM = local synthesis. SoundFont = samples.
    - Instrument (sf2instrument) default 0 — Preset of the loaded global SoundFont to use for rendering (ignored in FM mode). Load an SF2 file from the toolbar first. Drum kits (bank 128) are included if present.
    - Volume (number) default 80 % [0..100] — Output level, from 0 (silence) to 100%.
    - Quality (number) default 192 kbps [64..320] — MP3 encoding bitrate, in kbps (higher = better quality, larger file).

- **MP3→WAV conversion** `collection-mp3-vers-wav`
  - Summary: Converts a folder of MP3 files to WAV.
  - Documentation: Batch-processes a folder: converts all MP3 files to WAV in the output folder (Electron).
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Input folder (dossier) default "" — Folder containing the files to process.
    - Output folder (dossier) default "" — Folder where the converted files are written.

- **WAV→MP3 conversion** `collection-vers-mp3`
  - Summary: Converts a folder of audio files to MP3.
  - Documentation: Batch-processes a folder: converts all audio files (WAV, OGG…) to MP3 in the output folder (Electron).
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Input folder (dossier) default "" — Folder containing the files to process.
    - Output folder (dossier) default "" — Folder where the converted files are written.
    - Quality (number) default 192 kbps [64..320] — MP3 encoding bitrate, in kbps (higher = better quality, larger file).

### Export

- **Exhibition Gallery** `galerie-exposition`
  - Summary: Generates a visual HTML gallery with procedural cover art from a directory of MP3 files.
  - Documentation: Generates a visual HTML gallery with cover art from a directory of MP3 files. Each track cover is extracted from the MP3's ID3 tag if available, otherwise procedurally generated (SVG). Requires Electron.
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Title (text) default "My gallery" — Title displayed at the top of the gallery.
    - MP3 directory (dossier) default "" — Path to the directory containing MP3 files (.mp3 only).
    - Output directory (dossier) default "" — Directory where to generate the gallery (index.html + copied MP3s).
    - Visual seed (number) default 0 [0..99999] step 1 — Seed for procedural cover art (0 = random). Same seed = same covers.

- **Sound Map** `carte-sonore`
  - Summary: Loads an audio folder and generates an interactive HTML map of a fictional city, openable in a browser.
  - Documentation: Loads a folder of audio files and generates a fictional city map on each run. Colored points are placed on the map: click a point to hear the associated sound. Parameters: Path (folder), Seed (reproducibility of the city), Points (maximum number of sounds shown). Requires Electron.
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Path (dossier) default "music collection" — Source audio folder.
    - Output folder (dossier) default "" — Folder where index.html and the sounds will be generated.
    - Title (text) default "Sound Map" — Title of the HTML page.
    - Seed (slider) default 0 [0..9999] step 1 — City seed (0 = new city each run).
    - Points (slider) default 20 [1..200] step 1 — Maximum number of sound points on the map.

### Lecture

- **Music player** `collection-lecteur-musique`
  - Summary: Simple player to preview a music folder (shuffle, loop, volume control).
  - Documentation: Simple player with no input or output. Select a music folder, pick a track, then press ▶ to play. Includes shuffle, loop, volume and a progress bar. Requires Electron.
  - Inputs: none
  - Outputs: none
  - Parameters:
    - Path (dossier) default "music collection" — Folder containing WAV/MP3 files to play.
    - Volume (slider) default 80 % [0..100] — Player volume.
    - Shuffle (choice) default "Off" options: Off / On — Play tracks in random order.
    - Loop (choice) default "Off" options: Off / On — Repeat the playlist in a loop.
    - Track (text) default "" — Name of the currently selected file (reserved for the UI).

## Méta-composants

### Frontière

- **▸ Exposed input** `__entree-frontiere`
  - Summary: Exposed input point of a meta-component.
  - Documentation: Inside a meta-component, connect this block to an inner node's input: it creates an exposed input on the meta. Type is inherited from the connected port.
  - Inputs: none
  - Outputs: Input (audio)
  - Parameters:
    none

- **Exposed output ◂** `__sortie-frontiere`
  - Summary: Exposed output point of a meta-component.
  - Documentation: Inside a meta-component, connect an inner node's output to this block: it creates an exposed output on the meta. Type is inherited from the connected port.
  - Inputs: Output (audio)
  - Outputs: none
  - Parameters:
    none

## Visualisation

### Analyse

- **Analysis Player** `lecteur-analyse`
  - Summary: Displays an analysis result and allows listening.
  - Documentation: Displays an analysis result and lets you listen to the associated audio.
  - Inputs: Audio (audio), Analysis (text)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Attractor / IFS** `attracteur-ifs`
  - Summary: Renders a chaotic attractor or IFS as image + audio.
  - Documentation: Renders a chaotic attractor or iterated function system (IFS) as image AND sound. Each point is computed by iterating nonlinear equations (Lorenz, Rössler, Henon, Ikeda) or affine transformations (Barnsley, Sierpinski). Point density determines the image color. The trajectory is also sonified: x controls the left-channel frequency, y the right-channel frequency, z the amplitude. Image output + audio output.
  - Inputs: none
  - Outputs: Image (image), Audio (audio)
  - Parameters:
    - Attractor (choice) default "Lorenz" options: Lorenz / Rossler / Henon / Ikeda / Barnsley / Sierpinski — Dynamical system or IFS to iterate to produce the trajectory.
    - Iterations (number) default 200000 pts [10000..1000000] step 1000 — Number of points computed for the image and sonification.
    - Width (number) default 1024 px [256..4096] step 1 — Width of the rendered image in pixels.
    - Height (number) default 1024 px [256..4096] step 1 — Height of the rendered image in pixels.
    - Palette (choice) default "classic" options: classic / magma / inferno / viridis / gray / claw — Color palette applied to the point density.
    - Projection (choice) default "XY" options: XY / XZ / YZ / 3D shadow — Projection of the attractor's 3D axes onto the image.
    - Exposure (number) default 1.5 [0.1..5] step 0.1 — Exposure factor to emphasize or attenuate point density.
    - Gamma (number) default 1 [0.1..3] step 0.1 — Gamma correction of the image.
    - Seed (number) default 42 [0..999999] step 1 — Seed for random initial conditions of the IFS.
    - Format (choice) default "PNG" options: PNG / JPEG — Output image file format.
    - Audio duration (number) default 4 s [1..30] step 0.5 — Duration of the sound generated from the trajectory.
    - Base frequency (number) default 220 Hz [20..2000] step 1 — Base frequency for sonifying the X/Y coordinates.
    - Pitch range (number) default 24 demi-tons [0..48] step 1 — Pitch range in semitones of the audio pitch modulation.
    - Audio decimation (number) default 1 pts/éch [1..100] step 1 — One audio point out of N is used to slow down the frequency variation.
    - Audio volume (number) default 80 % [0..100] step 1 — Output audio signal volume.

- **Audio Analysis** `analyse-audio`
  - Summary: Analyse tempo, key, song/instrumental type.
  - Documentation: Estimates the tempo, key and type (song / instrumental) of the track and produces a text description.
  - Inputs: Track (audio)
  - Outputs: Audio (audio), Analysis (text)
  - Parameters:
    none

- **Chord Detector** `detecteur-accords`
  - Summary: Detects the chord progression in the audio signal.
  - Documentation: Analyzes the audio signal and detects the chord progression over time. For each analysis window, a chromagram (12 pitch-class vector) is computed and compared against chord templates (major, minor, 7th, minor 7th, major 7th, diminished, augmented, sus2, sus4, minor 7b5) by correlation. The result is a list of chords with their timestamp and duration. Adjust the analysis window: short (0.2-0.5 s) for fast changes, long (1-2 s) for more stability. The audio signal is passed through unchanged on the Audio output.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Analysis window (number) default 0.5 s [0.1..5] step 0.1 — Duration of each analysis window. Shorter = more time-precise but less stable; longer = more stable but less detailed.

- **ColorSynth** `colorsynth`
  - Summary: Derives a color palette from the audio spectrum (see the timbre).
  - Documentation: The inverse of the « Color Combination » node: listens to the audio signal and derives a palette of 6 colors from the spectrum. The spectrum is divided into 6 bands (Sub, Bass, Low-Mid, Mid, High, Air) and each band is mapped to an HSL color: lows = warm colors (red/orange), mids = green, highs = cool colors (blue/violet). The brightness of each color = the band's energy. Educational: « see » the timbre — a bright sound will have dominant cool colors, a bass-heavy sound warm colors. Connect it after a filter, EQ or oscillator to visualize how processing modifies the spectrum.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    none

- **Genre Classifier** `classificateur-genre`
  - Summary: Identifies the musical genre of a song via AI or heuristics.
  - Documentation: Identifies the musical genre of the track, via an ONNX model or heuristics on audio features.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Genres (text)
  - Parameters:
    - Mode (choice) default "AI (ONNX)" options: AI (ONNX) / Heuristic — Method used (AI model or heuristic).
    - Duration (number) default 30 s [5..120] — Generated duration, in seconds.

- **RMS (Meyda)** `rms-meyda`
  - Summary: Computes the average RMS level of the signal in dBFS using Meyda.
  - Documentation: Computes the average RMS (Root Mean Square) level of the signal using Meyda. The result is converted to dBFS for intuitive reading: 0 dBFS = maximum peak, -60 dBFS = very quiet. The input audio is passed through unchanged on the Audio output; the RMS output emits a textual value in dBFS.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), RMS (text)
  - Parameters:
    - Window (number) default 2048 éch. [64..8192] step 64 — Analysis window size (rounded up to the next power of 2).
    - Hop (number) default 1024 éch. [64..4096] step 64 — Hop size between analysis frames.
    - Aggregation (choice) default "Average" options: Average / Median / Maximum — Aggregation method for the per-frame values.

- **Songsee Visualizer** `visualisation-songsee`
  - Summary: Generates an audio visualization image using the Songsee engine.
  - Documentation: Generates an audio visualization image using the Songsee engine (spectrogram, mel, chroma, hpss, selfsim, loudness, tempogram, mfcc, flux). Choose the visualization mode, palette, dimensions and time range. The node emits the image on its 'Image' output. Requires Electron and the bundled Songsee binary.
  - Inputs: Audio (audio)
  - Outputs: Image (image)
  - Parameters:
    - Visualization (choice) default "All" options: All / spectrogram / mel / chroma / hpss / selfsim / loudness / tempogram / mfcc / flux — Songsee visualization mode. 'All' renders a grid of all 9 modes.
    - Palette (choice) default "classic" options: classic / magma / inferno / viridis / gray / claw — Color palette applied to the spectrogram.
    - Width (number) default 1920 px [640..3840] step 1 — Width of the generated image.
    - Height (number) default 1080 px [480..2160] step 1 — Height of the generated image.
    - Format (choice) default "JPEG" options: JPEG / PNG — Output image format.
    - Start (number) default 0 s [0..3600] step 0.1 — Start time of the analyzed region (seconds). 0 = from beginning.
    - Duration (number) default 0 s [0..3600] step 0.1 — Duration of the analyzed region (seconds). 0 = whole file.

- **Spectral Centroid (Meyda)** `centroide-spectral`
  - Summary: Computes the spectral centroid of the signal using the Meyda library.
  - Documentation: Computes the spectral centroid of the signal using the Meyda library. The centroid is the « center of gravity » of the spectrum: a high value indicates a bright / trebly sound, a low value a dark / bass-heavy sound. The input audio is passed through unchanged on the Audio output; the Centroid output emits a textual value in Hz (mean, median or maximum of the per-frame centroids).
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Centroïde (text)
  - Parameters:
    - Window (number) default 2048 éch. [64..8192] step 64 — Analysis window size (rounded up to the next power of 2).
    - Hop (number) default 1024 éch. [64..4096] step 64 — Hop size between analysis frames.
    - Aggregation (choice) default "Average" options: Average / Median / Maximum — Aggregation method for the per-frame values.

- **Spectral Rolloff (Meyda)** `rolloff-spectral-meyda`
  - Summary: Computes the spectral rolloff frequency using Meyda.
  - Documentation: Computes the spectral rolloff of the signal using Meyda: the frequency below which a given proportion (85%) of the spectral energy is concentrated. It is an indicator of the overall brightness of the sound: a high rolloff = bright sound, a low rolloff = dark sound. The input audio is passed through unchanged; the Rolloff output emits a textual value in Hz.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Rolloff (text)
  - Parameters:
    - Window (number) default 2048 éch. [64..8192] step 64 — Analysis window size (rounded up to the next power of 2).
    - Hop (number) default 1024 éch. [64..4096] step 64 — Hop size between analysis frames.
    - Aggregation (choice) default "Average" options: Average / Median / Maximum — Aggregation method for the per-frame values.

- **Spectrogram** `spectrogramme`
  - Summary: Shows how the spectrum evolves over time (time × frequency × intensity).
  - Documentation: Shows how the spectrum evolves over time: horizontal = time, vertical = frequency, color = intensity (dark → bright). Notes, harmonics and transients appear. Set the FFT window (time/frequency trade-off) and scale. The signal is passed through unchanged.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Window (choice) default "Sine" options: 512 / Sine / Square / Sawtooth — FFT window size (samples). Small = better time resolution; large = better frequency resolution (time/frequency trade-off).
    - Scale (choice) default "Logarithmic" options: Logarithmic / Linear — Vertical frequency axis scale (log = close to perception).

- **Spectrum Analyzer** `analyseur-spectre`
  - Summary: Decomposes the signal into frequencies (FFT) and displays its spectrum.
  - Documentation: Decomposes the signal into its frequencies (fast Fourier transform) and displays the spectrum: level (dB) per frequency, averaged over the whole track. Choose the FFT window size (resolution) and axis scale (log/linear). The signal is passed through unchanged.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio)
  - Parameters:
    - Window (choice) default "Sawtooth" options: Sine / Square / Sawtooth / Triangle — FFT window size (samples). Larger = finer frequency resolution (but coarser time resolution).
    - Scale (choice) default "Logarithmic" options: Logarithmic / Linear — Frequency axis scale. Logarithmic = close to pitch perception (even octaves); linear = evenly spaced frequencies.

- **VU-meter / LUFS** `vu-metre`
  - Summary: Measures and displays audio levels: RMS, peak, true peak, LUFS.
  - Documentation: Measures and displays audio levels in real time. Four vertical bargraphs: RMS (average level in dBFS), Peak (in dBFS), True Peak (4× interpolated peak in dBTP, to detect inter-sample peaks) and LUFS (ITU-R BS.1770 loudness with K-weighting filter). Also shows the crest factor (peak − RMS, indicates dynamics), dynamic range (approximate LRA) and min/max momentary LUFS. The signal is passed through unchanged. Useful for checking levels before export, comparing mixes or calibrating equipment.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Mesures (text)
  - Parameters:
    none

- **Waveform Viewer** `visualiseur-forme-onde`
  - Summary: Displays the waveform with zoom and scrollbar.
  - Documentation: Displays the waveform of the received signal, with wheel zoom, and passes it through unchanged.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), Duration (control)
  - Parameters:
    none

- **ZCR (Meyda)** `zcr-meyda`
  - Summary: Counts zero crossings per frame using Meyda.
  - Documentation: Counts the number of zero crossings of the signal in each analysis frame using Meyda. ZCR is a simple indicator of the « brightness » or noisiness of the signal: a high ZCR suggests high frequencies or noise, a low ZCR suggests low sounds or continuous signals. The input audio is passed through unchanged; the ZCR output emits a textual value in zero crossings.
  - Inputs: Audio (audio)
  - Outputs: Audio (audio), ZCR (text)
  - Parameters:
    - Window (number) default 2048 éch. [64..8192] step 64 — Analysis window size (rounded up to the next power of 2).
    - Hop (number) default 1024 éch. [64..4096] step 64 — Hop size between analysis frames.
    - Aggregation (choice) default "Average" options: Average / Median / Maximum — Aggregation method for the per-frame values.

### Image

- **Image Renderer** `rendu-image`
  - Summary: Displays an image and passes it through unchanged.
  - Documentation: Displays an image received on its input and passes it through unchanged on its output. Useful for previewing any intermediate image in the graph (spectrogram, attractor, etc.) without breaking the chain. The output can be connected to an Image Export, a Pixeltone, or another processing node.
  - Inputs: Image (image)
  - Outputs: Image (image)
  - Parameters:
    none

### Notation

- **VexFlow Chord Chart** `vexflow-grille`
  - Summary: Displays a chord chart from a list of symbols.
  - Documentation: Generates a chord chart (SVG) from a list of chord symbols or a roman numeral progression. Set « Measures per line » to control the layout. Connect the « Chords » output of a Tonal node or harmonic analysis.
  - Inputs: Chords (text)
  - Outputs: SVG (text)
  - Parameters:
    - Chords (text) default "C Am F G" — Chords to display, separated by spaces. Also accepts a roman numeral progression if a key is set.
    - Key (text) default "C" — Key to interpret a roman numeral progression.
    - Measures per line (number) default 4 [1..8] step 1 — Number of measures per line.
    - Width (number) default 500 px [200..1000] step 10 — SVG width.
    - Height (number) default 200 px [100..600] step 10 — SVG height.

- **VexFlow Score** `vexflow-partition`
  - Summary: Displays a simple score from a chord progression.
  - Documentation: Generates a simple score (SVG) from a chord progression. Accepts roman numerals (I V vi IV) or chord symbols (C Am F G). Chords are displayed as block chords on the staff.
  - Inputs: Progression (text)
  - Outputs: SVG (text)
  - Parameters:
    - Progression (text) default "I V vi IV" — Roman numeral progression or chord symbols (e.g. C Am F G).
    - Key (text) default "C" — Progression key.
    - Clef (choice) default "treble" options: treble / bass / alto / tenor — Staff clef.
    - Width (number) default 500 px [200..1000] step 10 — SVG width.
    - Height (number) default 160 px [100..400] step 10 — SVG height.

- **VexFlow Staff** `vexflow-portee`
  - Summary: Displays a musical staff from a text notation.
  - Documentation: Generates a musical staff (SVG) from a text notation. Format: note/octave/duration, e.g. « C4/q D4/8 E4/8 F4/q G4/q ». Durations are w, h, q, 8, 16, 32. Chords use +: « C4+E4+G4/q ». Connect the SVG output to a « Text output » node or view it directly in the node.
  - Inputs: Notation (text)
  - Outputs: SVG (text)
  - Parameters:
    - Notation (text) default "C4/q D4/8 E4/8 F4/q G4/q" — Notes to display. Format: note/octave/duration (e.g. C4/q, D4/8, F#4/q, C4+E4+G4/q).
    - Clef (choice) default "treble" options: treble / bass / alto / tenor — Staff clef.
    - Width (number) default 500 px [200..1000] step 10 — SVG width.
    - Height (number) default 160 px [100..400] step 10 — SVG height.

- **VexFlow Tab** `vexflow-tab`
  - Summary: Displays a tablature from a text notation.
  - Documentation: Generates a tablature (SVG) from a string-fret text notation. Format: « string-fret/duration », e.g. « 6-3/q 5-0/q 5-2/q 4-0/q 5-3/q ». The « Tuning » parameter sets the title (guitar, ukulele, bass).
  - Inputs: Tablature (text)
  - Outputs: SVG (text)
  - Parameters:
    - Tablature (text) default "6-3/q 5-0/q 5-2/q 4-0/q 5-3/q" — Tablature to display. Format: string-fret/duration (e.g. 6-3/q = 6th string, 3rd fret, quarter note).
    - Tuning (choice) default "Standard guitar" options: Standard guitar / Ukulele / Bass — Tuning displayed in title (notation remains string-fret).
    - Width (number) default 500 px [200..1000] step 10 — SVG width.
    - Height (number) default 160 px [100..400] step 10 — SVG height.




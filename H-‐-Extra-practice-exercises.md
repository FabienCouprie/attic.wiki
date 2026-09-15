# Attic — Exercise Workbook

> Guided exercises that walk through the application while validating a release.
> Each exercise gives what to set up, what to do, and what you should observe. Tick
> `[ ]` when the observation holds. A box that cannot be ticked is a finding. Note it,
> with the node and the values you used.
>
> Written against **v3.2.2** (260 components). Node, port and parameter names are the
> English ones the application displays. [`COMPONENTS.md`](COMPONENTS.md) documents
> each of them in full.

---

## Before you start

### Build checks (from a source checkout)

- [ ] `npx tsc -b` reports no error
- [ ] `npm test` is green
- [ ] `npm run build` succeeds

### How to run

- **Installed app** (`Attic-Setup-x.y.z.exe`) — the reference for a release. Some exercises only pass here, because they depend on bundled resources.
- **Development**: `npm run dev:electron`. `npm run dev` opens the app in a browser, where folders, native dialogs and some models are not available.

### Requirement tags

| Tag | Meaning |
|---|---|
| 🖥 | Electron only (installed app or `dev:electron`) |
| 🌐 | Downloads a model on first run: allow time and a network connection |
| 🦙 | Needs [Ollama](https://ollama.com) running locally with a model pulled (`ollama pull qwen3:4b` and/or `gemma4:12b`) |
| 🎧 | Use headphones: the effect is spatial |

### Test material to prepare

| Name used below | What |
|---|---|
| **music.wav** | A stereo music excerpt with a real stereo image, 20–30 s |
| **speech-noisy.wav** | A spoken recording with steady background noise (fan, street, hiss), 10–20 s |
| **speech-en.wav** | A clean spoken phrase in English |
| **speech-fr.wav** | A clean spoken phrase in French |
| **chords.mid** | A MIDI file containing chords |
| **picture.png** | Any photo; **text.png** a screenshot of printed text |
| **music folder** | A folder with 10–20 MP3 files |

---

## 1. Startup and interface

### 1.1 Launch
- [ ] The application starts with no error in the developer console
- [ ] The catalog is on the left, collapsed to category level; the canvas is in the centre; the inspector on the right
- [ ] The toolbar shows « Attic (N) », where N is the number of available nodes, and the version (`v3.2.2`) on the right
- [ ] The SoundFont indicator in the toolbar shows ✓: the bundled FluidR3 GM SoundFont was loaded without any action from you
- [ ] The green **Run** button is visible and not covered by the Group / Ungroup / Rename buttons

### 1.2 Catalog
- [ ] The categories are Inputs, Processing, Visualization, Outputs, Collections, Meta-components (once one exists) and Others, with Others last
- [ ] Each category and family shows its node count
- [ ] Clicking a category expands its families; clicking a family expands its nodes
- [ ] Nodes are sorted alphabetically within a family
- [ ] Typing `delay` in Search… filters the nodes and expands every matching group
- [ ] Clearing the search restores the previous collapsed/expanded state
- [ ] **Harmonic Analysis** is under Visualization → Analysis, not under Processing
- [ ] The ‹ button collapses the catalog to a thin strip; › reopens it

### 1.3 Language (FR / EN)
- [ ] The language button shows the current language; clicking it switches FR ↔ EN
- [ ] Categories, families, node names, parameter names and choice values are translated
- [ ] A node's notice (?) and parameter help are translated
- [ ] A node's result message, after a run, is in the chosen language
- [ ] Parameter units are in the chosen language (in EN, e.g. the Groove Box's « Chord duration » reads in beats, not « temps »)
- [ ] Restart the app: the chosen language is kept

### 1.4 Toolbar
- [ ] **Theme** switches between the dark and the violet theme; nodes, catalog and inspector follow
- [ ] Hovering the ☆ **Sound bank** button lists free sound libraries; a link opens in the external browser
- [ ] 🖥 **Documentation** opens the online documentation
- [ ] 🖥 The clock button checks for updates and reports « Up to date » (or offers the newer version)
- [ ] **Resume audio** shows a brief ✓
- [ ] **Detach** opens a second application window

---

## 2. Building a graph

### 2.1 Adding and connecting
- [ ] Drag **Audio input** from the catalog onto the canvas: the node appears where it was dropped
- [ ] Drag **Audio output**, then drag from the output port of Audio input to the input port of Audio output: a cable is created
- [ ] Cables are coloured by type: audio teal, MIDI amber, text blue, control orange, image pink
- [ ] Dragging an audio output onto a MIDI input (e.g. **MIDI output**) is refused
- [ ] Connecting a second cable to an input that already has one replaces the first cable
- [ ] **Mixer**'s Track input accepts several cables at once
- [ ] Ctrl+Z removes the last cable created

### 2.2 Navigating the canvas
- [ ] Left-drag on empty canvas draws a selection rectangle
- [ ] Right-drag pans the canvas; the mouse wheel zooms
- [ ] The minimap (bottom right) shows the nodes coloured by category and can be dragged
- [ ] The zoom controls (bottom left) zoom and fit the view

### 2.3 Notes and frames
- [ ] Click **Add a note**, then click on the canvas: a note is placed there and its text is editable
- [ ] Click **Add a note**, then press Escape: nothing is placed
- [ ] Click **Add frame**, then click on the canvas: a frame is placed behind the nodes
- [ ] A note has no port and cannot be connected

### 2.4 Node header
- [ ] **?** expands and collapses the node's documentation
- [ ] **−** collapses the node to its header; **+** expands it again
- [ ] **×** deletes the node

### 2.5 Deleting and undoing
- [ ] Delete a connected node with × : its cables disappear with it
- [ ] If that node was selected, the inspector empties instead of showing the deleted node
- [ ] Select a node and press Delete: same behaviour
- [ ] Delete from the inspector's delete button: same behaviour
- [ ] Ctrl+Z brings back the deleted node with its cables

### 2.6 Copy, cut, paste
- [ ] Set a **Filter + Response** to Highpass / 2000 Hz, select it, Ctrl+C then Ctrl+V: a copy appears, offset and selected, with the same parameters
- [ ] Changing the copy does not change the original
- [ ] Copy a node that has run: the copy is in the waiting state and shows no result from the original
- [ ] Copy an Audio input that has a file loaded: the copy arrives without the file
- [ ] Cut the same Audio input (Ctrl+X) and paste it: it keeps its file, and the original is gone
- [ ] Copy three connected nodes: they are pasted with the same relative layout
- [ ] Ctrl+C inside a text field copies the text, not the node

### 2.7 Clearing the canvas
- [ ] The ✕ on the workflow tab (« New workflow (clears the canvas) ») removes every node and cable

---

## 3. Running a graph

### 3.1 First run
- [ ] Build Audio input (**music.wav**) → **Filter + Response** (Lowpass, 500 Hz) → Audio output
- [ ] Load the file from the Audio input node: its name and a player appear
- [ ] Press **Run**: nodes go through running to done, each shows its execution time, and the view fits the graph
- [ ] Audio output plays a muffled version of the music, and the filter node draws its response curve
- [ ] Press Space with the canvas focused: the graph runs again
- [ ] Press Space while typing in a text field: a space is typed and nothing runs

### 3.2 Targeted run and cache
- [ ] Click ▶ on the Filter node only: the Filter and the nodes upstream of it run; Audio output does not
- [ ] Run the whole graph twice without changing anything: the second run is almost instantaneous (results are cached)
- [ ] Change the Filter cutoff to 3000 Hz: the Filter and Audio output go back to waiting; Audio input keeps its result
- [ ] ↺ on a node resets that node and everything downstream
- [ ] The toolbar **Reset** button resets every node

### 3.3 Errors
- [ ] Place **AI Denoise** with nothing connected and run: the node reports its missing input as an error instead of failing silently
- [ ] **Mixer** with a single track connected reports « ≥ 2 inputs. »
- [ ] An error on one branch does not prevent an independent branch from completing

---

## 4. Inspector

- [ ] Selecting a node shows its name, notice and parameters
- [ ] Numbers, sliders, choices and text fields edit the node, and the node resets
- [ ] Each parameter's help text is shown
- [ ] Choice parameters show values in the interface language, and a node added in EN runs with its defaults (no value refused because of the language)
- [ ] Clicking empty canvas clears the inspector

---

## 5. Saving and opening

### 5.1 Save and Save as
- [ ] 🖥 On a new graph, Ctrl+S opens a save dialog proposing `attic-YYYY-MM-DD.json` in the working folder
- [ ] After saving, the window title reads `[Attic] <file>.json` and the file name appears in the toolbar
- [ ] Change a parameter and press Ctrl+S: the file is written without a dialog
- [ ] Ctrl+Shift+S (or **Export**) always opens the dialog, to save under another name
- [ ] 🖥 With a file open, change something, wait 30 s, then reopen the file: the change is there (auto-save)

### 5.2 Open
- [ ] **Import** (or Ctrl+O) with the saved file restores nodes, cables, parameters and meta-components; every node is waiting
- [ ] 🖥 Audio input nodes find their file again
- [ ] Importing a file that is not JSON shows « Invalid file: not an Attic workflow (unreadable JSON). » and leaves the canvas unchanged

### 5.3 Restart
- [ ] Save, quit and relaunch: the last saved graph is back on the canvas

### 5.4 Graph embedded in an MP3
- [ ] Build Audio input → Filter + Response → **WAV → MP3**, run, and download the MP3 from the WAV → MP3 node
- [ ] Clear the canvas, load that MP3 into a new Audio input and run: the message reads « Onboard graph detected! N nodes · M connections »
- [ ] The nodes of the original graph appear on the canvas, connected

---

## 6. Meta-components

### 6.1 Group and navigate
- [ ] Click **Group** with nothing selected: « Select at least two nodes to group. »
- [ ] Select two connected nodes and click **Group**: a single meta-node replaces them
- [ ] The meta-component appears in the catalog under Meta-components
- [ ] Double-click the meta-node: its inside opens with a breadcrumb « Workshop › name », and the exposed input/output nodes are visible
- [ ] Inside, **+ Input** and **+ Output** add exposed ports
- [ ] Click « Workshop » in the breadcrumb: back to the main graph
- [ ] Run the main graph: the meta-node produces the same result as the two nodes did

### 6.2 Rename and ungroup
- [ ] Select the meta-node and click **Rename**: the new name shows on the node and in the catalog
- [ ] Select it and click **Ungroup**: the original nodes come back, connected

### 6.3 Catalog
- [ ] Create a meta-component, restart the app: it is still in the catalog
- [ ] × next to a meta-component asks for confirmation, then removes it from the catalog and its instances from the canvas
- [ ] 🗑 on the Meta-components category asks for confirmation, then removes all of them

---

## 7. Audio inputs and monitoring

- [ ] **Audio input** loads WAV, MP3, FLAC and OGG files
- [ ] 🖥 **Recorder** asks for the microphone, records, and passes the take on when run
- [ ] **Audio output** with Volume at 50 % plays half as loud
- [ ] **Listening Point** inserted mid-chain plays the signal at that point and passes it on unchanged
- [ ] **A/B Comparator** with the dry signal on A and a Compressor's output on B: Listen = B plays the compressed version; with Match levels = Yes, the two are heard at the same peak level
- [ ] **Waveform Viewer** draws the waveform with zoom and a scrollbar

---

## 8. Editing

### 8.1 Joining and aligning
- [ ] **Audio Join** of two 10 s tracks with Overlap = 2 s outputs 18 s, with a crossfade in the middle
- [ ] **Track Aligner**, Reference 10 s, Track 5 s, Position = After: 5 s of silence at the end; Before: 5 s of silence at the start; both outputs last 10 s
- [ ] **Track Aligner**, Reference 5 s, Track 10 s, Position = Before: keeps the start and fades in; After: keeps the end and fades out; the output lasts 5 s
- [ ] **Track Aligner** with two tracks of the same length: exact copy, no fade

### 8.2 Zones
- [ ] **Multi-Zone Selector** on **music.wav**: draw two zones on the waveform
- [ ] → **Zone Mask** (Zones output to Zones input), Action = Mute zones: the two zones are silent, the rest plays
- [ ] Action = Keep zones: only the two zones play
- [ ] Adding a third zone in the selector resets the Zone Mask downstream, but the selector's waveform stays displayed

### 8.3 Mixer
- [ ] **Mixer** with three generators connected to its Track input outputs their sum
- [ ] With three loud tracks, the sum clips (the notice warns that there is no per-track level and no limiter)

---

## 9. Effects

### 9.1 Classic effects
- [ ] **Compressor**, Threshold −30 dB, Ratio 8 ∶1, on **music.wav**: the result is denser and more even
- [ ] **Convolution Reverb (IR)**, Type = Hall, Decay 3 s, Mix 50 %: the sound gets a long tail
- [ ] Type = Spring: a different, springy character
- [ ] Run twice with the same Seed: identical result; another Seed: another room of the same size
- [ ] Load an external IR (WAV) from the node: the synthetic parameters no longer apply and the external IR is heard
- [ ] **Bitcrusher**, Bits 4, Rate 8000 Hz: crunchy, aliased sound; Bits 16, Rate 44100 Hz: almost unchanged
- [ ] **Gate/Expander**, Mode Gate, Threshold −40 dB, on **speech-noisy.wav**: the noise is cut between words; Mode Expander, Ratio 4: gentler attenuation
- [ ] **Ring Modulator** on a 440 Hz **Frequency Generator**, Frequency 200 Hz: metallic tone (sidebands at 240 and 640 Hz, visible on a **Spectrum Analyzer**)
- [ ] **SoundTouch Tempo**, Tempo 0.5 x: twice as long, same pitch

### 9.2 Profile-based noise reduction
- [ ] **speech-noisy.wav** → **Extract Zone** (Start and Duration on a passage with noise only) → **Noise Profile** → Profile input of **Noise Reduction**; the full recording on its Audio input
- [ ] Run: the background noise is reduced; Floor at 0 % reduces more, with some « musical » artefacts

---

## 10. AI Denoise

- [ ] 🖥 **speech-noisy.wav** → **AI Denoise** → Audio output: the noise is removed with no profile to provide
- [ ] The message reads « Noise floor: −X dB · overall level −Y dB · output 44.1 kHz » (or the input's rate), with X clearly negative
- [ ] **In the installed app** too: no « GTCRN model not found » error
- [ ] Strength 50 %: some hiss comes back, more natural between words
- [ ] Output = Model 16 kHz: the message says « output 16 kHz »
- [ ] On **speech-en.wav** (already clean), the noise floor barely moves: the model correctly does almost nothing
- [ ] On **music.wav**, the model also removes what is not a voice (expected: it was trained on speech)

---

## 11. AI Separator

- [ ] 🖥 **music.wav** → **AI Separator**, Model = Demucs 6s: Drums, Bass, Vocals, Other, Guitar, Piano are each produced and sound distinct
- [ ] Model = Demucs (HT): 4 stems; Guitar and Piano are empty
- [ ] Model = MDX-Net: vocals and instrumental

---

## 12. Geometric transformations

> Seven effects that make a topological property audible. Each message states whether the property is reached with the chosen settings. Use headphones 🎧.

### 12.1 Möbius Strip
- [ ] 🎧 **music.wav** → **Möbius Strip**, Side = Stereo, Laps = 1: the stereo image turns continuously, left and right are swapped at the end, and the message ends with « ends on the other side · stereo image flipped every lap »
- [ ] Laps = 2: back to the original image at the end; message « strip closed »
- [ ] Halfway through a lap, the image is still wide, not collapsed to mono
- [ ] A mono source (**Frequency Generator**, 10 s): message « sound with no width placed on the edge »; the sound goes left → right during the first lap and back during the second
- [ ] One lap lasts the whole input: with Laps = 2 the output is twice as long as the input
- [ ] Side = Phase, Mix = 50 %, Laps = 2 on a 10 s **Noise Generator** (Duration 10 s): over the 20 s output, the sound fades out completely at 10 s, then comes back; the message gives « equivalent shift 0.050 Hz »

### 12.2 Torus
- [ ] 🎧 **Torus** with defaults (Ratio 2:3, Laps 3): the position turns and the level breathes; message « trajectory closed (closes at lap 3) »
- [ ] Laps = 4: « not closed yet: it takes a multiple of 3 laps »
- [ ] Ratio = Golden ratio, Laps = 8: « never closes · closest return at lap …, …° off »
- [ ] Depth = 0 %: the level stops moving, only the rotation remains

### 12.3 Klein Bottle
- [ ] 🎧 **music.wav** → **Klein Bottle** (Rising, Duration 30 s, Cycle 3 s, Octaves 4): an endless rising glissando
- [ ] The message reads « 4 voices · one lap of the range in 12.0 s · full return at 24.0 s »
- [ ] Over the run, the sound migrates voice by voice from one side to the other, with no audible jump
- [ ] Duration = 20 s: « too short for the full return, which takes 24.0 s »
- [ ] Spread = 0°: the voices are centred and the mirror is no longer heard

### 12.4 Braid
- [ ] 🎧 **music.wav** → **Braid** with defaults (3 strands, Word `1 -2`, Repeats 3): low, mid and high bands cross in space; message « 3 strands · 6 crossings · strands back in place (every 3 patterns) »
- [ ] Repeats = 4: « strands not back yet: it takes a multiple of 3 patterns »
- [ ] Word `1`, Repeats 2: back in place every 2 patterns
- [ ] Strands = 4, Word `1 2 3`, Repeats 4: back in place every 4 patterns
- [ ] Word `1 x`: error « Invalid braid word near « x » … »
- [ ] Relief = 0 %: bands still swap places, but you can no longer hear which one passes in front

### 12.5 Dirac Belt
- [ ] 🎧 **music.wav** (20 s) → **Dirac Belt** with defaults (Laps 2, Witness 100 %): the sound circles around you
- [ ] The output lasts 40 s (one lap per input length); silence falls at 20 s, when the circling sound comes back to the front inverted; message « 2 laps · 40.0 s · cancels against the witness at 20.0 s, back intact the next lap »
- [ ] Witness = 0 %: « without a witness, the sign change is inaudible », and no silence at 20 s

### 12.6 Inversion Mirror
- [ ] **Frequency Generator** 440 Hz → **Inversion Mirror** (Pivot 632 Hz) → **Spectrum Analyzer**: the peak is at about 908 Hz
- [ ] The message reads « pivot 632 Hz · everything below 18 Hz leaves the band · …% of the energy lost »
- [ ] On **speech-en.wav**: the voice becomes a whistle with its lows on top
- [ ] Laps = 2: mirror and original alternate, with a crossfade

### 12.7 Cantor Dust
- [ ] **speech-en.wav** → **Cantor Dust**, Levels 4, Mode = Last level only: the phrase is hollowed out; message « 4 levels · 16 fragments of … ms · 20% of the sound kept »
- [ ] Levels = 7: « 128 fragments », 6 % of the sound kept, with no clicks
- [ ] Mode = Construction: levels 0 to 4 are played one after the other, each fragment repeating the previous level's gesture in miniature

---

## 13. Generators

### 13.1 Tones and noise
- [ ] **Frequency Generator**, Input = Frequency, 440 Hz, Sine: a pure A, with no click at the start or end
- [ ] Input = Note, Note `A4`: the same tone; `C#5`, Square: a rich 8-bit tone
- [ ] **Noise Generator** → **Spectrum Analyzer**: White is flat, Pink falls with frequency, Brownian falls faster and sounds deep
- [ ] **Metronome**, 120 BPM, 4/4, Timbre Click: regular clicks with the first beat accented; 3/4 gives a 3-beat pattern; Woodblock a different sound

### 13.2 Sequencers
- [ ] **Drum Sequencer**: clicking cells edits the pattern; Steps = 32 widens the grid; Swing = 50 % gives a shuffled groove
- [ ] **Melodic Sequencer**: clicking cells adds notes; changing Scale changes the rows; the tonic row is highlighted
- [ ] **Melodic Sequencer**'s MIDI output → **MIDI output** plays the same melody

### 13.3 Groove Box
- [ ] **Groove Box** with defaults → Audio output: chords, bass, melody and drums play together
- [ ] Seed = 42, run twice: the same melody; Seed = 0: a new melody each run
- [ ] Genre = Custom, Progression `ii-V-I`: the chords follow that progression
- [ ] Set **Melody instrument** and **Bass instrument** to two clearly different presets (e.g. a flute and a slap bass)
- [ ] MIDI bass → **MIDI Join** (MIDI 1), MIDI melody → MIDI Join (MIDI 2) → **MIDI output** (Instrument = Follow MIDI): the bass, then the melody, are heard with the chosen instruments, not silent and not piano
- [ ] MIDI chords → **MIDI output** (Follow MIDI): the chords play with the Chord instrument preset
- [ ] Drum volume = 50: the drums sit lower against the other parts

---

## 14. Neural reservoirs

- [ ] **Neural Reservoir** → Audio output: an emergent melody
- [ ] Neurons = 5: short, repetitive patterns; Neurons = 40: more complex patterns
- [ ] Spectral radius = 150 %: more chaotic
- [ ] Seed = 12345: the same melody on each run; Seed = 0: a new one each run
- [ ] Its MIDI output → **MIDI Transposer/Quantizer** → **MIDI output**: the transformed melody plays
- [ ] **Multi-reservoir**: a polyphonic piece with melody, bass, harmony and rhythm, and four MIDI outputs
- [ ] Influence = 0 %: the four voices are independent; Influence = 100 %: the voices follow the rhythm

---

## 15. MIDI

### 15.1 Playback and synthesis
- [ ] **MIDI Player**: load **chords.mid** from the inspector; it synthesizes the file and passes the MIDI on
- [ ] Synthesis = FM/Oscillators: the sound is synthesized; Synthesis = SoundFont: sampled instruments
- [ ] Instrument set to a preset other than Follow MIDI: the whole file plays with that preset
- [ ] Load another `.sf2` from the toolbar: the ✓ stays, and MIDI nodes use the new SoundFont on their next run

### 15.2 Transformations
- [ ] **MIDI Transposer/Quantizer**, Transpose +5: the file sounds a fourth higher; Quantization 1/16 snaps the onsets
- [ ] **MIDI Arpeggiator**, Direction Up, Speed 1/16: chords become arpeggios; UpDown goes back and forth; Octaves 2 spans two octaves
- [ ] Direction Random, Seed 0: the message shows the seed drawn; entering that seed reproduces the order
- [ ] **MIDI Loop**, Repeats 4: the file plays four times in a row
- [ ] **MIDI Join**, Overlap 0: the second file starts right after the first

### 15.3 Transcription and display
- [ ] **Frequency Generator** (Note `A4`) → **MIDI Transcriber** (Monophonic) → **MIDI output**: an A is heard
- [ ] Method = Polyphonic (Basic Pitch ONNX) on a piano excerpt: several simultaneous notes are transcribed
- [ ] **MIDI Score** draws a staff from **chords.mid**; Clef = bass changes the clef

---

## 16. ABC notation

> ABC is a text score format. These nodes let a language model read, edit and write music as text, and check that it did not break what had to stay fixed.

### 16.1 ABC → MIDI
- [ ] **ABC → MIDI** with its default score (Speed the Plough) → Audio output: the tune plays, with the chord symbols on a separate guitar track
- [ ] The message gives title, key, meter, tempo, number of notes and duration; the Key output reads `G`
- [ ] Chord symbols = Ignore: only the melody plays
- [ ] Paste into the ABC parameter a text holding two tunes (`X:1` … and `X:2` …), Tune = 2: the second tune plays, and the message says « tune 2 of 2 »
- [ ] Paste a language model's answer with prose around a ```` ```abc ```` code block: only the score in the block is played, and the prose is not reported as unread notes
- [ ] A score with a first and second ending (`|1` … `:|2` …) plays the repeat correctly
- [ ] A text with no notes and no `X:` field: « No ABC score found: the text contains neither notes nor an X: field. »

### 16.2 MIDI → ABC
- [ ] **Groove Box** MIDI chords → **MIDI → ABC** → **Text Output**: a readable ABC score with bars, chords and a `K:` field
- [ ] Key = Auto: the message includes « K:… inferred (confidence …) »
- [ ] Round trip: MIDI → ABC's ABC output → the Text input of **ABC → MIDI**: the same chords are heard; the MIDI → ABC message says « exact grid of … per quarter, no note moved »
- [ ] Groove Box MIDI drums → MIDI → ABC: « No note to write (N drum note(s) ignored). »
- [ ] On a MIDI with held, overlapping notes, Overlaps = Shorten into one line: the message warns « N note(s) shortened: round trip not exact »

### 16.3 ABC Constraints
- [ ] Two **Text Input** nodes holding the same ABC score → **ABC Constraints** (Original, Edited), Check = Reharmonization: « Compliant: everything that had to stay fixed did. », and Validated ABC carries the score
- [ ] Change one melody note in the Edited text: the node is not compliant, the message names the bar and the note that changed, and Validated ABC is empty
- [ ] Same edit, Check = Pitch change: compliant (bars, meter and rhythm are kept)
- [ ] Remove a whole bar: the message reports the bar count difference
- [ ] Violation messages are in the interface language
- [ ] Check = Custom, Invariants `foo`: « Unknown invariants: foo. … »
- [ ] The Report output also gives « strong beats in the chord: … · notes in the scale: … »

### 16.4 ABC Editing by LLM
- [ ] 🦙 Text Input (an ABC tune with chords) → **ABC Editing by LLM**, Operation = Reharmonize, Model `qwen3:4b` or `gemma4:12b`
- [ ] The first run loads the model (allow minutes); the message ends with « Edit accepted after N attempt(s), in S s »
- [ ] The Report lists each attempt, accepted or rejected with its reason
- [ ] The ABC output → ABC → MIDI plays the same melody with new chords
- [ ] Original and edited → **ABC Constraints**, Check = Reharmonization: compliant
- [ ] Operation = Rewrite pitches, Result key `Em`, Instruction « Rewrite the melody in E minor »: the result has `K:Em`, the rhythm is unchanged, and the report notes « original chord symbols removed: the key changed »
- [ ] Original and result → ABC Constraints, Check = Pitch change: compliant
- [ ] With Ollama stopped: the node fails with an explicit error, not an endless wait

### 16.5 ABC Cover
- [ ] Text Input (an ABC tune with chords) → **ABC Cover**, Style = Ballad → Audio output: flute melody, piano arpeggios, fingered bass
- [ ] The message reads « « Ballad … » cover · … BPM · accompaniment N notes · bass N notes · … s · melody and chords verified intact »
- [ ] Style = Waltz on a 3/4 tune: bass – chord – chord on each bar; Bossa nova: syncopated accompaniment
- [ ] When the chord changes between two accompaniment hits, the new chord is struck (no bar stays on the old chord)
- [ ] Tempo = 80: slower cover; Tempo = 0: the score's own tempo
- [ ] The ABC output is a valid score: ABC → MIDI plays the cover with its voices

---

## 17. Visualization and analysis

- [ ] **Spectrum Analyzer** on a 440 Hz sine: a sharp peak at 440 Hz; Scale = Linear changes the frequency axis
- [ ] **Spectrogram** on **music.wav**: time × frequency image; a harmonic sound shows horizontal lines
- [ ] **VU-meter / LUFS**: RMS, peak, true peak and LUFS bars with values in dB; its text output carries the measures
- [ ] **ColorSynth**: a palette of 6 colours, warm for a bass sound, cold for a high-pitched one
- [ ] **Chord Detector** on a harmonic track: the chord progression with timestamps; Analysis window 0.2 s gives finer detection
- [ ] **Harmonic Analysis** on **music.wav**: Key, Progression and Detected chords outputs; Style = Jazz changes the suggested progression
- [ ] **Audio Analysis**: tempo, key and song/instrumental type
- [ ] **Emotional Analysis**: an emotion inferred from the music alone
- [ ] A node's result message has a ⧉ copy button; pasting in another app gives the text

---

## 18. Speech and text

### 18.1 Text to speech
- [ ] **Text Input** (English sentence) → 🌐 **Kokoro TTS** → Audio output: natural English speech; another Voice changes the speaker; Speed 1.5 speaks faster
- [ ] Text Input (French sentence) → 🌐 **French TTS**: French speech
- [ ] 🌐 **Piper TTS** and **MMS-TTS Multilingual** each produce speech in the chosen language

### 18.2 Speech to text
- [ ] **speech-en.wav** → 🌐 **Whisper (English)** → **Text Output**: the transcription matches the recording
- [ ] **speech-fr.wav** → 🌐 **Sherpa ASR**, Language = French: a French transcription
- [ ] Round trip: Text Input → Kokoro TTS → Whisper (English): the text comes back approximately

### 18.3 Language models and translation
- [ ] 🦙 **Ollama LLM** with its default prompt → **Text Output**: lyrics are generated; Text Output can copy and download them
- [ ] Ollama stopped: an explicit error
- [ ] Text Input (French) → 🌐 **OPUS-MT Translation**, Pair = French → English: English text
- [ ] **Edit Text** transforms incoming text (replace, case)

---

## 19. Generative audio

- [ ] 🌐 **MusicGen**, prompt « A happy upbeat pop song with electric guitars », Duration 10 s: music is generated (the first run downloads the model); a second run is faster
- [ ] 🖥 **Stable Audio 3**, default prompt, Duration 10 s: a stereo loop is generated; Seed ≥ 0 reproduces it

---

## 20. Prompts and scripts

- [ ] **Instrument Names**, **Musical Styles**, **Emotions**, **Vocal Ranges** each output their list; Format = Bullets uses « • »; Family = Strings keeps only strings; in EN, the lists are in English
- [ ] The four lists → the four inputs of **AI Script Generator**: a structured script (instruments, styles, emotions, vocal range, prompt)
- [ ] Another Seed gives another draw
- [ ] **Color → Sound AI**, Color 1 = Blue: a melancholic script; adding Color 2 = Red blends both profiles
- [ ] **Prompt → graph**, Method = Keywords, prompt « noise then output »: Noise Generator → Audio output appear on the canvas, connected
- [ ] Default prompt (stereo delay, hall reverb, compressor, output): the chain appears in that order with default parameters
- [ ] 🦙 Method = Ollama (AI): a graph is generated from a free-form prompt
- [ ] Running Prompt → graph twice does not produce duplicate-key warnings in the console

---

## 21. Images

- [ ] **Cover Art Generator**, Prompt « dark ambient night », Title « Nocturne », Style Bauhaus: a cover with title inserted
- [ ] Style = Concentric changes the design; Prompt « fire rock energy » gives warm colours with Palette = Auto
- [ ] Seed = 42: the same cover each run; Seed = 0: a new one
- [ ] Format = PNG → **Image Export** 🖥: a PNG file is written and its path returned
- [ ] 🖥 **Text to image**, default prompt: a 512×512 image, shown in **Image Renderer**
- [ ] **Image input** (**picture.png**) → 🌐 **Image Caption**: an English description
- [ ] **Image input** (**text.png**) → 🌐 **OCR**: the printed text is recognised
- [ ] **Pixeltone** or **Sound Drawing** on **picture.png**: an image becomes sound

---

## 22. Collections

- [ ] 🖥 **Music player** on the **music folder**: plays the tracks, Shuffle and Loop work
- [ ] 🖥 **WAV→MP3 conversion** from a folder of WAV files: MP3 files are written to the output folder
- [ ] 🖥 **Sound Map** on the **music folder**: an HTML map is generated and opens in the browser; Style and Aesthetic change its look
- [ ] 🖥 **Track classification** on the **music folder**: a report, groups, nearest neighbours and a chart; its Coordinates output → **Coordinates on Map** places the tracks by similarity
- [ ] 🖥 **Exhibition Gallery** on the **music folder**: an HTML gallery with a cover per track

---

## 23. Node Manager

- [ ] 🖥 **Node Manager**, Action = Export, pick a node: a `.zip` is written
- [ ] Action = Import with that `.zip`: the node is installed and the catalog refreshes without restarting

---

## 24. Updates and release

- [ ] 🖥 On an older installed version, the update check offers the new version; ↓ downloads it with progress, and ⟳ restarts into it
- [ ] After the update, meta-components, language and the saved work in progress are still there
- [ ] The installed app runs **AI Denoise** and **AI Separator** from its bundled models, without network access

---

## Summary

| Section | Checks | Validated |
|---|---:|---|
| Before you start | 3 | ___ / 3 |
| 1. Startup and interface | 25 | ___ / 25 |
| 2. Building a graph | 31 | ___ / 31 |
| 3. Running a graph | 14 | ___ / 14 |
| 4. Inspector | 5 | ___ / 5 |
| 5. Saving and opening | 12 | ___ / 12 |
| 6. Meta-components | 12 | ___ / 12 |
| 7. Audio inputs and monitoring | 6 | ___ / 6 |
| 8. Editing | 10 | ___ / 10 |
| 9. Effects | 11 | ___ / 11 |
| 10. AI Denoise | 7 | ___ / 7 |
| 11. AI Separator | 3 | ___ / 3 |
| 12. Geometric transformations | 31 | ___ / 31 |
| 13. Generators | 14 | ___ / 14 |
| 14. Neural reservoirs | 7 | ___ / 7 |
| 15. MIDI | 12 | ___ / 12 |
| 16. ABC notation | 33 | ___ / 33 |
| 17. Visualization and analysis | 9 | ___ / 9 |
| 18. Speech and text | 10 | ___ / 10 |
| 19. Generative audio | 2 | ___ / 2 |
| 20. Prompts and scripts | 8 | ___ / 8 |
| 21. Images | 8 | ___ / 8 |
| 22. Collections | 5 | ___ / 5 |
| 23. Node Manager | 2 | ___ / 2 |
| 24. Updates and release | 3 | ___ / 3 |
| **Total** | **283** | ___ / 283 |

# Title: MIDI Note Processing and Algorithmic Music Generation

## 1. Objectives

The main objectives of this laboratory experiment are:

1. To print MIDI channels, notes, and their corresponding frequencies.
2. To create beat, harmony, and melody using MIDI notes.
3. To play individual MIDI (`.mid`) files.
4. To combine beat, harmony, and melody into a single audio file.
5. To convert MIDI files into standard audio (`.wav`) files.

## 2. Background Theory

### 2.1 MIDI Standard

MIDI (Musical Instrument Digital Interface) is a standard protocol used to communicate musical information between electronic musical instruments, computers, and software.

MIDI does not store actual sound. Instead, it stores musical instructions such as which note to play, when to play it, how long to play it, and which instrument or channel to use.

**MIDI Notes:**

MIDI notes represent different musical pitches. Each note is assigned a numerical value ranging from 0 to 127.

**Note Frequency:**

Every MIDI note corresponds to a particular sound frequency measured in Hertz (Hz).

The frequency of a MIDI note can be calculated using:

\[
f = 440 \times 2^{(n-69)/12}
\]

Where:
- `f` = Frequency in Hertz (Hz).
- `n` = MIDI note number.
- 440 Hz = Frequency of standard A4 note.

### 2.2 Music Theory

Music theory explains how different musical elements are organized to create music.

**Beat:**

A beat is the basic rhythmic unit of music. It provides the timing and rhythm of a musical composition.

**Harmony:**

Harmony is created when two or more musical notes are played together. It adds depth and richness to music.

**Melody:**

A melody is a sequence of musical notes played one after another to create a recognizable musical tune.

### 2.3 Python Libraries

The following Python libraries are used in this experiment:

- **Mido:** Used to create, read, modify, and process MIDI files. It helps access MIDI messages, channels, and note information.
- **Pygame:** Used to play MIDI music and handle audio playback in Python.

## 3. Procedure

The following steps describe the general procedure performed in this experiment:

1. Set up the Python environment and install the required libraries.
2. Import the necessary Python libraries, including Mido and Pygame.
3. Create MIDI files containing musical notes and identify their corresponding MIDI channels and frequencies.
4. Generate separate MIDI files for beat, harmony, and melody.
5. Play each individual MIDI file to check the generated musical output.
6. Combine the beat, harmony, and melody into a single musical composition.
7. Convert the generated MIDI composition into a standard WAV audio file.
8. Save the generated MIDI and audio files in their respective folders.

## 4. Output

The experiment produces separate MIDI files for beat, harmony, and melody, along with the combined musical composition in audio format.

### MIDI Output

The generated MIDI files are stored in the `midi-clips` folder.

- [View MIDI Clips](midi-clips/)

### Audio Output

The generated WAV audio files are stored in the `audio-clips` folder.

- [View Audio Clips](audio-clips/)

The audio files demonstrate the individual and combined musical elements generated during the experiment.

## 5. Conclusion

In this laboratory experiment, we learned how to process MIDI notes and generate music using Python. We explored MIDI channels, note numbers, and their corresponding frequencies. We also created beat, harmony, and melody separately and combined them into a single musical composition. Finally, we learned how to play MIDI files and convert them into standard WAV audio files using Python libraries. Overall, this experiment helped us understand the basics of MIDI processing and algorithmic music generation.

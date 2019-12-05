# Track Definition

This document explains how to define a Zapperment track.

## channels

### channels.elements

### channels.elements.playing

Determines whether or not a channel is playing – if its sound output can be heard.

* Type: boolean
* Default: `false`

| Value | Description |
| --- | --- |
| `true` | The channel is playing, its sound output can be heard |
| `false` | The channel is not playing, its sound output cannot be heard |

### channels.elements.pitch

The pitch range of the music this channel is playing, specified by `min` and `max`.

#### channels.elements.pitch.min

The lowest musical note this channel is playing.

* Type: string or `null`
* Default: `null`

| Value | Description |
| --- | --- |
| `null` | Pitch does not apply to this channel; use this for drums, percussion, noise, sound effects, etc.
| `"C-2"` | MIDI note 0 |
| `"C#-2"` | MIDI note 1 |
| `"D-2"` | MIDI note 2 |
| `"D#-2"` | MIDI note 3 |
| `"E-2"` | MIDI note 4 |
| `"F-2"` | MIDI note 5 |
| `"F#-2"` | MIDI note 6 |
| `"G-2"` | MIDI note 7 |
| `"G#-2"` | MIDI note 8 |
| `"A-2"` | MIDI note 9 |
| `"A#-2"` | MIDI note 10 |
| `"B-2"` | MIDI note 11 |

(…)

| Value | Description |
| --- | --- |
| `"C3"` | MIDI note 60 |
| `"C#3"` | MIDI note 61 |
| `"D3"` | MIDI note 62 |
| `"D#3"` | MIDI note 63 |
| `"E3"` | MIDI note 64 |
| `"F3"` | MIDI note 65 |
| `"F#3"` | MIDI note 66 |
| `"G3"` | MIDI note 67 |
| `"G#3"` | MIDI note 68 |
| `"A3"` | MIDI note 69 |
| `"A#3"` | MIDI note 70 |
| `"B3"` | MIDI note 71 |

(…)

| Value | Description |
| --- | --- |
| `"C8"` | MIDI note 120 |
| `"C#8"` | MIDI note 121 |
| `"D8"` | MIDI note 122 |
| `"D#8"` | MIDI note 123 |
| `"83"` | MIDI note 124 |
| `"F8"` | MIDI note 125 |
| `"F#8"` | MIDI note 126 |
| `"G8"` | MIDI note 127 |

#### channels.elements.pitch.max

The highest musical note this channel is playing.

* Type: string
* Values table: see [channels.elements.pitch.min](#channelselementspitchmin) above



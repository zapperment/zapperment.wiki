Consider a [[basic example|Example Reason Tracks]] for a Zapperment composition definition with four
tracks, synth lead, synth pad, bass and drums.

When only the bass and drums are playing, this would mean the
[[playing|Zapperment Composition Definition#tracksplaying]] element is set like this:

| Track | `tracks.playing` |
| ----- | ---------------- |
| 1     | `false`          |
| 2     | `false`          |
| 3     | `true`           |
| 4     | `true`           |

The resulting track definition JSON file:

```json
{
  "tracks": [
    {
      "meta": { "name": "Synthesizer lead (melody)" },
      "trackNumber": 1,
      "playing": false
    },
    {
      "meta": { "name": "Synthesizer pad (chords)" },
      "trackNumber": 2,
      "playing": false
    },
    {
      "meta": { "name": "Bass" },
      "trackNumber": 3,
      "playing": true
    },
    {
      "meta": { "name": "Drums" },
      "trackNumber": 4,
      "playing": true
    }
  ]
}
```

Note that while this is a valid composition definition, it will produce
extremely boring results – you will only ever hear the drums and bass tracks,
because `playing` is set to fixed values on all tracks.

Things become more interesting if you let Zapperment control which tracks are
playing. You do this by defining `playing` as controlled:

```json
{
  "tracks": [
    {
      "meta": { "name": "Synthesizer lead (melody)" },
      "trackNumber": 1,
      "playing": {
        "control": "button1",
        "on": true,
        "off": false
      }
    },
    {
      "meta": { "name": "Synthesizer pad (chords)" },
      "trackNumber": 2,
      "playing": {
        "control": "button1",
        "on": true,
        "off": false
      }
    },
    {
      "meta": { "name": "Bass" },
      "trackNumber": 3,
      "playing": {
        "control": "button1",
        "on": true,
        "off": false
      }
    },
    {
      "meta": { "name": "Drums" },
      "trackNumber": 4,
      "playing": {
        "control": "button1",
        "on": true,
        "off": false
      }
    }
  ]
}
```

With this composition definition, for every loop iteration, Zapperment will
create a different combination of the four tracks by deciding for each track's
combinator device whether to turn button 1 on or off.

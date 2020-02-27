<!-- prettier-ignore -->
This page explains how to control the 
[[type|Zapperment Composition Definition#trackselementstype]]
track element of a Zapperment composition definition for Reason.

Create a track that gives Zapperment control over which pattern the
[Drum Sequencer](https://www.reasonstudios.com/shop/rack-extension/drum-sequencer/)
is playing through rotary knob 1:

[[/images/drum-example.png|Zapperment channel with drum pattern control]]

In the drum sequencer, pattern 1 is playing a basic drum beat with kick, snare
and hi-hat. In pattern 2, a snare drum fill is added to the beat at the end. In
pattern 3, a crash cymbal hit is added to the beat at the beginning. Pattern 4
plays a drum break.

The JSON code to describe this looks like this:

```json
{
  "type": {
    "control": "rotary1",
    "0": {
      "beat": 127
    },
    "43": {
      "beat": 127,
      "fill": 127
    },
    "85": {
      "beat": 127,
      "hit": 127
    },
    "127": {
      "break": 127
    }
  }
}
```


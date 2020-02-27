<!-- prettier-ignore -->
This page explains how to control the 
[[sound|Zapperment Composition Definition#trackselementssound]]
track element of a Zapperment composition definition for Reason.

Let's say you have a track that plays the guitar. You've configured the track's
Combinator button to switch between an acoustic and an electric guitar sound:

[[/images/guitar-example.png|Guitar channel]]

You let Zapperment control if the track plays an electric or acoustic guitar by
making the _sound_ element controllable, through button 2:

```json
{
  "sound": {
    "acoustic": {
      "control": "button2",
      "min": 127,
      "max": 0
    },
    "electric": {
      "control": "button2",
      "min": 0,
      "max": 127
    }
  }
}
```


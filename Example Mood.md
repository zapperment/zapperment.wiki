<!-- prettier-ignore -->
This page explains how to define the 
[[mood|Zapperment Composition Definition#trackselementsmood]]
track element of a Zapperment composition definition.

You will rarely have a track just one of the available moods 100%. It is more
common that you will use the available moods a kind of palette to describe the
mood of your track by combining multiple moods with different values.

This example describes a track that is playing some calm, gentle synthesizer
chords:

```json
{
  "mood": {
    "relaxed": 88,
    "serene": 75,
    "peaceful": 95,
    "meditative": 45,
    "light": 23
  }
}
```

This example describes a track playing a heavy metal riff with a distorted
guitar:

```json
{
  "mood": {
    "aggressive": 73,
    "brutal": 33,
    "dramatic": 73,
    "agitated": 88,
    "bright": 45,
    "heavy": 115
  }
}
```

You can see that this is by no way an exact science, it is an attempt to
describe art to a machine, after all! Try to do your best, don't worry about not
getting it 100% right.

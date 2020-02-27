<!-- prettier-ignore -->
This page explains how to use the track element 
[[timbre|Zapperment Composition Definition#trackselementstimbre]]
in a Zapperment composition definition.

This is the most basic way of defining the timbre for a track that plays a piano
sound:

```json
{
  "timbre": {
    "acousticPiano": 127
  }
}
```

If you have a sound that kind of sounds like a choir, but also somewhat like a
synthesizer pad, you might configure something like this:

```json
{
  "timbre": {
    "aahChoir": 95,
    "warmPad": 31
  }
}
```

For a track that plays a drum beat, you can use the drum and percussion timbres.
The values should represent how dominantly (loud and often) the sound can be
heard:

```json
{
  "timbre": {
    "bassDrum": 83,
    "snareDrum": 54,
    "closedHiHat": 77,
    "openHiHat": 14
  }
}
```

The values are not an exact science – think of it as describing to a friend what
your drum beat sounds like: “It's mostly the kick drum, with the snare hitting
every other beat, together with a hi-hat that plays throughout.”

The JSON code is the “language” you use to talk to Zapperment to describe your
music.


<!-- prettier-ignore -->
This example explains how to control the
track element [[brightness|Zapperment Composition Definition#trackselementsbrightness]]
in Reason.

Let's say your track is playing a
[Moog](https://en.wikipedia.org/wiki/Moog_synthesizer) type synth bass, using a
[Subtractor](https://www.reasonstudios.com/en/reason/instruments/subtractor)
device.

The filter cutoff frequency determines how bright the sound is. If this
frequency setting is fixed, you specify it like this:

```json
{
  "brightness": 95
}
```

It will make listening to the track more interesting if Zapperment can control
the brightness – here's how to make that happen:

The Subtractor is sitting in a Combinator. You assign rotary knob 1 to the
Subtractor's filter frequency. You can now make the sound brighter by rotating
the knob, yay!

[[/images/brightness-example.png|Example for controlling brightness]]

To make Zapperment understand that it, too, can rotate that knob to make the
sound brighter, you use the _brightness_ element like this:

```json
{
  "brightness": {
    "control": "rotary1",
    "min": 31,
    "max": 95
  }
}
```

Zapperment now knows it can vary the brightness. It can turn the rotary knob 1
to make the track's sound brighter or duller.

The _min_ and _max_ properties of the control object specify what the minimum
and maximum setting of the rotary knob sound like.

In this example, we tell Zapperment that if it twists the rotary knob all the
way down, the sound will be quite dull, but not so dull that it cannot be heard
(value `31`). If Zapperment cranks the knob all the way up, the sound will be
rather bright, but not so extremely bright that it hurts (value `95`).

It's your responsibility to map the rotary to the appropriate device in the
Reason rack at the correct range using the Combinator's programmer:

[[/images/combinator-brightness.png|Example for controlling brightness]]


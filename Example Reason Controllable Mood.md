<!-- prettier-ignore -->
As an example for controlling objects, let's take, for example the
[[mood|Zapperment Composition Definition#trackselementsmood]]
element, to see how this is used in the real world.

Here's how you might describe a quiet, relaxed track, for example a warm
synthesizer pad playing chords:

```json
{
  "mood": {
    "relaxed": 127,
    "peaceful": 127
  }
}
```

Here's how you would describe a track with an intense rhythm and driving groove:

```json
{
  "type": {
    "agitated": 127,
    "busy": 127
  }
}
```

Let's say you want to assign a Combinator button to switch between moods. For
example, the button turns on a
[Alligator](https://www.reasonstudios.com/en/reason/effects/alligator) effect
that adds an intense rhythm to the pad – switching the button now switches from
mood “relaxed / peaceful” to “agitated / busy” by letting the 'gator loose on
the pad!

How do we describe to Zapperment what happens when it pushes the button?

<!-- prettier-ignore -->
In the documentation for
[[Controlling Numbers|Controlling Elements in a Composition Definition#controlling-numbers]],
we've seen that we can replace most number values with control objects to 
specify how Zapperment can take control and make variations of the value.

Just using number control, to change the _type_ element depending on a button
being activated, the JSON code looks like this:

```json
{
  "mood": {
    "relaxed": {
      "control": "button2",
      "on": 0,
      "off": 127
    },
    "peaceful": {
      "control": "button2",
      "on": 0,
      "off": 127
    },
    "agitated": {
      "control": "button2",
      "on": 127,
      "off": 0
    },
    "busy": {
      "control": "button2",
      "on": 127,
      "off": 0
    }
  }
}
```

Wow – that's a lot of JSON code to write. It is also increasingly harder to
understand for human readers the more sub-elements you include.

Luckily, you can shorthand this by replacing the whole sub-elements object with
a control object, like this:

```json
{
  "mood": {
    "control": "button2",
    "off": {
      "relaxed": 127,
      "peaceful": 127
    },
    "on": {
      "agitated": 127,
      "busy": 127
    }
  }
}
```

This is more concise and easier to understand. Note that this actually just a
short-hand to make life easier for you, the author of the Zapperment track
definition. To Zapperment's algorithms, both versions have the same effect.

# Contents

<details><summary>show</summary>

- [Introduction](#introduction)
- [Combinator Controls](#combinator-controls)
  - [Rotary Knobs](#rotary-knobs)
  - [Buttons](#buttons)
- [Controlling Numbers](#controlling-numbers)
- [Controlling Objects](#controlling-objects)
- [Controlling Booleans](#controlling-booleans)
- [Controlling Strings](#controlling-strings)

</details>

# Introduction

For each track of your composition, you can define how Zapperment can take
control of the music. This means Zapperment will be able to manipulate what the
audience hears by turning the track's Combinator knobs and buttons.

A combined set of these control settings is called a scene. Zapperment will come
up with a new scene with every loop iteration. It uses artificial intelligence
to come up with scenes it “thinks” will get a positive response from the
audience, based from what it learned before. Every time a listener clicks the
“boo” or “applause” button on the Zapperment website, Zapperment learns a bit
more about what people like to hear and what they don't.

<!-- prettier-ignore -->
Throughout the 
[[Composition Definition|Zapperment Composition Definition#reference]]
documentation, there are already some examples how you can let Zapperment take 
control of the music:

<!-- prettier-ignore -->
- Using [[tracks.playing|Example Reason Tracks Playing]] to turn tracks on and 
  off – the most important control
- Using [[tracks.elements.brightness|Example Reason Brightness]] to make the 
  sound duller or brighter
- Using [[tracks.elements.timbre|Example Reason Controllable Timbre]] to
  change the timbre of the track
- Using [[tracks.elements.sound|Example Reason Controllable Sound]] to control
  the sound type
- Using [[tracks.elements.type|Example Reason Controllable Type]] to
  control drum or sequencer patterns

<!-- prettier-ignore -->
Throughout the 
[[Composition Definition|Zapperment Composition Definition#reference]]
documentation, you can see if something can be defined as controllable or not. 
Most track elements, as well as _playing_, are controllable.

This page explains how to define controls in a more formal way than in the
examples above.

There are three different types of values that you can define as controllable:

- Boolean – on/off switches with two possible values: `true` or `false`
- Numbers – all controllable numbers are integers ranging from 0 to 127
- Objects – JSON structures that contain one or more properties, which in turn
  have one value each

# Combinator Controls

You can use up to 16 tracks in Reason to make up a Zapperment composition. Each
track is one layer of sound that can contain anything, from drums, bass,
synthesizer, samples, audio tracks, etc. Each of these tracks has one
[Combinator](https://www.reasonstudios.com/en/reason/utilities/combinator)
device. Each Combinator device has four rotary knobs and four buttons that can
be freely assigned to control any parameter of the synthesizers, effects,
players or other devices contained in the track's combinator.

In your Zapperment composition definition JSON file, you can then assign these
rotary knobs and buttons freely to track elements. This means Zapperment has up
to 128 ways of controlling your music, eight for each track.

[[/images/rotaries-and-buttons.png|Combinator Rotary Knobs and Buttons]]

To make a track element controllable, in the JSON code, instead of denoting the
fixed value for an element, write an object instead, where the first key is
`control`, with the value set corresponding to the name of the control:

| Name          | Control value |
| ------------- | ------------- |
| Button 1      | `"button1"`   |
| Button 2      | `"button2"`   |
| Button 3      | `"button3"`   |
| Button 4      | `"button4"`   |
| Rotary Knob 1 | `"rotary1"`   |
| Rotary Knob 2 | `"rotary2"`   |
| Rotary Knob 3 | `"rotary3"`   |
| Rotary Knob 4 | `"rotary4"`   |

## Rotary Knobs

To make an element controllable through a rotary knob, specify an object with a
property `control` and value set to `rotary1`, `rotary2`, `rotary3` or
`rotary4`, followed by `min` and `max` properties:

```json
{
  "control": "rotary1",
  "min": 0,
  "max": 127
}
```

The values of the _min_ and _max_ properties are the values of the track element
that you would otherwise use if you were specifying fixed element values (see
example below). The values in most cases will be integer numbers from 0 to 127
(see [Controlling Numbers](#controlling-numbers)), but can also be strings ( see
[Controlling Strings](#controlling-strings)) or booleans
([Controlling Booleans](#controlling-booleans)), in some exceptional cases.

The values describe how the element will be set:

- _min_: at rotary position 0 (knob turned all the way down)
- _max_: at rotary position 127 (knob turned all the way up)

<!-- prettier-ignore -->
💡 [[Example: Controlling a Synth Bass Filter Cutoff|Example Reason Brightness]]

### Using Value Objects Instead of Numbers for Rotary Knobs

In some cases, you may have configured a Combinator rotary knob to change
something drastically from one value to another, in a non-linear way.

<!-- prettier-ignore -->
A typical case of this is assigning a rotary to the pattern selection of a
sequencer. Depending on the position of the rotary, a different pattern is
playing, which may result in different settings for
[[pitch|Zapperment Composition Definition#trackselementspitch]],
[[type|Zapperment Composition Definition#trackselementstype]],
[[texture|Zapperment Composition Definition#trackselementsrhythm]]
or [[mood|Zapperment Composition Definition#trackselementsmood]].

In these cases, you don't want Zapperment to freely choose to turn the knob
between 0 and 127. Instead, you want to tell Zapperment which exact values is
may select using the rotary.

You do this by using numerical values from 0 to 127 as keys for the control
object instead of _min_ and _max_, like this, for example:

```json
{
  "control": "rotary1",
  "0": 120,
  "63": 20,
  "127": 56
}
```

<!-- prettier-ignore -->
💡 [[Advanced Example: Controlling Drum Patterns|Example Reason Controllable Type]]

## Buttons

To make an element controllable through a button, specify an object with a
property `control` set to `button1`, `button2`, `button3` or `button4`, followed
by `off` and `on? properties:

```json
{
  "control": "button2",
  "off": 0,
  "on": 127
}
```

The values of the _on_ and _off_ properties are the values of the track element
that you would otherwise use if you were specifying fixed element values (see
example below). The values in most cases will be integer numbers from 0 to 127
(see [Controlling Numbers](#controlling-numbers)), but can also be objects ( see
[Controlling Strings](#controlling-strings)) or booleans
([Controlling Booleans](#controlling-booleans)), in some exceptional cases.

The values describe how the element will be set:

- _off_: when the button is turned off
- _max_: when the button is turned on

Button controls work the same way that [rotary knob controls](#rotary-knobs)
work, the only difference is that instead of a range of values from minimum and
maximum, you only have two values of off and on.

# Controlling Numbers

Numbers are the most common types of values used to give Zapperment control over
the track elements. When we talk of numbers in this documentation, we always
talk about integers from 0 to 127. See [[Value Scale from 0 to 127]] for an
explanation (“Huh? Why not 0-100?”) and a reference table.

Defining controllable number elements is done by replacing the fixed number
value with an object.

There are two ways of defining this object:

## Controlling Numbers with Min and Max

You can control a number with an object that has _min_ and _max_ properties, for
example:

```json
{
  "control": "rotary1",
  "min": 0,
  "max": 127
}
```

In this case, we tell Zapperment that when it turns the rotary knob all the way
down, it produces a value of 0 for whatever track element this is controlling.
When it turns the knob all the way up, it will produce a full value of 0.
Zapperment will use the full range of the rotary, setting any value from 0
to 127.

## Controlling Numbers with Value Objects

Sometimes, you don't want Zapperment to use the full range of the rotary knob,
but rather tell it: “You can turn the knob to this, this and that value.” This
makes sense, for example, for selecting sequencer patterns, or restricting the
freedom of Zapperment to take control to some specific values that make the most
artistic sense to you.

In these cases, instead of _min_ and _max_, you use the values you want to allow
Zapperment to use as object keys. Note that object keys in JSON cannot be
numbers, so in this case, put then in quotes.

Example:

```json
{
  "control": "rotary1",
  "0": 0,
  "127": 127
}
```

With this example, Zapperment will not set the rotary anywhere from zero to
full, but only ever set to to zero **or** full, with nothing in between.

# Controlling Objects

Many track elements are split up into sub-elements, where each sub-element is
optional and can have a number value from 0 to 127.

These elements are denoted in JSON as objects with number values, like this:

```
{
  ELEMENT_NAME: {
    SUB_ELEMENT_NAME: VALUE
  }
}
```

- `ELEMENT_NAME` can be the name of any of these track elements:

<!-- prettier-ignore -->
  - [[pitch|Zapperment Composition Definition#trackselementspitch]]
  - [[pan|Zapperment Composition Definition#trackselementspan]]
  - [[effects|Zapperment Composition Definition#trackselementseffects]]
  - [[timbre|Zapperment Composition Definition#trackselementstimbre]]
  - [[sound|Zapperment Composition Definition#trackselementssound]]
  - [[type|Zapperment Composition Definition#trackselementstype]]
  - [[texture|Zapperment Composition Definition#trackselementstexture]]
  - [[rhythm|Zapperment Composition Definition#trackselementsrhythm]]
  - [[mood|Zapperment Composition Definition#trackselementsmood]]

- `SUB_ELEMENT_NAME` can be any sub-element of the track elements listed above

<!-- prettier-ignore -->
- `VALUE` is an integer from 0 to 127 (or a note name string for
  [[pitch|Zapperment Composition Definition#trackselementspitch]])

Instead of denoting the control object with the sub-elements directly, we can
use a control object to switch between sub-element objects:

```
{
  ELEMENT_NAME: {
    "control": CONTROL_NAME,
    CONTROL_STATE_NAME: {
      SUB_ELEMENT_NAME: VALUE
    }
  }
}
```

- `CONTROL_NAME` can be the name of a [Rotary Knob](#rotary-knobs) or
  [Button](#buttons) control:

  - `"rotary1"`
  - `"rotary2"`
  - `"rotary3"`
  - `"rotary4"`
  - `"button1"`
  - `"button2"`
  - `"button3"`
  - `"button4"`

- `CONTROL_STATE` can be the name of the button's or rotary knob's state:

  - Rotary knobs: number value as string from `"0"` to `"127"`
  - Buttons: `"on"` / `"off"`

## Limitations

- You cannot use `min` and `max` for rotary knob controls
- You cannot nest number controls in object controls – if you use an object
  control, the sub-elements must be fixed values

<!-- prettier-ignore -->
💡 Example: [[Mood Button|Example Reason Controllable Mood]]

# Controlling Booleans

Buttons or rotary knobs can be used to control boolean values. A boolean value
in JSON means the value is either `true` or `false` (note that there are no
quotes around the values here).

There currently is only one part of the track definition that allows controlling
a boolean value: [tracks.playing](#tracksplaying).

A boolean value is used here because it would make no sense to use a number – a
track is either playing or not playing, it cannot be playing just a little.

While it is possible to control a boolean value with a rotary knob, it makes
more sense to use a button:

- Button on – value `true`
- Button off – value `false`

By convention, _playing_ is controlled by button 1. You _can_ assign another
button or rotary to _playing_, but it is not recommended.

<!-- prettier-ignore -->
For code examples, take a look at the example of
[[Synth Lead, Pad, Bass and Drums Playing Together|Example Reason Tracks Playing]] in Reason.

# Controlling Strings

Buttons or rotary knobs can be used to control string values. A string value in
JSON means a sequence of characters surrounded by double quotes.

<!-- prettier-ignore -->
There currently is only one part of the track definition that allows controlling
a string value: 
[[tracks.pitch|Zapperment Composition Definition#trackselementspitch]], to be more 
precise, its sub-elements _min_ and _max_.

You can only use the value objects notation for controlling strings, i.e. tell
Zapperment at which rotary knob position it can expect which string.

Using a rotary:

```json
{
  "control": "rotary1",
  "0": "C3",
  "127": "D3"
}
```

Using a button:

```json
{
  "control": "button2",
  "off": "C3",
  "on": "D3"
}
```

This reference guide explains how to define Zapperment compositions for the
Reason DAW.

A composition is a collection of tracks that are playing together.

The Zapperment composition definition explains to Zapperment what the tracks
that Reason is playing sound like and how Zapperment can take control of the
sound.

Composition definition is done through text files in
[JSON format](https://en.wikipedia.org/wiki/JSON) (JavaScript object notation).

To get an idea what the composition definition files and the accompanying Reason
files look like, take a look at the
[tracks](https://github.com/technology-ebay-de/zapperment/tree/master/tracks)
directory, which contains several examples.

# Table of Contents

<details><summary>show</summary>

- [Basic Structure](#basic-structure)
- [Reference](#reference)
  - [meta](#meta)
    - [title](#metatitle)
    - [description](#metadescription)
    - [artists](#metaartists)
      - [name](#metaartistsname)
      - [role](#metaartistsrole)
      - [url](#metaartistsurl)
    - [link](#metalink)
      - [text](#metalinktext)
      - [url](#metalinkurl)
    - [copyright](#metacopyright)
    - [license](#metalicense)
  - [tempo](#tempo)
  - [barsPerLoop](#barsperloop)
  - [beatsPerBar](#beatsperbar)
  - [daw](#daw)
  - [tracks](#tracks)
    - [meta](#tracksmeta)
      - [name](#tracksmetaname)
      - [description](#tracksmetadescription)
      - [color](#tracksmetacolor)
    - [trackNumber](#trackstracknumber)
    - [playing](#tracksplaying)
    - [elements](#trackselements)
      - [pitch](#trackselementspitch)
        - [min](#trackselementspitchmin)
        - [max](#trackselementspitchmax)
      - [volume](#trackselementsvolume)
      - [pan](#trackselementspan)
        - [left](#trackselementspanleft)
        - [right](#trackselementspanright)
      - [brightness](#trackselementsbrightness)
      - [decay](#trackselementsdecay)
      - [effects](#trackselementseffects)
        - [distortion](#trackselementseffectsdistortion)
        - [reverb](#trackselementseffectsreverb)
        - [echo](#trackselementseffectsecho)
        - [tremolo](#trackselementseffectstremolo)
        - [vibrato](#trackselementseffectsvibrato)
        - [chorus](#trackselementseffectschorus)
        - [unison](#trackselementseffectsunison)
        - [flanger](#trackselementseffectsflanger)
        - [phaser](#trackselementseffectsphaser)
        - [vocoder](#trackselementseffectsvocoder)
        - [gater](#trackselementseffectsgater)
        - [filter](#trackselementseffectsfilter)
        - [sidechain](#trackselementseffectssidechain)
        - [pitchshift](#trackselementseffectspitchshift)
        - [slap](#trackselementseffectsslap)
      - [timbre](#trackselementstimbre)
      - [sound](#trackselementssound)
      - [type](#trackselementstype)
      - [texture](#trackselementstexture)
      - [rhythm](#trackselementsrhythm)
      - [mood](#trackselementsmood)
- [Controlling Elements](#controlling-elements)
  - [Combinator Controls](#combinator-controls)
    - [Rotary Knobs](#rotary-knobs)
    - [Buttons](#buttons)
  - [Controlling Numbers](#controlling-numbers)
  - [Controlling Objects](#controlling-objects)
  - [Controlling Booleans](#controlling-booleans)
  - [Controlling Strings](#controlling-strings)
- [Addendum](#addendum)
  - [Value Scale from 0 to 127](#value-scale-from-0-to-127)
  - [Timbres](#timbres)
    - [Piano](#piano)
    - [Chromatic Percussion](#chromatic-percussion)
    - [Organ](#organ)
    - [Guitar](#guitar)
    - [Bass](#bass)
    - [Strings](#strings)
    - [Ensemble](#ensemble)
    - [Voice](#voice)
    - [Brass](#brass)
    - [Reed](#reed)
    - [Pipe](#pipe)
    - [Synth Lead](#synth-lead)
    - [Synth Pad](#synth-pad)
    - [Ethnic](#ethnic)
    - [Percussive](#percussive)
    - [Sound Effects](#sound-effects)
    - [Drums and Percussion](#drums-and-percussion)
  - [Note Names](#note-names)
  - [Colors](#colors)
- [Version History](#version-history)

</details>

# Basic Structure

The basic structure of a Zapperment composition definition looks like this:

    {
      "meta": { … },
      "tempo": …,
      "barsPerLoop": …,
      "beatsPerBar": …,
      "tracks": [
        {
          "meta": { … },
          "midi": { … },
          "playing": …,
          "elements": {
            "pitch": { … },
            "volume": …,
            "pan": { … },
            "brighness": …,
            "effects": { … },
            "timbre": { … },
            "texture": { … },
            "rhythm": { … },
            "mood": { … }
        }
      ]
    }

# Reference

Each of the parts of a Zapperment composition definition are explained in this
reference section.

## meta

The meta section of your Zapperment composition definition is used for general
information about your composition. It is irrelevant for Zapperment's music
mixing algorithms, but may be interesting for human readers of your
configuration, and may be displayed on the Zapperment website when the
composition is playing.

##### 💡 Example: Meta Definition for Patrick's “Hamburg in Autumn” composition

```json
{
  "meta": {
    "title": "Hamburg in Autumn",
    "description": "Moderate tempo chill-out track for concentrating at work",
    "artists": [
      {
        "name": "Patrick Hund",
        "role": "Producer",
        "url": "https://www.twitter.com/wiekatz"
      }
    ],
    "link": {
      "text": "Visit Zapperment!",
      "url": "http://zapperment.rocks/"
    },
    "copyright": "©2019 Patrick Hund",
    "license": "Creative Commons Attribution 4.0 International"
  }
}
```

##### ⚠️ Please Note

- **Meta information may be displayed publicly** – do not include any
  information you do not want to be shown on the Zapperment website or anywhere
  else. Do not include personal contact information anywhere (email address,
  phone number, etc.)
- **Do not include any HTML code** in any string you provide in the meta data or
  anywhere else. HTML code will not cause any formatting of the information on
  the Zapperment website.

### meta.title

The title of your composition.

- Type: string
- Required (no default)

### meta.description

Description of your composition, use 1-3 short sentences.

- Type: string or `null`
- Default: `null`

### meta.artists

Information about the artists that created this track.

- Type: array of objects or `null`
- Default: `null`

#### meta.artists.name

The name of the artist. Remember that this is public information, if the artist
wishes to remain anonymous, do not include them in the list of artists.

The name does not have to be a clear name, nick names or pseudonyms are fine.

- Type: string or `null`
- Required (no default)

#### meta.artists.role

The role of the artist, optional. Use this to describe what the artist
contributed to this composition, for example, what instrument they played.

- Type: string or `null`
- Default: `"Producer"`

#### meta.artists.url

URL of publicly accessible website for this artist, optional. Use this for
example for links to their SoundCloud page or Twitter profile.

- Type: string or `null`
- Default: `null`

### meta.link

Optional link for this composition. Use it to promote this or other music on
SoundCloud, Spotify, etc. Please be reasonable and don't spam. Don't link to
sexual or offensive content.

- Type: object or `null`
- Default: `null`

#### meta.link.url

URL of the link.

- Type: string
- Required (no default)

#### meta.link.text

Text of the link.

- Type: string
- Required (no default)

### meta.copyright

Copyright information, commonly comprised of the creation date and the copyright
owner's name.

- Type: string or `null`
- Default: `null`

### meta.license

Licensing information. Since Zapperment is an open source project, we strongly
recommend using a permissive, open license for your work, such as
[Creative Commons](https://creativecommons.org/).

User submissions of Zapperment compositions that are not published under the
Creative Commons license will be rejected.

- Type: string
- Default: `"Creative Commons Attribution 4.0 International"`

## tempo

The tempo at which this Zapperment composition is playing, measured in beats per
minute (BPM).

- Type: number (integer or floating point, 1–999)
- Default: `120`

## barsPerLoop

How many bars Zapperment will play before changing the scene (combination of
tracks and control settings). Most likely, you'll want to use multiples of 4 for
this, e.g. 4, 8, 16 or 32.

- Type: number (integer, 1-999)
- Default: `4`

## beatsPerBar

Number of beats per musical measure. In 99.99% of all cases, you'll want to use
the default 4, which defines common four-four time.

- Type: number (integer, 1-16)
- Default: `4`

## daw

Specify which DAW (digital audio workstation) software is playing the music.
Zapperment supports two DAWs, [Reason](https://www.reasonstudios.com/) and
[Ableton Live](https://www.ableton.com/live/).

- Type: string (either `"Reason"` or `"Ableton Live"`)
- Required (no default)

### ⚠️ Please Note

Ableton Live support is currently experimental. This documentation explains
composition definition for Reason, the settings for Live vary slightly, stay
tuned for a proper documentation of this.

## tracks

The tracks of a Zapperment composition are the musical entities that play
together to create a musical mix. You might have, for example, a track setup
like this:

| Channel | Description               |
| ------- | ------------------------- |
| 1       | Synthesizer lead (melody) |
| 2       | Synthesizer pad (chords)  |
| 3       | Bass                      |
| 4       | Drums                     |

At the most basic level, you can configure which tracks are playing, for
example: “Let's just have the bass and drums playing.”

In Reason, you should set up one
[Combinator](https://www.reasonstudios.com/en/reason/utilities/combinator)
device for each track, which can contain as many instruments, effects or players
as you like. The devices in the combinator can be connected to as many mixer
channels as you like. The mixer is irrelevant to Zapperment – control of
Zapperment over the tracks is exacted exclusively over the Combinators' controls
(rotary knobs and buttons)

In our basic example, the Reason rack would look like this:

[[/images/basic-zapperment-rack.png|Basic example]]

### tracks.meta

For each track, you can define a meta object that explains to human readers what
is going on in this track. Zapperment ignores this, think of it as a code
comment to help you and others understand your intent, how the tracks relate to
what can be heard and what is in the Reason file.

#### tracks.meta.name

The name of the track, e.g. `"Synthesizer lead (melody)"`,
`"Synthesizer pad (chords)"`, `"Bass"` or `"Drums"`.

- Type: string
- Required (no default)

#### tracks.meta.description

Additional description of the track, e.g.
`"Melody line, sound adjustable from synthesizer to natural (strings)"`

- Type: string or `null`
- Default: `null`

#### tracks.meta.color

The color that this track's mixer channels, rack devices and sequencer tracks
have been set to in Reason. You can use this to identify which track in the JSON
config relates to which parts in Reason quickly and visually.

- Type: string or `null` (use one of Reason's colors, see [Colors](#colors) in
  Addendum)
- Default: `null`

##### 💡 Tip

If you want to colorize not only the mixer channels of your Reason track, but
also the Combinators that play your Zapperment tracks,
[you can download custom Combinator skins for each color for free](https://drive.google.com/drive/folders/1ChWc36Ps6xFvFYi7-aiRpjEaogcAuGeC?fbclid=IwAR15kGwTB4Kb8-LDSpW1D4Ab2xstI9WFjaCSy1UcjPoqXgRcEFAq1slChPc).

### tracks.trackNumber

This part of the track configuration determines how Zapperment connects to
reason through MIDI.

- Type: number (integer 1 to 16)
- Required (no default)

The track number corresponds to the MIDI channel you have configured for the
track in the “Advanced MIDI Device” in the Reason rack.

[[/images/advanced-midi.png|Advanced MIDI Device]]

### tracks.playing

Determines whether or not a track is playing – if its sound output can be heard.

This is the most important way for Zapperment to control the mix of your Reason
composition, so in most cases, you want to make this controllable.

By convention, Combinator button 1 is used to turn _playing_ on and off.

- Type: boolean
- Default: `true`
- Controllable: yes – **recommended** (see
  [Controlling Booleans](#controlling-booleans))

| Value   | Description                                                |
| ------- | ---------------------------------------------------------- |
| `true`  | The track is playing, its sound output can be heard        |
| `false` | The track is not playing, its sound output cannot be heard |

##### 💡 Example: Synth Lead, Pad, Bass and Drums Playing Together

For our basic example, where only the bass and drums are playing, this would
mean the [playing](#tracksplaying) element is set like this:

| Channel | `tracks.playing` |
| ------- | ---------------- |
| 1       | `false`          |
| 2       | `false`          |
| 3       | `true`           |
| 4       | `true`           |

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

### tracks.elements

Each track definition contains an elements object, which you use to describe the
music the track is playing and determine how it can be changed through the
Combinator controls.

- Controllable: no (only the elements themselves are controllable, not the whole
  elements object)

#### tracks.elements.pitch

The pitch range of the music this track is playing, specified by `min` and
`max`.

To find out the best values for this element, look at the sequencer track that
is playing playing the track and find the highest and lowest notes.

If your track is playing something that does not have a musical pitch in the
traditional sense, just omit this element or set it to `null`.

This makes sense for track content like drums, percussion, sound effects or
noise.

- Type: object or `null`
- Default: `null`
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control the sub-elements `min` and `max` using strings (see
    [Controlling Strings](#controlling-strings))

##### 💡 Tip

This element is mainly used to describe to Zapperment what the track sounds
like, so in most cases, you won't have to make this a controllable element.

That being said, there are scenarios where it _does_ make sense, for example:

- You have a rotary knob that switches sequencer or arpeggiator patterns,
  changing the notes being played
- You have buttons that add additional voice being played, for example a piano
  track that plays the right hand only unless you activate the “left hand”
  button

##### tracks.elements.pitch.min

The lowest musical note this track is playing.

- Type: string – the note name plus octave, e.g. `"C#3"` – see
  [Note Names](#note-names) in the addendum below
- Default: `C-2`
- Controllable: yes (see [Controlling Strings](#controlling-strings))

##### tracks.elements.pitch.max

The highest musical note this track is playing.

- Type: string – the note name plus octave, e.g. `"C#3"` – see
  [Note Names](#note-names) in the addendum below
- Default: `G8`
- Controllable: yes (see [Controlling Strings](#controlling-strings))

#### tracks.elements.volume

The volume at which the track is playing. This will help Zapperment understand
if this track is very noticeable in the mix or if it is more of a background
type track.

It's a bit tricky to get the value for this right. Try to use your best
judgement, look at the volumes the track's devices have in the mixer and set
this in relation to the volume of the other tracks, as well as in relation to
the default volume of `95`, which would be a mixer fader at 75%.

- Type: number (integer, 0 to 127)
- Default: `95`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

#### tracks.elements.pan

Use this to describe or control the stereo panorama position of the track's
output.

If you omit this, as a default value, a position flat and square in the middle
will be set.

- Type: object
- Default: `{ "left": 64, "right": 64 }`
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control the sub-elements `left` and `right` using numbers (see
    [Controlling Numbers](#controlling-numbers))

##### ⚠️ Please Note

A bit counter-intuitively, the middle setting for pan (both stereo channels at
the same volume) is specified by value `64`, **not** by value `63`, as you may
think.

| Value | Pan | Description   |
| ----- | --- | ------------- |
| 0     | -64 | Extreme left  |
| 64    | 0   | Middle        |
| 127   | +63 | Extreme right |

##### tracks.elements.pan.left

The leftmost position in the stereo panorama that the signal from this track
occupies.

- Type: number (integer 0-127, must be lower than or equal to
  [tracks.elements.pan.right](#trackselementspanright))
- Default: `64`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.pan.right

The rightmost position in the stereo panorama that the signal from this track
occupies.

- Type: number (integer 0-127, must be higher than or equal to
  [tracks.elements.pan.left](#trackselementspanleft))
- Default: `64`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

#### tracks.elements.brightness

This element describes how dull or bright the track sounds. Technically, this
means how many overtones the sound has.

A classic example is a synthesizer's filter cutoff frequency: If the cutoff is
turned down, the sound is dull, when is turned up, it gets brighter.

It is recommended to always use this, be it as a fixed or controlled element. If
you omit it, Zapperment will assume that the sound is moderately bright.

- Type: number (integer 0-127)
- Default: `95`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### 💡 Example: Controlling a Synth Bass Filter Cutoff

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

#### tracks.elements.decay

If you have a rotary knob hooked up to a synthesizer's envelope decay, you can
define this effect as controlled element to have Zapperment play around with it.

The values between 0 and 127 are interpreted like this:

- `0` – the decay is very short, making for a staccato sound
- `63` – the decay is normal, unaffected
- `127` – the decay is very long

If you omit this, it will have no effect on the sound.

- Type: number (integer 0-127)
- Default: `63`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

#### tracks.elements.effects

Reason has many, many effects devices to spice up the sound. This element
describes which effects are used for the track to which extend and allows you to
tell Zapperment to take control of effect settings.

If you omit this, Zapperment will assume that the track's sound is absolutely
clean and dry.

- Type: object
- Default: `{}` (empty object)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any specific effect using numbers (see
    [Controlling Numbers](#controlling-numbers))

You can configure as many of the effects listed below at the same time, just
like you can slap as many effects devices on a sound source in the Reason rack.
For each device, you define a numerical value that describes how much of the
effect is applied, or define a control that lets Zapperment decide for itself.

##### tracks.elements.effects.distortion

[[/images/scream4.jpg|Scream 4]]

This defines how distorted the sound is. Typical Reason rack devices for
distortion are
[Scream 4](https://www.reasonstudios.com/en/reason/effects/scream-4) and
[Pulveriser Demolition](https://www.reasonstudios.com/en/reason/effects/pulveriser).

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.reverb

[[/images/rv7000.jpg|RV7000 MkII]]

Defines how much reverb is applied to the track's sound. Typical Reason rack
device: [RV7000 MkII](https://www.reasonstudios.com/en/reason/effects/rv7000).

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.echo

[[/images/the-echo.jpg|The Echo]]

Defines how much echo is applied to the track's sound, also known as delay.
Typical Reason rack devices:
[The Echo](https://www.reasonstudios.com/en/reason/effects/the-echo) or
[RV7000 MkII](https://www.reasonstudios.com/en/reason/effects/rv7000)

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.tremolo

[[/images/pulveriser.jpg|Pulveriser Demolition]]

Defines how much tremolo is applied to the track's sound. Tremolos are cyclic
variations of the sound's volume. Typical Reason rack device:
[Pulveriser Demolition](https://www.reasonstudios.com/en/reason/effects/pulveriser)
(using the “Tremor” section). The effect may also be created by a synthesizer's
LFO.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.vibrato

[[/images/pulsar.jpg|Pulsar]]

Defines how much vibrato is applied to the track's sound. Vibratos are cyclic
variations of the sound's pitch. Typically, this effect is created by a
synthesizer's LFO, or an external LFO like the
[Pulsar Dual LFO](https://www.reasonstudios.com/en/reason/utilities/pulsar)
affecting a device's pitch.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.chorus

[[/images/quartet.jpg|Quartet Chorus Ensemble]]

Defines how much chorus is applied to the track's sound. Chorus effects add
warmth and depth to the sound. Some synthesizers in Reason like
[Thor](https://www.reasonstudios.com/en/reason/instruments/thor) have a chorus
built in. Besides the basic CF-101 device, Reason 11 and later comes with the
[Quartet Chorus Ensemble](https://www.reasonstudios.com/en/reason/effects/quartet)
that can be used for chorus.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.unison

[[/images/europa.png|Europa]]

Defines how much unison is applied to the track's sound. Unison fattens up the
sound by duplicating voices with detune. Besides the basic UN-16 device, the
[Europa](https://www.reasonstudios.com/en/reason/instruments/europa) synthesizer
has a powerful unison section.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.flanger

[[/images/sweeper-flanger.png|Sweeper Modulation Effect]]

Defines how much flanging is applied to the track's sound. Flangers add an
additional voice to the signal which is delayed by a small and gradually
changing period. Besides the basic CF-101 device, in Reason 11 and later, the
[Sweeper Modulation Effect](https://www.reasonstudios.com/en/reason/effects/sweeper)
can be used for flanging.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.phaser

[[/images/sweeper.jpg|Sweeper Modulation Effect]]

Defines how much phaser is applied to the track's sound. Phasers add a series of
peaks and troughs to the signal's frequency spectrum that are modulated over
time. Besides the basic PH-90 device, in Reason 11 and later, the
[Sweeper Modulation Effect](https://www.reasonstudios.com/en/reason/effects/sweeper)
can be used for phasing.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.vocoder

[[/images/bv512.jpg|BV512]]

Defines how much vocoder is applied to the track's sound. Vocoders allow to
change the sound texture and pitch to be changed independently, creating “robot
voice” kinds of effects. This is typically done with the
[BV512](https://www.reasonstudios.com/en/reason/effects/bv-512) rack device in
Reason.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.gater

[[/images/alligator.jpg|Alligator Filter Gate]]

Defines how much gating is applied to the track's sound. Gating is a technique
where modulation of frequency and/or volume is applied rhythmically. It is
popular in genres like trance and typically done with the
[Alligator Filter Gate](https://www.reasonstudios.com/en/reason/effects/alligator)
in the Reason rack.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.filter

Defines how much filtering is applied to the track's sound. For the sake of
Zapperment configuration, by filtering, we mean filters effects that change the
sound over time, like a sweeping effect. If filters are applied rhythmically
rather than changing more slowly, use
[tracks.elements.effects.gater](#trackselementseffectsgater) instead. We don't
distinguish between low-pass, high-pass, band-pass or notch here – if it is
sweeping, it's a filter effect.

Besides the basic ECF-42, filter effects can be done with pretty much any
synthesizer in the Reason rack.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.sidechain

[[/images/m-compressor.jpg|MClass Compressor]]

Defines how much sidechaining is applied to the track's sound. Sidechain
compression means the dynamics of one signal is feed into a compressor to
control the dynamics of another, producing “pumping” effects. Typical devices
for this are the
[MClass Compressor](https://www.reasonstudios.com/en/reason/effects/m-compressor)
or the
[Master Bus Compressor](https://www.reasonstudios.com/en/reason/effects/master-bus-compressor)
that was added in Reason 11.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.pitchshift

[[/images/neptune.jpg|Neptune Pitch Adjuster]]

Defines how much pitch shifting is applied to the track's signal. Typically used
for vocals. Pitch shifters can sound natural to create additional voices for
making a choir out of a solo voice or make up for a singer's lacking talent.
They can also sound extreme to create the kind of robot voice that is popular in
genres like trap.

In the Reason rack, this is typically done with the
[Neptune Pitch Adjuster](https://www.reasonstudios.com/en/reason/effects/neptune)
or the
[Polar Dual Pitch Shifter](https://www.reasonstudios.com/en/reason/rack-extensions/polar)
added in Reason 11.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

##### tracks.elements.effects.slap

This is a special effect that makes the sound weird, time-stretched, stuttering.

To get a sense of if, listen to the factory patch “Slap the Drums” of the
Pulveriser.

- Type: number (integer 0-127)
- Default: `0`
- Controllable: yes (see [Controlling Numbers](#controlling-numbers))

#### tracks.elements.timbre

The _timbre_ element describes to Zapperment what the track sounds like by using
the names of well-known musical instruments. Select from one of the
[pre-defined timbres](#timbres) to approximate the sound.

Of course, many times you will find that your sound is so unique that it doesn't
properly match any of the available timbres. In this case, just try to come up
with something as close as possible using what's available.

You can mix any number of timbres you like to describe the track sound.

The _timbre_ element is a JSON object with keys that correspond to the keys in
the [timbre tables](#timbres) in the Addendum and values that rate how much this
track sounds like this timbre on a scale from 0-127.

- Type: object
- Required (no default)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any specific timbre using numbers (see
    [Controlling Numbers](#controlling-numbers))

##### 💡 Examples for Fixed Timbres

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

##### 💡 Example: Making the Timbre Controllable

Any of the timbres can be defined as controllable. For example, you might create
a brass ensemble Combinator with three
[NN-19](https://www.reasonstudios.com/en/reason/instruments/nn-19) samplers that
play saxophone, trumpet and trombone:

[[/images/timbre-mix-example.png|Timbre mixing combinator]]

The JSON code would look like this:

```json
{
  "timbre": {
    "sopranoSax": {
      "control": "rotary1",
      "min": 0,
      "max": 127
    },
    "trombone": {
      "control": "rotary2",
      "min": 0,
      "max": 127
    },
    "trumpet": {
      "control": "rotary3",
      "min": 0,
      "max": 127
    }
  }
}
```

Now Zapperment can take control and find out which combination of saxophone,
trombone and trumpet the audience likes best!

#### tracks.elements.sound

The type element is used to describe what basic type of sound the track is
playing. There are only three sound types:

| Name       | Key            |
| ---------- | -------------- |
| Acoustic   | `"acoustic"`   |
| Electric   | `"electric"`   |
| Electronic | `"electronic"` |

- Use _acoustic_ for natural instruments, e.g. piano, strings, vocals; if you
  use a sampler to emulate an acoustic sound, e.g. a violin or acoustic guitar,
  that is considered acoustic, too, even though in the more narrow sense, any
  sound coming from a sampler is, of course, actually electronic
- Use _electric_ for electrically amplified instruments, e.g. electric guitar,
  bass or e-piano
- Use _electronic_ for synthesizers and synthetic drum and percussion sounds, as
  well as sampled natural sounds that are highly processed and not intended to
  sound like an electric or acoustic instrument

Similar to the [tracks.elements.timbre](#trackselementstimbre) element, the
_sound_ element is a JSON object with keys that correspond to the keys in the
table above and values that rate how much this track's sound type corresponds to
the type on a scale from 0-127.

- Type: object
- Required (no default)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any sub-element using numbers (see
    [Controlling Numbers](#controlling-numbers))

##### 💡 Example: Controlling the Sound Type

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

#### tracks.elements.type

Use _type_ to describe the type of musical and rhythmic pattern the track is
playing. It becomes clearer when you look at the available types below.

| Name       | Key            |
| ---------- | -------------- |
| Melody     | `"melody"`     |
| Solo       | `"solo"`       |
| Chords     | `"chords"`     |
| Arpeggio   | `"arpeggio"`   |
| Bassline   | `"bassline"`   |
| Hook       | `"hook"`       |
| Riff       | `"riff"`       |
| Ramp Up    | `"rampUp"`     |
| Ramp Down  | `"rampDown"`   |
| Fill       | `"fill"`       |
| Hit        | `"hit"`        |
| Break      | `"break"`      |
| Beat       | `"beat"`       |
| Percussion | `"percussion"` |

- Use _melody_ for a track that is playing a “linear succession of musical tones
  that the listener perceives as a single entity” (see
  [Wikipedia](https://en.wikipedia.org/wiki/Melody))
- Use _solo_ for a track where a single instrument is playing in a free,
  improvised way (see [Wikipedia](<https://en.wikipedia.org/wiki/Solo_(music)>))
- Use _chords_ for a track where an instrument is playing multiple notes
  together to form chords, typically a synthesizer pad or a piano (see
  [Wikipedia](<https://en.wikipedia.org/wiki/Chord_(music)>))
- Use _arpeggio_ for a track where an instrument is playing chords that are
  broken into a sequence of notes, rising or ascending, repeating cyclically
  (see [Wikipedia](https://en.wikipedia.org/wiki/Arpeggio))
- Use _bassline_ for a track where a monophonic instrument is playing notes in a
  lower register (see [Wikipedia](https://en.wikipedia.org/wiki/Bassline))
- Use _hook_ for a track that is playing a short, catchy musical phrase (see
  [Wikipedia](<https://en.wikipedia.org/wiki/Hook_(music)>))
- Use _riff_ for a track that is playing “a brief, relaxed phrase” (see
  [Wikipedia](https://en.wikipedia.org/wiki/Ostinato#Riff))
- Use _rampUp_ if the intensity of the track is increasing throughout the length
  of the loop, e.g. a synthesizer's filter that is slowly opening
- Use _rampDown_ if the intensity of the track is decreasing throughout the
  length of the loop, e.g. a synthesizer's filter that is slowly closing
- Use _fill_ for a track that is playing a short musical, percussive phrase or
  sound effect at the end of the loop intended to lead over to the next loop
  iteration (see [Wikipedia](<https://en.wikipedia.org/wiki/Fill_(music)>))
- Use _hit_ for a track that is playing a percussive sound, sound effect or
  musical phrase at the beginning of the loop intended to mark its beginning
- Use _break_ for a track that is playing nothing or very little – use this for
  example if you have a track that gives Zapperment control over various drum
  patterns (see [Wikipedia](<https://en.wikipedia.org/wiki/Break_(music)>))
- Use _beat_ for a track that is playing a steady drum pattern, typically with a
  bass drum and a snare drum (see
  [Wikipedia](https://en.wikipedia.org/wiki/Drum_beat))
- Use _percussion_ for a track that is playing a percussion or drum pattern that
  does not fall into the _beat_ category – this could be something like a
  tambourine or congas

Similar to the [tracks.elements.timbre](#trackselementstimbre) element, the
_type_ element is a JSON object with keys that correspond to the keys in the
table above and values that rate how much this track corresponds to the type on
a scale from 0-127.

- Type: object
- Required (no default)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any sub-element using numbers (see
    [Controlling Numbers](#controlling-numbers))

##### 💡 Basic Example: Synthesizer Pad

For a Zapperment track that plays a chord progression with a synthesizer pad
sound, without any controls, the JSON code looks like this:

```json
{
  "type": {
    "chords": 127
  }
}
```

##### 💡 Advanced Example: Controlling Drum Patterns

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

#### tracks.elements.texture

The _texture_ element describes how melodic and harmonic materials are combined
in the track (see [Wikipedia](<https://en.wikipedia.org/wiki/Texture_(music)>)).
While music theory describes a lot more kinds of textures, for the sake of
describing our music to Zapperment, we'll just use these two basic ones:

| Name       | Key            |
| ---------- | -------------- |
| Monophonic | `"monophonic"` |
| Polyphonic | `"polyphonic"` |

- Use _monophonic_ for tracks that play single melodic line, only one note at a
  time
- Use _polyphonic_ for tracks that play single melodic line, only one note at a
  time

Similar to the [tracks.elements.timbre](#trackselementstimbre) element, the
_texture_ element is a JSON object with keys that correspond to the keys in the
table above and values that rate how much this track corresponds to the texture
on a scale from 0-127.

Use value `null` or omit entirely for tracks that play drums, percussion, noise
or sound effects.

- Type: object
- Default: `"null"`
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any sub-element using numbers (see
    [Controlling Numbers](#controlling-numbers))

#### tracks.elements.rhythm

The _rhythm_ element describes the kind of rhythm this track is playing.

| Name       | Key            |
| ---------- | -------------- |
| Groovy     | `"groovy"`     |
| Shuffled   | `"shuffled"`   |
| Syncopated | `"syncopated"` |
| Straight   | `"straight"`   |

- Use _groovy_ for tracks that play a rhythm where the notes are not exactly
  aligned to a grid of sixteenth notes, but intentionally a bit “off”, to create
  a human feel, together with slight velocity variations; this is typically done
  with Reason's (see
  [Wikipedia](<https://en.wikipedia.org/wiki/Groove_(music)>))
  [ReGroove Mixer](https://www.reasonstudios.com/en/reason/recording/regroove),
  or a musician played a groovy piece of music or drum pattern live, without
  quantization applied
- Use _shuffled_ for tracks where more or less shuffle is applied to the
  sixteenth notes from a sequencer or drum machine; this is similar to groove,
  but more mechanical and less humanized; most sequencers or drum machines have
  a shuffle setting
  ([PolyStep Sequencer](https://www.reasonstudios.com/en/reason/players/polystep-sequencer),
  [Drum Sequencer](https://www.reasonstudios.com/en/reason/players/drum-sequencer),
  [Matrix](https://www.reasonstudios.com/en/reason/recording/matrix),
  [ReDrum](https://www.reasonstudios.com/en/reason/instruments/redrum))
- Use _syncopated_ for tracks where the rhythm is off-beat, mostly playing on
  non-accentuated notes (see
  [Wikipedia](https://en.wikipedia.org/wiki/Syncopation))
- Use _straight_ for tracks where the rhythm is _not_ groovy, syncopated or
  shuffled, i.e. notes are strictly quantized and mostly on the beat

Similar to the [tracks.elements.timbre](#trackselementstimbre) element, the
_rhythm_ element is a JSON object with keys that correspond to the keys in the
table above and values that rate how much this track corresponds to the rhythm
on a scale from 0-127.

- Type: object
- Required (no default)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any sub-element using numbers (see
    [Controlling Numbers](#controlling-numbers))

#### tracks.elements.mood

The _mood_ element describes the mood, atmosphere, feeling that the sound played
by a track creates. This is the most unscientific, subjective element, but
possibly also the most powerful, if the producers of Zapperment tracks get it
right.

| Value        | Key              |
| ------------ | ---------------- |
| Aggressive   | `"aggressive"`   |
| Agitated     | `"agitated"`     |
| Boring       | `"boring"`       |
| Bright       | `"bright"`       |
| Brutal       | `"brutal"`       |
| Busy         | `"busy"`         |
| Cheesy       | `"cheesy"`       |
| Cheerful     | `"cheerful"`     |
| Confusing    | `"confusing"`    |
| Cool         | `"cool"`         |
| Cute         | `"cute"`         |
| Dark         | `"dark"`         |
| Depressing   | `"depressing"`   |
| Dramatic     | `"dramatic"`     |
| Energizing   | `"energizing"`   |
| Erotic       | `"erotic"`       |
| Euphoric     | `"euphoric"`     |
| Exciting     | `"exciting"`     |
| Exotic       | `"exotic"`       |
| Funky        | `"funky"`        |
| Funny        | `"funny"`        |
| Gloomy       | `"gloomy"`       |
| Happy        | `"happy"`        |
| Heavy        | `"heavy"`        |
| Hypnotic     | `"hypnotic"`     |
| Light        | `"light"`        |
| Lively       | `"lively"`       |
| Meditative   | `"meditative"`   |
| Melancholic  | `"melancholic"`  |
| Melodramatic | `"melodramatic"` |
| Mysterious   | `"mysterious"`   |
| Peaceful     | `"peaceful"`     |
| Psychedelic  | `"psychedelic"`  |
| Quirky       | `"quirky"`       |
| Relaxed      | `"relaxed"`      |
| Sad          | `"sad"`          |
| Scary        | `"scary"`        |
| Sentimental  | `"sentimental"`  |
| Serene       | `"serene"`       |
| Stressful    | `"stressful"`    |
| Sweet        | `"sweet"`        |

Similar to the [tracks.elements.timbre](#trackselementstimbre) element, the
_rhythm_ element is a JSON object with keys that correspond to the keys in the
table above and values that rate how much this track corresponds to the rhythm
on a scale from 0-127.

- Type: object
- Required (no default)
- Controllable: yes
  - Control the whole element using an object (see
    [Controlling Objects](#controlling-objects))
  - Control any sub-element using numbers (see
    [Controlling Numbers](#controlling-numbers))

##### 💡 Example: Mixed Moods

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

# Controlling Elements

For each track of your composition, you can define how Zapperment can take
control of the music. This means Zapperment will be able to manipulate what the
audience hears by turning the track's Combinator knobs and buttons.

A combined set of these control settings is called a scene. Zapperment will come
up with a new scene with every loop iteration. It uses artificial intelligence
to come up with scenes it “thinks” will get a positive response from the
audience, based from what it learned before. Every time a listener clicks the
“boo” or “applause” button on the Zapperment website, Zapperment learns a bit
more about what people like to hear and what they don't.

Throughout the [reference section](#reference) above, there are already some
examples how you can let Zapperment take control of the music:

- Using
  [tracks.playing](#-example-synth-lead-pad-bass-and-drums-playing-together) to
  turn tracks on and off – the most important control
- Using
  [tracks.elements.brightness](#-example-controlling-a-synth-bass-filter-cutoff)
  to make the sound duller or brighter
- Using [tracks.elements.timbre](#-example-making-the-timbre-controllable) to
  change the timbre of the track
- Using [tracks.elements.sound](#-example-controlling-the-sound-type) to control
  the sound type
- Using [tracks.elements.type](#-advanced-example-controlling-drum-patterns) to
  control drum or sequencer patterns

Throughout the [reference section](#reference), you can see if something can be
defined as controllable or not. Most track elements, as well as _playing_, are
controllable.

This section explains how to define controls in a more formal way than in the
examples above.

There are three different types of values that you can define as controllable:

- Boolean – on/off switches with two possible values: `true` or `false`
- Numbers – all controllable numbers are integers ranging from 0 to 127
- Objects – JSON structures that contain one or more properties, which in turn
  have one value each

## Combinator Controls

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

### Rotary Knobs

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

💡 See
[Example: Controlling a Synth Bass Filter Cutoff](#-example-controlling-a-synth-bass-filter-cutoff)

#### Using Value Objects Instead of Numbers for Rotary Knobs

In some cases, you may have configured a Combinator rotary knob to change
something drastically from one value to another, in a non-linear way.

A typical case of this is assigning a rotary to the pattern selection of a
sequencer. Depending on the position of the rotary, a different pattern is
playing, which may result in different settings for
[pitch](#trackselementspitch), [type](#trackselementstype),
[texture](#trackselementsrhythm) or [mood](#trackselementsmood).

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

💡 See
[Advanced Example: Controlling Drum Patterns](#-advanced-example-controlling-drum-patterns)

##### 💡 Tip

A great rack extension you can use to fully utilize the power of this feature is
the
[CV Mutant Signal Shaper](https://www.reasonstudios.com/shop/rack-extension/cv-mutant/).
This highly recommended devices lets you create tracks with rotary knobs with
entirely different settings for any number of synth parameters across the range
from 0 to 127.

### Buttons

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

## Controlling Numbers

Numbers are the most common types of values used to give Zapperment control over
the track elements. When we talk of numbers in this documentation, we always
talk about integers from 0 to 127. See [Value Scale](#value-scale-from-0-to-127)
in the addendum for an explanation (“Huh? Why not 0-100?”) and a reference
table.

Defining controllable number elements is done by replacing the fixed number
value with an object.

There are two ways of defining this object:

### Controlling Numbers with Min and Max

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

### Controlling Numbers with Value Objects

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

## Controlling Objects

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

  - [pitch](#trackselementspitch)
  - [pan](#trackselementspan)
  - [effects](#trackselementseffects)
  - [timbre](#trackselementstimbre)
  - [sound](#trackselementssound)
  - [type](#trackselementstype)
  - [texture](#trackselementstexture)
  - [rhythm](#trackselementsrhythm)
  - [mood](#trackselementsmood)

- `SUB_ELEMENT_NAME` can be any sub-element of the track elements listed above

- `VALUE` is an integer from 0 to 127 (or a note name string for
  [pitch](#trackselementspitch))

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

### Limitations

- You cannot use `min` and `max` for rotary knob controls
- You cannot nest number controls in object controls – if you use an object
  control, the sub-elements must be fixed values

##### 💡 Example: Mood Button

After this formal definition, let's take, for example the
[mood](#trackselementsmood) element, to see how this is used in the real world.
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

In the section [Controlling Numbers](#controlling-numbers), we've seen that we
can replace most number values with control objects to specify how Zapperment
can take control and make variations of the value.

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

## Controlling Booleans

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

For code examples, take a look at the Reference section,
[Example: Synth Lead, Pad, Bass and Drums Playing Together](#-example-synth-lead-pad-bass-and-drums-playing-together)

## Controlling Strings

Buttons or rotary knobs can be used to control string values. A string value in
JSON means a sequence of characters surrounded by double quotes.

There currently is only one part of the track definition that allows controlling
a string value: [tracks.pitch](#trackselementspitch), to be more precise, its
sub-elements _min_ and _max_.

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

# Addendum

## Value Scale from 0 to 127

Most numerical values used for Zapperment composition definitions are integers
from 0 to 127. This has historical reasons: the MIDI standard uses 7 bits for
transmitting controller data, which allows for 128 distinct values. To continue
the tradition and to make controlling Reason with MIDI easier, most instrument
settings in Reason use this number range, as well, including the Combinator's
rotary knobs. If you crank a Combinator rotary all the way up and hover the
mouse over it, it will show you that the knob is set to value 127.

The downside of this is that sometimes you have to ponder: “Hm, if I set this
knob to 75%, what value would that be? Umm... 128 divided by four, multiplied by
three, minus one…“

To spare you too much calculating in your head, here's a handy table:

| Rotary                                        | Value | Percentage | Fraction | Musical | Mixer Fader          | Mixer Pan      |
| --------------------------------------------- | ----- | ---------- | -------- | ------- | -------------------- | -------------- |
| [[/images/rotary0.png\|Rotary knob at 0]]     | `0`   | 0%         |          |         | -∞ dB                | -100           |
|                                               | `7`   | 6.25%      |          |         | -62.52 dB            | -89            |
| [[/images/rotary15.png\|Rotary knob at 15]]   | `15`  | 12.5%      | ⅛        | ppp     | -47.63 dB            | -77            |
|                                               | `23`  | 18.75%     |          |         | -36.48 dB            | -64            |
| [[/images/rotary31.png\|Rotary knob at 31]]   | `31`  | 25%        | ¼        | pp      | -28.70 dB            | -52            |
|                                               | `39`  | 31.25%     |          |         | -22.71 dB            | -39            |
| [[/images/rotary47.png\|Rotary knob at 47]]   | `47`  | 37.5%      | ⅜        | p       | -17.85 dB            | -27            |
|                                               | `55`  | 43.75%     |          |         | -13.75 dB            | -14            |
| [[/images/rotary63.png\|Rotary knob at 63]]   | `63`  | 50%        | ½        | mp      | -10.21 dB            | -2<sup>2</sup> |
|                                               | `71`  | 56.25%     |          |         | -7.10 dB             | +11            |
| [[/images/rotary79.png\|Rotary knob at 79]]   | `79`  | 62.5%      | ⅝        | mf      | -4.31dB              | +24            |
|                                               | `87`  | 68.75%     |          |         | -1.80 dB             | +37            |
| [[/images/rotary95.png\|Rotary knob at 95]]   | `95`  | 75%        | ¾        | f       | +0.49 dB<sup>1</sup> | +49            |
|                                               | `103` | 81.25%     |          |         | +2.60 dB             | +62            |
| [[/images/rotary111.png\|Rotary knob at 111]] | `111` | 87.5%      | ⅞        | ff      | +4.55 dB             | +75            |
|                                               | `119` | 93.75%     |          |         | +6.36 dB             | +87            |
| [[/images/rotary127.png\|Rotary knob at 127]] | `127` | 100%       |          | fff     | +8.06 dB             | +100           |

<sup>1</sup>The reason mixer's fader is at 0 between value `92` and `93`

<sup>2</sup>The reason mixer's pan potentiometer is at 0 at value `64`

## Timbres

For setting the [tracks.elements.timbre](#trackselementstimbre) element of
tracks in the Zapperment configuration, use the values in the list below. These
are based on the instruments of the
[General MIDI standard](https://en.wikipedia.org/wiki/General_MIDI), with some
changes and additions.

### Piano

| Name                   | Key                      |
| ---------------------- | ------------------------ |
| Acoustic Piano         | `"acousticPiano"`        |
| Electric Piano         | `"electricPiano"`        |
| Digital Electric Piano | `"digitalElectricPiano"` |
| Harpsichord            | `"harpsichord"`          |
| Clavinet               | `"clavinet"`             |

### Chromatic Percussion

| Name          | Key              |
| ------------- | ---------------- |
| Celesta       | `"celesta"`      |
| Glockenspiel  | `"glockenspiel"` |
| Music Box     | `"musicBox"`     |
| Vibraphone    | `"vibraphone"`   |
| Marimba       | `"marimba"`      |
| Xylophone     | `"xylophone"`    |
| Tubular Bells | `"tubularBells"` |
| Dulcimer      | `"dulcimer"`     |

### Organ

| Name            | Key                |
| --------------- | ------------------ |
| Rock Organ      | `"rockOrgan"`      |
| Church Organ    | `"churchOrgan"`    |
| Accordion       | `"accordion"`      |
| Harmonica       | `"harmonica"`      |
| Tango Accordion | `"tangoAccordion"` |

### Guitar

| Name                  | Key                     |
| --------------------- | ----------------------- |
| Nylon Acoustic Guitar | `"nylonAcousticGuitar"` |
| Steel Acoustic Guitar | `"steelAcousticGuitar"` |
| Clean Electric Guitar | `"cleanElectricGuitar"` |
| Muted Electric Guitar | `"mutedElectricGuitar"` |
| Overdriven Guitar     | `"overdrivenGuitar"`    |
| Guitar Harmonics      | `"guitarHarmonics"`     |
| Guitar Fret Noise     | `"guitarFretNoise"`     |

### Bass

| Name                   | Key                      |
| ---------------------- | ------------------------ |
| Acoustic Bass          | `"acousticBass"`         |
| Fingered Electric Bass | `"fingeredElectricBass"` |
| Picked Electric Bass   | `"pickedElectricBass"`   |
| Fretless Bass          | `"fretlessBass"`         |
| Slap Bass              | `"slapBass"`             |
| Bass Fret Noise        | `"bassFretNoise"`        |
| Analogue Synth Bass    | `"analogueSynthBass"`    |
| Digital Synth Bass     | `"digitalSynthBass"`     |

### Strings

| Name              | Key                  |
| ----------------- | -------------------- |
| Violin            | `"violin"`           |
| Viola             | `"viola"`            |
| Cello             | `"cello"`            |
| Contrabass        | `"contrabass"`       |
| Tremolo Strings   | `"tremoloStrings"`   |
| Pizzicato Strings | `"pizzicatoStrings"` |
| Orchestral Harp   | `"orchestralHarp"`   |
| Timpani           | `"timpani"`          |

### Ensemble

| Name            | Key                |
| --------------- | ------------------ |
| String Ensemble | `"stringEnsemble"` |
| Synth Strings   | `"synthStrings"`   |
| Synth Choir     | `"synthChoir"`     |
| Orchestra Hit   | `"orchestraHit"`   |

### Voice

| Name                | Key                 |
| ------------------- | ------------------- |
| Female Solo Voice   | `"femaleSoloVoice"` |
| Male Solo Voice     | `"maleSoloVoice"`   |
| Child Solo Voice    | `"childSoloVoice"`  |
| Falsetto Solo Voice | `"falsettoVoice"`   |
| Women's Choir       | "`womensChoir`"     |
| Men's Choir         | "`mensChoir`"       |
| Mixed Choir         | "`mixedChoir`"      |
| Children's Choir    | "`childrensChoir`"  |

### Brass

| Name          | Key              |
| ------------- | ---------------- |
| Trumpet       | `"trumpet"`      |
| Trombone      | `"trombone"`     |
| Tuba          | `"tuba"`         |
| Muted Trumpet | `"mutedTrumpet"` |
| French Horn   | `"frenchHorn"`   |
| Brass Section | `"brassSection"` |
| Synth Brass   | `"synthBrass"`   |

### Reed

| Name         | Key             |
| ------------ | --------------- |
| Soprano Sax  | `"sopranoSax"`  |
| Alto Sax     | `"altoSax"`     |
| Tenor Sax    | `"tenorSax"`    |
| Baritone Sax | `"baritoneSax"` |
| Oboe         | `"oboe"`        |
| English Horn | `"englishHorn"` |
| Bassoon      | `"bassoon"`     |
| Clarinet     | `"clarinet"`    |

### Pipe

| Name         | Key             |
| ------------ | --------------- |
| Piccolo      | `"piccolo"`     |
| Flute        | `"flute"`       |
| Recorder     | `"recorder"`    |
| Pan Flute    | `"panFlute"`    |
| Blown Bottle | `"blownBottle"` |
| Shakuhachi   | `"shakuhachi"`  |
| Whistle      | `"whistle"`     |
| Ocarina      | `"ocarina"`     |

### Synth Lead

| Name          | Key              |
| ------------- | ---------------- |
| Square Lead   | `"squareLead"`   |
| Sawtooth Lead | `"sawtoothLead"` |
| Calliope Lead | `"calliopeLead"` |
| Chiff Lead    | `"chiffLead"`    |
| Charang Lead  | `"charangLead"`  |
| Voice Lead    | `"voiceLead"`    |
| Fifth Lead    | `"fifthLead"`    |

### Synth Pad

| Name          | Key              |
| ------------- | ---------------- |
| New Age Pad   | `"newAgePad"`    |
| Warm Pad      | `"warmPad"`      |
| Polysynth Pad | `"polysynthPad"` |
| Choir Pad     | `"choirPad"`     |
| Bowed Pad     | `"bowedPad"`     |
| Metallic Pad  | `"metallicPad"`  |
| Halo Pad      | `"haloPad"`      |
| Sweep Pad     | `"sweepPad"`     |

### Ethnic

| Name     | Key          |
| -------- | ------------ |
| Sitar    | `"sitar"`    |
| Banjo    | `"banjo"`    |
| Shamisen | `"shamisen"` |
| Koto     | `"koto"`     |
| Kalimba  | `"kalimba"`  |
| Bagpipe  | `"bagpipe"`  |
| Fiddle   | `"fiddle"`   |
| Shanai   | `"shanai"`   |

### Percussive

| Name           | Key               |
| -------------- | ----------------- |
| Tinkle Bell    | `"tinkleBell"`    |
| Steel Drums    | `"steelDrums"`    |
| Woodblock      | `"woodblock"`     |
| Taiko Drum     | `"taikoDrum"`     |
| Melodic Tom    | `"melodicTom"`    |
| Synth Drum     | `"synthDrum"`     |
| Reverse Cymbal | `"reverseCymbal"` |

### Sound Effects

| Name                 | Key                    |
| -------------------- | ---------------------- |
| Voice Sample         | `"voiceSample"`        |
| Synth Sound Effect   | `"synthSoundEffect"`   |
| Natural Sound Effect | `"naturalSoundEffect"` |
| Noise                | `"noise"`              |

### Drums and Percussion

| Name          | Key              |
| ------------- | ---------------- |
| Bass Drum     | `"bassDrum"`     |
| Rimshot       | `"rimshot"`      |
| Snare Drum    | `"snareDrum"`    |
| Hand Clap     | `"handClap"`     |
| Tom-tom       | `"tomTom"`       |
| Closed Hi-Hat | `"closedHiHat"`  |
| Open Hi-Hat   | `"openHiHat"`    |
| Crash Cymbal  | `"crashCymbal"`  |
| Ride Cymbal   | `"rideCymbal"`   |
| Ride Bell     | `"rideBell"`     |
| Splash Cymbal | `"splashCymbal"` |
| Tambourine    | `"tambourine"`   |
| Cowbell       | `"cowbell"`      |
| Vibra Slap    | `"vibraSlap"`    |
| Bongo         | `"bongo"`        |
| Conga         | `"conga"`        |
| Timbale       | `"timbale"`      |
| Agogô         | `"agogo"`        |
| Cabasa        | `"cabasa"`       |
| Maracas       | `"maracas"`      |
| Güiro         | `"guiro"`        |
| Claves        | `"claves"`       |
| Wood Block    | `"woodBlock"`    |
| Cuíca         | `"cuica"`        |
| Triangle      | `"triangle"`     |
| Snap          | `"snap"`         |
| Click         | `"click"`        |
| Breakbeat     | `"breakbeat"`    |

## Note Names

For defining the [pitch element](#trackselementspitch) of a track, use the
musical note from C to B, combined with the octave from -2 to 8. This
corresponds to the MIDI standard.

| Value    | Description  |
| -------- | ------------ |
| `"C-2"`  | MIDI note 0  |
| `"C#-2"` | MIDI note 1  |
| `"D-2"`  | MIDI note 2  |
| `"D#-2"` | MIDI note 3  |
| `"E-2"`  | MIDI note 4  |
| `"F-2"`  | MIDI note 5  |
| `"F#-2"` | MIDI note 6  |
| `"G-2"`  | MIDI note 7  |
| `"G#-2"` | MIDI note 8  |
| `"A-2"`  | MIDI note 9  |
| `"A#-2"` | MIDI note 10 |
| `"B-2"`  | MIDI note 11 |

(…)

| Value   | Description  |
| ------- | ------------ |
| `"C3"`  | MIDI note 60 |
| `"C#3"` | MIDI note 61 |
| `"D3"`  | MIDI note 62 |
| `"D#3"` | MIDI note 63 |
| `"E3"`  | MIDI note 64 |
| `"F3"`  | MIDI note 65 |
| `"F#3"` | MIDI note 66 |
| `"G3"`  | MIDI note 67 |
| `"G#3"` | MIDI note 68 |
| `"A3"`  | MIDI note 69 |
| `"A#3"` | MIDI note 70 |
| `"B3"`  | MIDI note 71 |

(…)

| Value   | Description   |
| ------- | ------------- |
| `"C8"`  | MIDI note 120 |
| `"C#8"` | MIDI note 121 |
| `"D8"`  | MIDI note 122 |
| `"D#8"` | MIDI note 123 |
| `"83"`  | MIDI note 124 |
| `"F8"`  | MIDI note 125 |
| `"F#8"` | MIDI note 126 |
| `"G8"`  | MIDI note 127 |

## Colors

Use one of the 32 “Reason colors” in [tracks.meta.color](#tracksmetacolor) to
determine what the track looks like in the Reason rack:

| Color                                                           | Name             | Value               |
| --------------------------------------------------------------- | ---------------- | ------------------- |
| [[/images/reason-color-burgundy.png\|Burgundy]]                 | Burgundy         | `"burgundy"`        |
| [[/images/reason-color-red.png\|Red]]                           | Red              | `"red"`             |
| [[/images/reason-color-orange.png\|Orange]]                     | Orange           | `"orange"`          |
| [[/images/reason-color-brown.png\|Brown]]                       | Brown            | `"brown"`           |
| [[/images/reason-color-ochre.png\|Ochre]]                       | Ochre            | `"ochre"`           |
| [[/images/reason-color-peach.png\|Peach]]                       | Peach            | `"peach"`           |
| [[/images/reason-color-wheat.png\|Wheat]]                       | Wheat            | `"wheat"`           |
| [[/images/reason-color-tangerine.png\|Tangerine]]               | Tangerine        | `"tangerine"`       |
| [[/images/reason-color-pineapple.png\|Pineapple]]               | Pineapple        | `"pineapple"`       |
| [[/images/reason-color-lemon.png\|Lemon]]                       | Lemon            | `"lemon"`           |
| [[/images/reason-color-bright-lime.png\|Bright Lime]]           | Bright Lime      | `"brightLime"`      |
| [[/images/reason-color-light-olive.png\|Light Olive]]           | Light Olive      | `"lightOlive"`      |
| [[/images/reason-color-moss-green.png\|Moss Green]]             | Moss Green       | `"mossGreen"`       |
| [[/images/reason-color-kelly-green.png\|Kelly Green]]           | Kelly Green      | `"kellyGreen"`      |
| [[/images/reason-color-asparagus.png\|Asparagus]]               | Asparagus        | `"asparagus"`       |
| [[/images/reason-color-dark-green.png\|Dark Green]]             | Dark Green       | `"darkGreen"`       |
| [[/images/reason-color-camouflage-green.png\|Camouflage Green]] | Camouflage Green | `"camouflageGreen"` |
| [[/images/reason-color-turquoise.png\|Turquoise]]               | Turquoise        | `"turquoise"`       |
| [[/images/reason-color-blue-in-green.png\|Blue in Green]]       | Blue in Green    | `"blueInGreen"`     |
| [[/images/reason-color-powder-blue.png\|Powder Blue]]           | Powder Blue      | `"powderBlue"`      |
| [[/images/reason-color-light-blue.png\|Light Blue]]             | Light Blue       | `"lightBlue"`       |
| [[/images/reason-color-sky-blue.png\|Sky Blue]]                 | Sky Blue         | `"skyBlue"`         |
| [[/images/reason-color-steel-blue.png\|Steel Blue]]             | Steel Blue       | `"steelBlue"`       |
| [[/images/reason-color-slate-blue.png\|Slate Blue]]             | Slate Blue       | `"slateBlue"`       |
| [[/images/reason-color-dark-blue.png\|Dark Blue]]               | Dark Blue        | `"darkBlue"`        |
| [[/images/reason-color-pink.png\|Pink]]                         | Pink             | `"pink"`            |
| [[/images/reason-color-lilac.png\|Lilac]]                       | Lilac            | `"lilac"`           |
| [[/images/reason-color-plum.png\|Plum]]                         | Plum             | `"plum"`            |
| [[/images/reason-color-neon-violet.png\|Neon Violet]]           | Neon Violet      | `"neonViolet"`      |
| [[/images/reason-color-deep-purple.png\|Deep Purple]]           | Deep Purple      | `"deepPurple"`      |
| [[/images/reason-color-graphite.png\|Graphite]]                 | Graphite         | `"graphite"`        |
| [[/images/reason-color-bright-grey.png\|Bright Grey]]           | Bright Grey      | `"brightGrey"`      |

# Version History

The version of this document, the Zapperment track definition specification,
relates to versions of the Zapperment software.

| Version | Description                                                                                                                                         |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.2.0   | Initial release – in previous versions, there was no way of specifying a composition definition                                                     |
| 0.2.2   | Renaming: what was previously called a Zapperment track is now called a composition, and what was previously called a channel is now called a track |
| 0.2.3   | Syntax for controlled elements is different: flat object with a “control” property                                                                  |

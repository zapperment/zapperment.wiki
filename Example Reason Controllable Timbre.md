<!-- prettier-ignore -->
This page explains how to control the 
[[timbre|Zapperment Composition Definition#trackselementstimbre]]
track element of a Zapperment composition definition for Reason.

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


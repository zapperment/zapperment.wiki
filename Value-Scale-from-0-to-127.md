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


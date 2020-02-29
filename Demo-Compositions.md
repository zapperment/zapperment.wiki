The Zapperment team has created some demo compositions that you can use to try
out Zapperment and learn how to author your own Zapperment compositions.

If you attribute the author, you can even reuse these files to create your own
compositions as you see fit (see [License](#license) below).

# Contents

<details><summary>show</summary>

- [How to Use](#how-to-use)
- [Reason Compositions](#reason-compositions)
- [Ableton Live Compositions](#ableton-live-compositions)
- [License](#license)

</details>

# How to Use

Follow this guide to set up Zapperment on a Mac computer:

- [[Running Zapperment on a Mac]]

Download the `.reason` or `.alp` and corresponding `.json` files of the demo
composition you want to use from the list below and place them in the
`compositions` directory below the root of your local copy of the `zapperment`
code repository.

Edit the `.env` file in the `packages/backend` and set the property
`ZAPPERMENT_BACKEND_COMPOSITION` to the name of the composition (without file
name extension).

Example:

```
ZAPPERMENT_BACKEND_COMPOSITION=hamburg-in-autumn
```

# Reason Compositions

## Fuzzy Tendrils

Slow and happy. This is ideal for trying out Zapperment with Reason, it works
with the Intro version of Reason with no additional rack extensions or VST
plugins required.

- [Reason file](https://drive.google.com/open?id=1rQm760jPFd4jv53fgCjY2JR1RmzbxuJx)
- [Composition definition JSON file](https://drive.google.com/open?id=1WloeU8mUQvz0XNjCRfALIICbo1K8JHeY)

## Hamburg in Autumn

Moderate tempo chill-out for concentrating at work.

- [Reason file](https://drive.google.com/open?id=1YKdS7ngcGe7v_hq66A_5Q8J-xigbpNpa)
- [Composition definition JSON file](https://drive.google.com/open?id=1Xg9HmRkZYzc79vP-tCFf0xR_oQ2PJ3Bu)

## Rex to the Max

Uptempo Drum & Bass.

- [Reason file](https://drive.google.com/open?id=1SKRo8qDHXLtVG2A6nnjhzPE2JBhzuNAv)
- [Composition definition JSON file](https://drive.google.com/open?id=1JGhqoLw2rwGrcjDvd5gOVgeNUXAcl45p)

# Ableton Live Compositions

Compositions for Ableton Live come as _alp_ files (“Ableton Live Pack”). You can
install them by double clicking the file. Live should open up and provide
instructions how to install the pack. Once installed, the packs contain an _als_
file (“Ableton Live Set”) that you can open.

## Brief Erasure Failure

Dark and chilled. This is ideal for trying out Zapperment with Ableton Live, it
works with the Lite version of Live with no additional VST plugins required.

- [Ableton Live pack file](https://drive.google.com/open?id=1yyxPCQymoTDjHQlSJHBi03Ta0iGVQyt9)
- [Composition definition JSON file](https://drive.google.com/open?id=1Z-G2Cqj9y8QYC6JjIZn7IF2V15Tkk3gK)

# License

Copyright © 2019-2020 Patrick Hund

[Creative Commons Attribution 4.0 International (CC BY 4.0) License](https://creativecommons.org/licenses/by/4.0/)

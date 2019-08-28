# Prerequisites

Make sure you have the following installed on your Mac:

* [Node.js](https://nodejs.org/) must be at least version 11.17.0, but below version 12.0.0 (⚠️)
* [Yarn](https://yarnpkg.com/) package manager at least version 1.17.0
* [SoundFlower](https://soundflower.en.softonic.com/mac) at least version 2.0.b2
* [Propellerheads Reason](https://www.propellerheads.com/reason) at least version 10.0.0
* [Git](https://git-scm.com) source code manager at least version 2.22.0

# Installation

## MacOS

In the MacOS system settings, go to the sound settings and select “Soundflower (2ch)” as input device.

## Reason

In Reason, load the file [brief-erasure-failure.reason](https://github.com/pahund/zapperment/blob/master/assets/brief-erasure-failure.reason) from the `assets` 
folder of your local Git repository copy.

In the audio settings menu, select the audio output device “Soundflower (2ch)”.

On Reason's transport bar at the bottom of the window, select sync mode _MIDI-Clock_.

## Command line

Clone the master branch of this GitHub repository to your local machine:

```
git clone git@github.com:pahund/zapperment.git && cd zapperment
```

Install npm package dependencies with Yarn:

```
yarn
```

Build the frontend part of the application:

```
cd packages/frontend
yarn build
cd ../..
```

# Running the server

Run the backend (web server) of the application:

```
cd packages/backend
yarn start
```
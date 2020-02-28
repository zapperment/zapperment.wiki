This page explains how to run the first prototype of Zapperment on a MacOS
computer.

This includes versions
[0.0.10](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.10)
or newer.

# Contents

<details><summary>show</summary>

- [Note on Sound Streaming](#note-on-sound-streaming)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [MongoDB](#mongodb)
  - [Reason](#setting-up-reason)
  - [Command Line](#command-line)
  - [Frontend and Backend Configuration](#frontend-and-backend-configuration)
- [Running the Servers](#running-the-servers)
- [Additional Instructions for Streaming Audio](#additional-instructions-for-streaming-audio)
  - [Audio Streaming Prerequisites](#audio-streaming-prerequisites)
  - [MacOS](#macos)
  - [Setting up Reason](#setting-up-reason)
  - [Setting up Icecast](#setting-up-icecast)
  - [Setting up Frontend Config](#setting-up-frontend-config)
  - [Running the Server](#running-the-server)

</details>

# Note on Sound Streaming

In its current version, streaming sound through the browser is not working in a
stable, useful way. This is still work in progress. You can, however, run
Zapperment on your local Mac, let it make music with Reason and train its neural
network to learn how to mix your music.

This guide is divided in two sections, the first part explains how to run
Zapperment without music streaming.

[An additional section](#additional-instructions-for-streaming-audio) explains
how to set up the music streaming, but it is currently not advised to use. The
good news is that without it, it is much easier to run.

# Prerequisites

Make sure you have the following installed on your Mac:

- [Node.js](https://nodejs.org/) must be at least version 13.2.0
- [Yarn](https://yarnpkg.com/) package manager at least version 1.17.0
- [Propellerhead Reason](https://www.reasonstudios.com) (digital audio
  workstation for music production) at least version 10.0.0
- [Git](https://git-scm.com) (source code manager) at least version 2.22.0
- [MongoDB](https://www.mongodb.com) (database) at least version 3.4.0

# Installation

## MongoDB

Zapperment stores data about the music settings (“scenes”) it has created and
the listener feedback it received in a MongoDB database.

Run the MondoDB server with the command:

```
mongod
```

Create a new database named `zapperment` with a collection `loops` and import
the data from the JSON file into that collection.

## Reason

There are several demo compositions you can download for free, see this page for
instructions how to download and install them:

- [[Demo Compositions]]

In Reason, load the file you want Zapperment to play.

On Reason's transport bar at the bottom of the window, select sync mode
_MIDI-Clock_.

## Command line

Clone this GitHub repository to your local machine and check out version
`v0.2.0`:

```
git clone git@github.com:zapperment/zapperment.git
cd zapperment
git checkout v0.2.0
```

Install npm package dependencies with Yarn:

```
yarn
```

## Frontend and Backend Configuration

Both the frontend and backend servers are configured through environment
variables, which can be set through a `.env` file in the directories
`packages/backend` and `packages/frontend`.

These files are not included in the Git repository and need to be created
manually.

The easiest way to do this is to copy the files `.env.example`, which **are**
included in the Git repository, and adjust them to your needs.

What configuration options are available is explained in comments in the
`.env.example` files.

# Running the Servers

Run the backend server of the application:

```
cd packages/backend
yarn start
```

Leave it running – in another console, run the frontend server:

```
cd packages/frontend
yarn start
```

Open this URL in your favorite browser:

- http://localhost:3000

# Additional Instructions for Streaming Audio

If you want to try out streaming the audio from the browser, you can follow
these additional steps.

The problem with streaming is currently that there is a significant delay
between Reason playing on your local Mac and the sound arriving in browsers.
Because of this, when people listening to Zapperment through the browser on
their computer, phone or tablet provide feedback through the “applause” and
“boo” buttons, the feedback will most likely be connected to the loop that has
played before, not the currently playing one.

We are working on fixing this, until it is done, please consider this feature
experimental – use at your own risk.

## Audio Streaming Prerequisites

- [SoundFlower](https://soundflower.en.softonic.com/mac) (allows different
  applications to access your soundcard) at least version 2.0.b2
- [FFmpeg](https://ffmpeg.org) (cross-platform solution to stream audio) at
  least version 4.1.0
- [Icecast](https://icecast.org) (free server software for streaming multimedia)
  at least version 2.4.0

## MacOS

In the MacOS system settings, go to the sound settings and select “Soundflower
(2ch)” as input device.

## Setting up Reason

In the audio settings menu in Reason, select the audio output device
“Soundflower (2ch)”.

## Setting Up Icecast

The Icecast media server is used to serve the media stream of the music played
by Reason.

- In the `zapperment` root directory, copy the file
  [icecast.xml.example](icecast.xml.example) to a new file `icecast.xml`
- Edit `icecast.xml`, replace all occurences of `CHANGEME_MY_SECRET_PASSWORD` to
  appropriate passwords, should be different each time

## Setting up Frontend Config

If you want to stream audio, change the `.env` file in `packages/frontend` to
set Icecast to active and configure the base URL of Icecast.

Example:

```
REACT_APP_ICECAST_BASE_URL=http://localhost:8000
REACT_APP_ICECAST_ACTIVE=true
```

## Running the Server

In addition to the backend and frontend servers, start Icecast, specifying the
`icecast.xml` config file you have set up:

```
icecast -c icecast.xml
```

Leave it running, in another console, start the FFmpeg stream from the
Soundflower input device to the Icecast server, prepending the `source-password`
you have specified in your `icecast.xml` config file:

```
password=secret666 ./stream.sh
```

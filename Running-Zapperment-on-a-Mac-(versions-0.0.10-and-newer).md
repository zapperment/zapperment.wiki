This page explains how to run the first prototype of Zapperment on a MacOS computer.

This includes the following versions:
* [0.0.10](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.10)

# Prerequisites

Make sure you have the following installed on your Mac:

* [Node.js](https://nodejs.org/) must be at least version 12.11.0
* [Yarn](https://yarnpkg.com/) package manager at least version 1.17.0
* [SoundFlower](https://soundflower.en.softonic.com/mac) (allows different applications to access your soundcard) at least version 2.0.b2
* [Propellerhead Reason](https://www.reasonstudios.com) (digital audio workstation for music production) at least version 10.0.0
* [Git](https://git-scm.com) (source code manager) at least version 2.22.0
* [MongoDB](https://www.mongodb.com) (database) at least version 3.4.0
* [FFmpeg](https://ffmpeg.org) (cross-platform solution to stream audio) at least version 4.1.0
* [Icecast](https://icecast.org) (free server software for streaming multimedia) at least version 2.4.0

# Installation

## MacOS

In the MacOS system settings, go to the sound settings and select “Soundflower (2ch)” as input device.

## MongoDB

In the assets folder of this repository, there is a [data dump in JSON format](https://github.com/technology-ebay-de/zapperment/blob/master/assets/zapperment-dump-bef-2019-10-25.json) that Zapperment can use to train its neural network when the backend server is started.

Create a new database named `zapperment` with a collection `loops` and import the data from the JSON file into that collection.

## Reason

In Reason, load the file [brief-erasure-failure.reason](https://github.com/pahund/zapperment/blob/master/assets/brief-erasure-failure.reason) from the `assets` 
folder of your local Git repository copy.

In the audio settings menu, select the audio output device “Soundflower (2ch)”.

On Reason's transport bar at the bottom of the window, select sync mode _MIDI-Clock_.

## Command line

Clone this GitHub repository to your local machine and check out version `v0.0.10` (or later):

```
git clone git@github.com:pahund/zapperment.git
cd zapperment
git checkout v0.0.10
```

Install npm package dependencies with Yarn:

```
yarn
```

## Frontend and Backend Configuration

Both the frontend and backend servers are configured through environment variables, which can be set through a `.env` file in the directories `packages/backend` and `packages/frontend`. 

These files are not included in the Git repository and need to be created manually.

The easiest way to do this is to copy the files `.env.example`, which **are** included in the Git repository, and adjust them to your needs. 

What configuration options are available is explained in comments in the `.env.example` files.

## Icecast

* In the `zapperment` root directory, copy the file [icecast.xml.example](icecast.xml.example) to a new file `icecast.xml`
* Edit `icecast.xml`, replace all occurences of `CHANGEME_MY_SECRET_PASSWORD` to appropriate passwords, should be different each time 

# Running the servers

Start Icecast, specifying the `icecast.xml` config file you have set up:

```
icecast -c icecast.xml
```

Leave it running, in another console, start the FFmpeg stream from the Soundflower input device to the Icecast server, prepending the `source-password` you have specified in your `icecast.xml` config file:

```
password=secret666 ./stream.sh
```

Leave it running, in another console, run the backend server of the application:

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

* http://localhost:3000

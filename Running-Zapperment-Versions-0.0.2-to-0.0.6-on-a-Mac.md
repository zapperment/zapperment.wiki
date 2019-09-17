This page explains how to run the first prototype of Zapperment on a MacOS computer.

This includes the following versions:
* [0.0.2](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.2)
* [0.0.3](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.3)
* [0.0.4](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.4)
* [0.0.5](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.5)
* [0.0.6](https://github.com/technology-ebay-de/zapperment/releases/tag/v0.0.6)

# Prerequisites

Make sure you have the following installed on your Mac:

* [Node.js](https://nodejs.org/) must be at least version 11.17.0, but below version 12.0.0 (⚠️)
* [Yarn](https://yarnpkg.com/) package manager at least version 1.17.0
* [SoundFlower](https://soundflower.en.softonic.com/mac) at least version 2.0.b2
* [Propellerheads Reason](https://www.propellerheads.com/reason) at least version 10.0.0
* [Git](https://git-scm.com) source code manager at least version 2.22.0
* [MongoDB](https://www.mongodb.com) at least version 3.4.0

# Installation

## MacOS

In the MacOS system settings, go to the sound settings and select “Soundflower (2ch)” as input device.

## MongoDB

In the assets folder of this repository, there is a [data dump in JSON format](https://github.com/pahund/zapperment/blob/master/assets/zapperment-dump-2019-05-07.json) that Zapperment can use to re-train its machine learning model when the backend server is started.

Create a new database named `zapperment` with a collection `loops` and import the data from the JSON file into that collection.

## Reason

In Reason, load the file [brief-erasure-failure.reason](https://github.com/pahund/zapperment/blob/master/assets/brief-erasure-failure.reason) from the `assets` 
folder of your local Git repository copy.

In the audio settings menu, select the audio output device “Soundflower (2ch)”.

On Reason's transport bar at the bottom of the window, select sync mode _MIDI-Clock_.

## Command line

Clone the master branch of this GitHub repository to your local machine:

```
git clone git@github.com:pahund/zapperment.git
cd zapperment
git checkout v0.0.2
```

Install npm package dependencies with Yarn:

```
yarn
```

# Running the servers

Run the backend server of the application:

```
cd packages/backend
yarn start
```

Leave it running – in another tab, run the frontend server:

```
cd packages/frontend
yarn start
```

The Zapperment web page should open in your browser automatically, if it doesn't, go to this URL: http://localhost:3000
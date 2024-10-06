The easiest way to create a custom Speech Engine for Izabela is to create a local server that will provide the following endpoints:
* `/list-voices` in order to list available voices
* `/synthesize-speech` in order to synthesize audio from text

This guide will show how to run a simple Node.js server written in JavaScript which provides these endpoints.

## Prerequisites
* [Node.js](https://nodejs.org/en)
* Text Editor
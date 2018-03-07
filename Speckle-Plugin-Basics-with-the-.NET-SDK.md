# Overview
SpeckleCore is the .NET sdk for, you guessed it, Speckle.

# Architecture

Speckle Core has the following files/classes:
### 1. SpeckleApiClient 
This exposes a partial class that is generated from the [specs](https://speckleworks.github.io/SpeckleOpenApi/) using [nswag](https://github.com/RSuter/NSwag). This class contains sync and async methods for directly using the REST API of a speckle server.

### 2. SpeckleApiClientExtensions
This class extends the above partial class and adds a websocket client, websocket message handling, and some initialisation routines. On top of that, it also adds a series of events that the client emits when something happens - `OnReady`, `OnError`, `OnWsMessage`, `OnLogData`. 

### 3. BaseObjects
Again a (mostly) generated set of classes from the spec. It contains all the classes for the `SpeckleObject`s. 


## Plugin Architecture
...

## Converter Architecture
...
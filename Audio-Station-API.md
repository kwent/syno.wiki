## Audio Station API

The AudioStation API is an `AuthenticatedAPI`, that means the user needs to be authenticated before using this API.
Fortunately, the `AuthenticatedAPI` is smart enough to automatically log the user.

The `syno` object uses the `as` (or `audioStation` alias) property to interact with the AudioStation API.

### SYNO.AudioStation.Info

#### Description

Provide Audio Station information.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `getAudioStationInfo(callback)` | Provide Audio Station information | - |
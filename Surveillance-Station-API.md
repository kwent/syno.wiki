## Surveillance Station API

The SurveillanceStation API is an `AuthenticatedAPI`, that means the user needs to be authenticated before using this API.
Fortunately, the `AuthenticatedAPI` is smart enough to automatically log the user.

The `syno` object uses the `ss` (or `surveillanceStation` alias) property to interact with the SurveillanceStation API.

### SYNO.SurveillanceStation.Info

#### Description

Provide Surveillance Station information.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `getSurveillanceStationInfo(callback)` | Provide Surveillance Station information | - |
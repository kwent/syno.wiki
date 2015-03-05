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

### SYNO.SurveillanceStation.Camera

#### Description

This API provides a set of methods to acquire camera-related information and to enable/disable cameras.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `listCameras(params, callback)` | Get the list of all cameras | - |
| `getCameraInfo(params, callback)` | Get specific camera settings | `cameraIds` |
| `getCameraCapability(params, callback)` | Get capability of a specific camera model | `vendor` `model` |
| `getCameraCapabilityById(params, callback)` | Get capability of a specific camera by its camera Id | `cameraId` |
| `listCameraGroups(params, callback)` | Get all camera group information | - |
| `enableCamera(params, callback)` | Enable cameras | `cameraId` |
| `disableCamera(params, callback)` | Disable cameras | `cameraId` |

### SYNO.SurveillanceStation.PTZ

#### Description

This API provides a set of methods to execute PTZ action, and to acquire PTZ related information such as patrol list or patrol schedule of a camera.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `movePTZCamera(params, callback)` | Move camera lens | `cameraId` `direction` |
| `zoomPTZCamera(params, callback)` | Zoom in or zoom out | `cameraId` `control` |
| `listPTZCameraPresets(params, callback)` | List all presets | `cameraId` |
| `goPTZCameraToPreset(params, callback)` | Move to pre-defined preset position | `cameraId` |
| `listPTZCameraPatrols(params, callback)` | Enumerate the patrol list | `cameraId` |
| `runPTZCameraPatrol(params, callback)` | Execute the specific patrol | `cameraId` `patrolId` |
| `getPTZCameraPatrolsSchedule(params, callback)` | Get the patrol schedule table  | `cameraId` |
| `focusPTZCamera(params, callback)` | Focus in or focus out | `cameraId` `control` |
| `irisPTZCamera(params, callback)` | Iris in or iris out | `cameraId` `control` |
| `autoFocusPTZCamera(params, callback)` | Adjust focus automatically | `cameraId` |
| `movePTZCameraToAbsolutePosition(params, callback)` | Move lens to an absolute position on screen | `cameraId` `posX` `posY` |

### SYNO.SurveillanceStation.ExternalRecording

#### Description

This API provides methods to start or stop external recording of a camera.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `recordCamera(params, callback)` | Start or stop external recording | `cameraId` `action` |

### SYNO.SurveillanceStation.Event

TO DOCUMENT

### SYNO.SurveillanceStation.Device

TO DOCUMENT

### SYNO.SurveillanceStation.Emap

TO DOCUMENT

### SYNO.SurveillanceStation.Streaming

TO DOCUMENT

### SYNO.SurveillanceStation.AudioStream

TO DOCUMENT

### SYNO.SurveillanceStation.VideoStream

TO DOCUMENT

### SYNO.SurveillanceStation.Notification

TO DOCUMENT
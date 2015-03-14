## Video Station DTV API

The VideoStation DTV API is an `AuthenticatedAPI`, that means the user needs to be authenticated before using this API.
Fortunately, the `AuthenticatedAPI` is smart enough to automatically log the user.

The `syno` object uses the `dtv` (or `videoStationDTV` alias) property to interact with the VideoStation DTV API.

### SYNO.DTV.ChannelScan

#### Description

Provide Channels scan methods.

#### Methods

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `startChannelScan(params, callback)` | Start channels scan | - |
| `stopChannelScan(params, callback)` | Stop channels scan | - |
| `statusChannelScan(params, callback)` | Get channels scan status | - |

#### TODO: Missing Methods to implements

| Method Name   | Description   | Required params |
|:--------------|:--------------|:---------------:|
| `getcountry(params, callback)` | ? | ? |
| `getregion(params, callback)` | ? | ? |
| `getconfig(params, callback)` | ? | ? |

### SYNO.DTV.DVBSScan

TO DOCUMENT

### SYNO.DTV.Channel

TO DOCUMENT

### SYNO.DTV.Program

TO DOCUMENT

### SYNO.DTV.Schedule

TO DOCUMENT

### SYNO.DTV.Status

TO DOCUMENT

### SYNO.DTV.Controller

TO DOCUMENT

### SYNO.DTV.Streaming

TO DOCUMENT

### SYNO.DTV.Statistic

TO DOCUMENT

### SYNO.DTV.Tuner

TO DOCUMENT
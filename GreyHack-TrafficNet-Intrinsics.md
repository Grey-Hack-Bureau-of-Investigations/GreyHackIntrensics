# Grey Hack — TrafficNet Intrinsics API Reference

> Source: decompiled `TrafficNetIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid TrafficNet helper, accessible computer, active network and police network registration. Camera link and vehicle location share a static timer (calls within 1000 ms of a successful camera request are rejected) and check a player cooldown with a 12-hour error message.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `camera_link_system()` | True, string |
| `locate_vehicle(license_plate, password)` | True, string |
| `get_credentials_info()` | String |

## Shared validation and implementation notes

Valid TrafficNet helper, accessible computer, active network and police network registration. Camera link and vehicle location share a static timer (calls within 1000 ms of a successful camera request are rejected) and check a player cooldown with a 12-hour error message.

Shared diagnostic strings: `Unknown error: Unable to access to local computer`, `error: No internet access.`, `error: This device is not registered on any police network`.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `camera_link_system`

Requests the global in-game camera interface; sends a client RPC and restarts the shared camera-call timer.

**Signature**

```text
obj.camera_link_system()
```

**Parameters**

No explicit arguments.

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: This user cannot access the global camera system for another 12 hours.`
- `Error: Unable to use the camera at this time. Too many calls.`

**Source:** combined upload, registration beginning at line 156.

## 2. `locate_vehicle`

Requests the simulated vehicle location interface. Requires valid in-game credentials and plate, camera access, an eligible traveling NPC, and no applicable CrownShield protection. Sends client/process messages on success.

**Signature**

```text
obj.locate_vehicle(license_plate, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `license_plate` | String | Required |
| `password` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: This user cannot access the global camera system for another 12 hours.`
- `Error: This network has disabled access to the traffic cameras.`
- `error: Workstation not found. Unable to get the credentials info from `
- `error: Incorrect password. Access denied.`
- `error: Invalid license plate.`
- `locate_vehicle: License plate not found.`
- `The vehicle could not be located: CrownShield provides secure transport for this network administrator.`
- `The vehicle could not be located in the camera system at this time.`
- `Error: Unable to use the camera at this time. Too many calls.`

**Source:** combined upload, registration beginning at line 178.

## 3. `get_credentials_info`

Returns the job role and full name of the in-game traffic credential holder, separated by a space.

**Signature**

```text
obj.get_credentials_info()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 247.

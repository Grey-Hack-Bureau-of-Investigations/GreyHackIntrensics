# Grey Hack — SmartAppliance Intrinsics API Reference

> Source: decompiled `SmartApplianceIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid smart-appliance helper, accessible computer, active network, and working device.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `model()` | String |
| `override_settings(power, temperature)` | True, string |
| `set_alarm(enable)` | True, string |

## Shared validation and implementation notes

Valid smart-appliance helper, accessible computer, active network, and working device.

Shared diagnostic strings: `Unknown error: Unable to access to local computer`, `error: No internet access.`, `error: Device hardware malfunction`.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `model`

Returns the model name.

**Signature**

```text
obj.model()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.model()
print(result)
```

**Source:** combined upload, registration beginning at line 23.

## 2. `override_settings`

Applies model-specific power and temperature settings in the simulated appliance. Both numeric values must match the model requirements exactly; locked settings are denied. An enabled safety alarm produces a warning after settings are applied. The game can evaluate NPC accident state.

**Signature**

```text
obj.override_settings(power, temperature)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `power` | Number | Required |
| `temperature` | Number | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `override_settings: invalid power or temperature for this model. Check the device manual.`
- `override_settings: denied: The settings are locked for security reasons.`
- `override_settings: warning: Unsafe settings applied. The safety alarm will shut down the appliance if these values are reached.`

**Source:** combined upload, registration beginning at line 33.

## 3. `set_alarm`

Changes the simulated safety alarm state using numeric Boolean conversion. Locked alarm settings are denied; the game reevaluates appliance state.

**Signature**

```text
obj.set_alarm(enable)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `enable` | Number | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `set_alarm: denied: The alarm settings are locked for security reasons.`

**Source:** combined upload, registration beginning at line 58.

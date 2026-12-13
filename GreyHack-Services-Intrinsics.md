# Grey Hack — Services Intrinsics API Reference

> Source: decompiled `ServicesIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid service helper and associated computer helper; all three require root. HTTP on routers is explicitly disallowed.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `install_service()` | True, string |
| `start_service()` | True, null, string |
| `stop_service()` | True or False, string |

## Shared validation and implementation notes

Valid service helper and associated computer helper; all three require root. HTTP on routers is explicitly disallowed.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `install_service`

Installs the selected service; configures HTTP or repository services when applicable, syncs filesystem and marks root folder pending.

**Signature**

```text
obj.install_service()
```

**Parameters**

No explicit arguments.

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Denied. Only root user can install this service.`
- `Error. It is not possible to install this service on routers.`

**Source:** combined upload, registration beginning at line 416.

## 2. `start_service`

Starts a service if not already present; adds its port and syncs filesystem. Already present returns null.

**Signature**

```text
obj.start_service()
```

**Parameters**

No explicit arguments.

**Returns:** True, null, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Denied. Only root user can install this service.`
- `Error. It is not possible to manually start this service on routers.`

**Source:** combined upload, registration beginning at line 449.

## 3. `stop_service`

Removes the service and its port and syncs filesystem; false if removal fails.

**Signature**

```text
obj.stop_service()
```

**Parameters**

No explicit arguments.

**Returns:** True or False, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Denied. Only root user can install this service.`
- `Error. It is not possible to manually stop this service on routers.`

**Source:** combined upload, registration beginning at line 477.

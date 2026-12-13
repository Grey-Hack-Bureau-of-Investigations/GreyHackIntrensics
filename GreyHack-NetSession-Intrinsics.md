# Grey Hack — NetSession Intrinsics API Reference

> Source: decompiled `NetSessionIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid network-session helper. Missing or invalid receiver returns null.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `dump_lib()` | MetaLib object |
| `get_num_users()` | Number |
| `get_num_portforward()` | Number |
| `get_num_conn_gateway()` | Number |
| `is_any_active_user()` | True or False |
| `is_root_active_user()` | True or False |
| `flood_connection()` | null |

## Shared validation and implementation notes

Valid network-session helper. Missing or invalid receiver returns null.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `dump_lib`

Constructs remote MetaLib object from session library, retaining session routing context.

**Signature**

```text
obj.dump_lib()
```

**Parameters**

No explicit arguments.

**Returns:** MetaLib object; see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 2295.

## 2. `get_num_users`

Returns number of users on session computer.

**Signature**

```text
obj.get_num_users()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_num_users()
print(result)
```

**Source:** combined upload, registration beginning at line 2314.

## 3. `get_num_portforward`

Counts router port entries pointing to session computer LAN IP.

**Signature**

```text
obj.get_num_portforward()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_num_portforward()
print(result)
```

**Source:** combined upload, registration beginning at line 2326.

## 4. `get_num_conn_gateway`

Returns number of computers connected to gateway, as reported by LAN backend.

**Signature**

```text
obj.get_num_conn_gateway()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_num_conn_gateway()
print(result)
```

**Source:** combined upload, registration beginning at line 2348.

## 5. `is_any_active_user`

Resets computer cache and checks whether any user is active.

**Signature**

```text
obj.is_any_active_user()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.is_any_active_user()
print(result)
```

**Source:** combined upload, registration beginning at line 2363.

## 6. `is_root_active_user`

Resets computer cache and checks whether root is active.

**Signature**

```text
obj.is_root_active_user()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.is_root_active_user()
print(result)
```

**Source:** combined upload, registration beginning at line 2379.

## 7. `flood_connection`

Runs the simulated connection flooding operation, subject to in-game protections and server response. May block until stopped or cause a simulated reboot; prints status rather than returning success Boolean.

**Signature**

```text
obj.flood_connection()
```

**Parameters**

No explicit arguments.

**Returns:** null; see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 2395.

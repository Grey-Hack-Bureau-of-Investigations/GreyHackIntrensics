# Grey Hack — MetaLib Intrinsics API Reference

> Source: decompiled `MetaLibIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid MetaLib helper and accessible underlying file where needed; these methods do not share one CheckStatus routine.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `lib_name()` | String |
| `version()` | String |
| `debug_tools(user, password)` | DebugLibrary object, string |
| `is_patched(getdate = 0)` | True or False, string |
| `overflow(memAddress, unsecValue, args = "")` | Shell, File, Computer object; True; string; null |

## Shared validation and implementation notes

Valid MetaLib helper and accessible underlying file where needed; these methods do not share one CheckStatus routine.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `lib_name`

Returns library name from serialized library content.

**Signature**

```text
obj.lib_name()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.lib_name()
print(result)
```

**Source:** combined upload, registration beginning at line 2489.

## 2. `version`

Returns library version string.

**Signature**

```text
obj.version()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.version()
print(result)
```

**Source:** combined upload, registration beginning at line 2501.

## 3. `debug_tools`

Authenticates to in-game debug tools. Enforces login attempt limits and local/remote access policy; creates debug library on success.

**Signature**

```text
obj.debug_tools(user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `user` | String | Required |
| `password` | String | Required |

**Returns:** DebugLibrary object, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: The maximum number of login attempts has been reached. Access blocked.`
- `Error: The file must be a library`
- `Error: Incorrect password`
- `Error: These credentials are being used by another person.`
- `Permission denied. Only root user can execute this command locally.`

**Source:** combined upload, registration beginning at line 2513.

## 4. `is_patched`

Checks whether generated challenge patch is applied; optional numeric Boolean requests patch date instead, with false for sentinel date 01/01/0001.

**Signature**

```text
obj.is_patched(getdate = 0)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `getdate` | Number | `0` |

**Returns:** True or False, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: The file must be a library`

**Illustrative GreyScript usage**

```text
result = obj.is_patched(1)
print(result)
```

**Source:** combined upload, registration beginning at line 2581.

## 5. `overflow`

Runs a simulated library vulnerability operation. Results depend on the in-game vulnerability outcome: shell, folder, computer, or state-changing action. Checks library eligibility, protections and game-specific prerequisites; failures may print output or return a backend error. Optional args is a string interpreted according to outcome.

**Signature**

```text
obj.overflow(memAddress, unsecValue, args = "")
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `memAddress` | String | Required |
| `unsecValue` | String | Required |
| `args` | String | `""` |

**Returns:** Shell, File, Computer object; True; string; null; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `overflow: Invalid arguments`
- `Exploit failed: the remote server has been temporarily disabled due to non-payment`
- `Exploit failed. The library must be found on the /lib path`
- `Exploit failed. Vulnerability not found.`
- `Attack interrupted: this network is protected by CrownShield.`

**Source:** combined upload, registration beginning at line 2607.

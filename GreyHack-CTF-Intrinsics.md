# Grey Hack — CTF Intrinsics API Reference

> Source: decompiled `CTFIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid player-event helper and existing event; missing helper/event returns null.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `get_description()` | String |
| `get_template()` | String |
| `player_success()` | True or False |
| `get_creator_name()` | String |
| `get_mail_content()` | String |

## Shared validation and implementation notes

Valid player-event helper and existing event; missing helper/event returns null.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `get_description`

Returns the event description.

**Signature**

```text
obj.get_description()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_description()
print(result)
```

**Source:** combined upload, registration beginning at line 321.

## 2. `get_template`

Returns the event public address (despite the template method name).

**Signature**

```text
obj.get_template()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_template()
print(result)
```

**Source:** combined upload, registration beginning at line 333.

## 3. `player_success`

Invokes event completion logic for the current player; returns its Boolean outcome. This is not necessarily a read-only status query.

**Signature**

```text
obj.player_success()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 345.

## 4. `get_creator_name`

Returns the creator name.

**Signature**

```text
obj.get_creator_name()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_creator_name()
print(result)
```

**Source:** combined upload, registration beginning at line 360.

## 5. `get_mail_content`

Returns the event mail content.

**Signature**

```text
obj.get_mail_content()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_mail_content()
print(result)
```

**Source:** combined upload, registration beginning at line 372.

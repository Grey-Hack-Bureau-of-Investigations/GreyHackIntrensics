# Grey Hack — CTF Intrinsics API Reference

## Overview

CTF operations require a valid player-event helper and an existing event. Calls return `null` if either is missing.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Examples use an existing valid `obj`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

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


## 3. `player_success`

Invokes event completion logic for the current player; returns its Boolean outcome. This is not necessarily a read-only status query.

**Signature**

```text
obj.player_success()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.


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


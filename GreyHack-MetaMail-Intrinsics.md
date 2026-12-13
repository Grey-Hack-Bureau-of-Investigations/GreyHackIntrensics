# Grey Hack — MetaMail Intrinsics API Reference

> Source: decompiled `MetaMailIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

All five use a shared mail cooldown gate and require associated computer and active network. Cooldown duration is not shown. The helper is dereferenced without an explicit null check.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `fetch()` | List of strings, string |
| `read(mailIDs)` | List of strings, string |
| `send(destAddress, subject, message)` | True, string |
| `delete_mail(mailIDs)` | True, null, string |
| `delete_all()` | True, string |

## Shared validation and implementation notes

All five use a shared mail cooldown gate and require associated computer and active network. Cooldown duration is not shown. The helper is dereferenced without an explicit null check.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `fetch`

Refreshes mailbox and returns formatted summaries with MailID, From, Subject and first-message preview (125 characters plus ellipsis if longer). Replaces double newlines in preview.

**Signature**

```text
obj.fetch()
```

**Parameters**

No explicit arguments.

**Returns:** List of strings, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `fetch: No internet access.`

**Illustrative GreyScript usage**

```text
result = obj.fetch()
print(result)
```

**Source:** combined upload, registration beginning at line 1506.

## 2. `read`

Reads requested mail IDs in input order; each must be a string. Includes all messages in matching conversation; missing ID yields Mail not found in that list position.

**Signature**

```text
obj.read(mailIDs)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `mailIDs` | List of strings | Required |

**Returns:** List of strings, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `read: No internet access.`

**Illustrative GreyScript usage**

```text
result = obj.read(["mail-id"])
print(result)
```

**Source:** combined upload, registration beginning at line 1535.

## 3. `send`

Sends in-game mail; requires accessible account. Reports delivery failure or backend errors and notifies player clients where applicable.

**Signature**

```text
obj.send(destAddress, subject, message)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `destAddress` | String | Required |
| `subject` | String | Required |
| `message` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `send: No internet access.`
- `send: Unable to access mail account.`
- `Mail not delivered`

**Source:** combined upload, registration beginning at line 1586.

## 4. `delete_mail`

Deletes matching mail IDs (deduplicated); persists mailbox and sends deletion notification. No matching IDs returns null.

**Signature**

```text
obj.delete_mail(mailIDs)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `mailIDs` | List of strings | Required |

**Returns:** True, null, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `delete: No internet access.`

**Source:** combined upload, registration beginning at line 1649.

## 5. `delete_all`

Clears all mailbox entries, persists update, and notifies player client where applicable.

**Signature**

```text
obj.delete_all()
```

**Parameters**

No explicit arguments.

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `delete_all: No internet access.`

**Source:** combined upload, registration beginning at line 1705.

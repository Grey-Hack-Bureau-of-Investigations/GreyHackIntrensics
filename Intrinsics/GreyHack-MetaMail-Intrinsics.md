# Grey Hack — MetaMail Intrinsics API Reference

## Overview

All five mail methods require an associated computer and an active network connection. They share a cooldown of unspecified duration. The methods use the mail helper without checking whether it is `null`.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Signatures use `obj` for the receiver. Usage examples refer to an existing valid `mailbox`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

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

**Usage**

```text
summaries = mailbox.fetch()
if typeof(summaries) == "list" then
    if summaries.len == 0 then print("Inbox is empty.")
    for summary in summaries
        print(summary)
    end for
else if summaries == null then
    print("No response received.")
else
    print(summaries)
end if
```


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

**Usage**

```text
// Set mailId to the MailID shown in a mailbox summary.
conversations = mailbox.read([mailId])
if typeof(conversations) == "list" then
    if conversations.len == 0 then print("No conversations returned.")
    for conversation in conversations
        print(conversation)
    end for
else if conversations == null then
    print("No response received.")
else
    print(conversations)
end if
```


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


# Grey Hack — SubWallet Intrinsics API Reference

> Source: decompiled `SubWalletIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid subwallet and computer helper, accessible computer and active network.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `get_balance_subwallet()` | Number, string |
| `set_info(info)` | True, string |
| `get_info()` | String |
| `delete_subwallet()` | True or False |
| `get_user()` | String |
| `check_password(password)` | True or False, string |
| `mining()` | True, string |
| `last_transaction()` | List, False |
| `wallet_username()` | String |

## Shared validation and implementation notes

Valid subwallet and computer helper, accessible computer and active network.

Shared diagnostic strings: `Unknown error: Unable to access to local computer`, `No internet access.`.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `get_balance_subwallet`

Returns account balance; missing account produces an error string.

**Signature**

```text
obj.get_balance_subwallet()
```

**Parameters**

No explicit arguments.

**Returns:** Number, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `get_balance: The account does not exist.`

**Illustrative GreyScript usage**

```text
result = obj.get_balance_subwallet()
print(result)
```

**Source:** combined upload, registration beginning at line 552.

## 2. `set_info`

Updates account information; maximum 256 characters. Backend errors are returned.

**Signature**

```text
obj.set_info(info)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `info` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: exceeded maximum of 256 characters`

**Source:** combined upload, registration beginning at line 565.

## 3. `get_info`

Returns stored information or a backend error string.

**Signature**

```text
obj.get_info()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_info()
print(result)
```

**Source:** combined upload, registration beginning at line 583.

## 4. `delete_subwallet`

Deletes the subwallet; returns backend Boolean outcome.

**Signature**

```text
obj.delete_subwallet()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 597.

## 5. `get_user`

Returns the subwallet username stored by the helper.

**Signature**

```text
obj.get_user()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.get_user()
print(result)
```

**Source:** combined upload, registration beginning at line 609.

## 6. `check_password`

Checks the supplied password against the in-game account; missing account produces an error.

**Signature**

```text
obj.check_password(password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `password` | String | Required |

**Returns:** True or False, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `login_subwallet: the account does not exist.`

**Source:** combined upload, registration beginning at line 619.

## 7. `mining`

Starts simulated mining and waits for completion. Checks supply cap, mining registration and hardware; GPU health below 5 fails, below 40 may fail a randomized test. CPU path checks hardware. Accounts for elapsed whole seconds of hardware usage and stops mining on normal completion. Early failure cleanup is not shown.

**Signature**

```text
obj.mining()
```

**Parameters**

No explicit arguments.

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Only one mining process is allowed.`
- `Error: GPU is damaged. Unable to start the mining process.`
- `Error: GPU returned corrupted data while performing floating point tests. Unable to start the mining process.`
- `Hardware error`

**Source:** combined upload, registration beginning at line 637.

## 8. `last_transaction`

Returns the latest transaction as [destination account: string, amount: number, direction: number, date: string]. False if account or history missing. Direction codes and date format are not defined here.

**Signature**

```text
obj.last_transaction()
```

**Parameters**

No explicit arguments.

**Returns:** List, False; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.last_transaction()
print(result)
```

**Source:** combined upload, registration beginning at line 708.

## 9. `wallet_username`

Returns the parent wallet ID, despite the username method name.

**Signature**

```text
obj.wallet_username()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.wallet_username()
print(result)
```

**Source:** combined upload, registration beginning at line 732.

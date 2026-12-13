# Grey Hack — SubWallet Intrinsics API Reference

## Overview

Subwallet operations require valid subwallet and computer helpers, access to the computer, and an active network connection.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Signatures use `obj` for the receiver. Usage examples refer to an existing valid `subwallet`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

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

**Usage**

```text
balance = subwallet.get_balance_subwallet()
if balance == null then
    print("No value returned.")
else
    print("Balance: " + balance)
end if
```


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


## 3. `get_info`

Returns stored information or a backend error string.

**Signature**

```text
obj.get_info()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Usage**

```text
accountInfo = subwallet.get_info()
if accountInfo == null then
    print("No value returned.")
else
    print("Subwallet information: " + accountInfo)
end if
```


## 4. `delete_subwallet`

Deletes the subwallet; returns backend Boolean outcome.

**Signature**

```text
obj.delete_subwallet()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.


## 5. `get_user`

Returns the subwallet username stored by the helper.

**Signature**

```text
obj.get_user()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Usage**

```text
accountUser = subwallet.get_user()
if accountUser == null then
    print("No value returned.")
else
    print("Subwallet user: " + accountUser)
end if
```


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


## 8. `last_transaction`

Returns the latest transaction as [destination account: string, amount: number, direction: number, date: string]. False if account or history missing. Direction codes and date format are not defined here.

**Signature**

```text
obj.last_transaction()
```

**Parameters**

No explicit arguments.

**Returns:** List, False; see shared receiver/argument handling above.

**Usage**

```text
transaction = subwallet.last_transaction()
if typeof(transaction) == "list" then
    print("Destination: " + transaction[0])
    print("Amount: " + transaction[1])
    print("Date: " + transaction[3])
else if transaction == false then
    print("No transaction history is available.")
else
    print("Transaction lookup returned no result.")
end if
```


## 9. `wallet_username`

Returns the parent wallet ID, despite the username method name.

**Signature**

```text
obj.wallet_username()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Usage**

```text
walletUser = subwallet.wallet_username()
if walletUser == null then
    print("No value returned.")
else
    print("Wallet username: " + walletUser)
end if
```


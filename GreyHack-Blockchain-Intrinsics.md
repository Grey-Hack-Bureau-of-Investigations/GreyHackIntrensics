# Grey Hack — Blockchain Intrinsics API Reference

> Source: decompiled `BlockchainIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid blockchain library helper, accessible computer and active network.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `delete_coin(coinName, user, password)` | True, string |
| `get_coin(coinName, user, password)` | Coin object, string |
| `get_coin_name(user, password)` | String |
| `coin_price(coinName)` | Number, string |
| `show_history(coinName)` | Backend result (unknown shape) |
| `amount_mined(coinName)` | Number, string |
| `login_wallet(user, password)` | Wallet object, string |
| `create_wallet(user, password)` | Wallet object, string |

## Shared validation and implementation notes

Valid blockchain library helper, accessible computer and active network.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `delete_coin`

Deletes an in-game coin using supplied credentials; backend errors returned.

**Signature**

```text
obj.delete_coin(coinName, user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |
| `user` | String | Required |
| `password` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `delete_coin: No internet access.`

**Source:** combined upload, registration beginning at line 1279.

## 2. `get_coin`

Authenticates to a coin and constructs a coin object on success.

**Signature**

```text
obj.get_coin(coinName, user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |
| `user` | String | Required |
| `password` | String | Required |

**Returns:** Coin object, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `get_coin: No internet access.`
- `get_coin: Incorrect user/password`

**Illustrative GreyScript usage**

```text
result = obj.get_coin("examplecoin", "user", "password")
print(result)
```

**Source:** combined upload, registration beginning at line 1309.

## 3. `get_coin_name`

Returns current player’s registered coin name if supplied credentials match.

**Signature**

```text
obj.get_coin_name(user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `user` | String | Required |
| `password` | String | Required |

**Returns:** String; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `get_coin_name: No internet access.`
- `get_coin_name: No currency has been found`
- `get_coin_name: Incorrect user/password`

**Source:** combined upload, registration beginning at line 1343.

## 4. `coin_price`

Returns coin price; negative backend value means missing coin.

**Signature**

```text
obj.coin_price(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Number, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `coin_price: No internet access.`
- `coin_price: Coin does not exist.`

**Source:** combined upload, registration beginning at line 1370.

## 5. `show_history`

Returns coin history directly from backend.

**Signature**

```text
obj.show_history(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Backend result (unknown shape); see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `show_history: No internet access.`

**Source:** combined upload, registration beginning at line 1391.

## 6. `amount_mined`

Returns mined amount; negative backend value means missing coin.

**Signature**

```text
obj.amount_mined(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Number, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `amount_mined: No internet access.`
- `amount_mined: Coin does not exist.`

**Source:** combined upload, registration beginning at line 1409.

## 7. `login_wallet`

Authenticates to an in-game wallet and constructs its object.

**Signature**

```text
obj.login_wallet(user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `user` | String | Required |
| `password` | String | Required |

**Returns:** Wallet object, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `login_wallet: No internet access.`
- `login_wallet: Account not found or incorrect password`

**Source:** combined upload, registration beginning at line 1429.

## 8. `create_wallet`

Creates wallet and returns its object. Username and password use filename validator, maximum 16 characters each; requires a bank account.

**Signature**

```text
obj.create_wallet(user, password)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `user` | String | Required |
| `password` | String | Required |

**Returns:** Wallet object, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `create_wallet: No internet access.`
- `Error: only alphanumeric allowed as name and password`
- `create_wallet: name and password cannot exceed the 16 character limit.`
- `Error: It is necessary to have a bank account to be able to create a wallet.`

**Source:** combined upload, registration beginning at line 1452.

# Grey Hack — Wallet Intrinsics API Reference

> Source: decompiled `WalletIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid wallet and computer helper, accessible computer and active network.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `list_coins()` | List of strings, string |
| `list_global_coins()` | List of strings |
| `get_balance(coinName)` | Number, string |
| `buy_coin(coinName, coin_amount, unit_price, subwalletUser)` | True, string |
| `sell_coin(coinName, coin_amount, unit_price, subwalletUser)` | True, string |
| `get_pending_trade(coinName)` | Backend result (unknown shape) |
| `cancel_pending_trade(coinName)` | Backend scalar (type unverified) |
| `get_global_offers(coinName)` | Backend result (unknown shape) |
| `show_nodes(coinName)` | Number, string |
| `get_pin()` | Backend scalar (type unverified) |
| `reset_password(newPassword)` | True, string |

## Shared validation and implementation notes

Valid wallet and computer helper, accessible computer and active network.

Shared diagnostic strings: `Unknown error: Unable to access to local computer`, `No internet access.`.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `list_coins`

Returns names of coins associated with the wallet.

**Signature**

```text
obj.list_coins()
```

**Parameters**

No explicit arguments.

**Returns:** List of strings, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: wallet does not exist/incorrect credentials.`

**Illustrative GreyScript usage**

```text
result = obj.list_coins()
print(result)
```

**Source:** combined upload, registration beginning at line 1029.

## 2. `list_global_coins`

Returns global coin names from database.

**Signature**

```text
obj.list_global_coins()
```

**Parameters**

No explicit arguments.

**Returns:** List of strings; see shared receiver/argument handling above.

**Illustrative GreyScript usage**

```text
result = obj.list_global_coins()
print(result)
```

**Source:** combined upload, registration beginning at line 1048.

## 3. `get_balance`

Returns wallet balance for selected currency; negative backend balance becomes an error.

**Signature**

```text
obj.get_balance(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Number, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: wallet does not exist/incorrect credentials.`
- `get_balance: wallet does not have coins in the selected currency`

**Illustrative GreyScript usage**

```text
result = obj.get_balance("examplecoin")
print(result)
```

**Source:** combined upload, registration beginning at line 1063.

## 4. `buy_coin`

Buys in-game coins using wallet and bank user; integer amount and unit price must be at least 1. Trims coin name and uses coin lock. Backend may append a registration information address.

**Signature**

```text
obj.buy_coin(coinName, coin_amount, unit_price, subwalletUser)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |
| `coin_amount` | Number | Required |
| `unit_price` | Number | Required |
| `subwalletUser` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `buy_coin: Invalid arguments`
- `sell_coin: coin amount and proposed price cannot be 0.`

**Source:** combined upload, registration beginning at line 1082.

## 5. `sell_coin`

Sells in-game coins; integer amount and price must be at least 1. Uses coin lock without the trimming seen in buy_coin.

**Signature**

```text
obj.sell_coin(coinName, coin_amount, unit_price, subwalletUser)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |
| `coin_amount` | Number | Required |
| `unit_price` | Number | Required |
| `subwalletUser` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `sell_coin: Invalid arguments`
- `sell_coin: coin amount and proposed price cannot be 0.`

**Source:** combined upload, registration beginning at line 1117.

## 6. `get_pending_trade`

Returns pending trade data directly from blockchain backend.

**Signature**

```text
obj.get_pending_trade(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Backend result (unknown shape); see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 1147.

## 7. `cancel_pending_trade`

Cancels pending trade for wallet and coin; wraps backend return value.

**Signature**

```text
obj.cancel_pending_trade(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Backend scalar (type unverified); see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 1160.

## 8. `get_global_offers`

Returns global trades directly from backend.

**Signature**

```text
obj.get_global_offers(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Backend result (unknown shape); see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 1173.

## 9. `show_nodes`

Returns mining node count; -2 maps to coin missing and -1 to wallet missing.

**Signature**

```text
obj.show_nodes(coinName)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coinName` | String | Required |

**Returns:** Number, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `show_nodes: coin does not exist`
- `show_nodes: wallet does not exist`

**Source:** combined upload, registration beginning at line 1185.

## 10. `get_pin`

Returns wallet PIN from backend; its concrete type is not shown.

**Signature**

```text
obj.get_pin()
```

**Parameters**

No explicit arguments.

**Returns:** Backend scalar (type unverified); see shared receiver/argument handling above.

**Source:** combined upload, registration beginning at line 1209.

## 11. `reset_password`

Resets wallet password; uses filename validator and 16-character maximum.

**Signature**

```text
obj.reset_password(newPassword)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `newPassword` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `reset_password: only alphanumeric characters are allowed as password`
- `reset_password: name and password cannot exceed the 16 character limit.`

**Source:** combined upload, registration beginning at line 1219.

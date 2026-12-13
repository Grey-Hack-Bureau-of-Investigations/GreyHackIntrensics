# Grey Hack — Wallet Intrinsics API Reference

## Overview

Wallet operations require valid wallet and computer helpers, access to the computer, and an active network connection.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Signatures use `obj` for the receiver. Usage examples refer to an existing valid `wallet`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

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

**Usage**

```text
ownedCoins = wallet.list_coins()
if typeof(ownedCoins) == "list" then
    if ownedCoins.len == 0 then print("The wallet has no coins.")
    for coinName in ownedCoins
        print(coinName)
    end for
else if ownedCoins == null then
    print("No response received.")
else
    print(ownedCoins)
end if
```


## 2. `list_global_coins`

Returns global coin names from database.

**Signature**

```text
obj.list_global_coins()
```

**Parameters**

No explicit arguments.

**Returns:** List of strings; see shared receiver/argument handling above.

**Usage**

```text
availableCoins = wallet.list_global_coins()
if typeof(availableCoins) == "list" then
    if availableCoins.len == 0 then print("No coins are listed.")
    for coinName in availableCoins
        print(coinName)
    end for
else if availableCoins == null then
    print("No response received.")
else
    print(availableCoins)
end if
```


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

**Usage**

```text
// Set coinName to a coin returned by wallet.list_coins().
balance = wallet.get_balance(coinName)
if balance == null then
    print("Balance unavailable.")
else
    print("Balance or account message: " + balance)
end if
```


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


## 10. `get_pin`

Returns wallet PIN from backend; its concrete type is not shown.

**Signature**

```text
obj.get_pin()
```

**Parameters**

No explicit arguments.

**Returns:** Backend scalar (type unverified); see shared receiver/argument handling above.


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


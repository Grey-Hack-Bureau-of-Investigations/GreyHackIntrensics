# Grey Hack — Coin Intrinsics API Reference

## Overview

Coin operations require valid coin and computer helpers, access to the computer, and an active network connection.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Signatures use `obj` for the receiver. Usage examples refer to an existing valid `coin`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `create_subwallet(walletID, pin, subWalletUser, subWalletPass)` | True, string |
| `set_address(address)` | True, string |
| `get_address()` | String |
| `transaction(subWalletOrig, subWalletDest, valAmount)` | True, string |
| `get_subwallet(subWalletUser)` | SubWallet object, string |
| `get_subwallets()` | List of SubWallet objects |
| `get_cycle_mining()` | Number |
| `set_cycle_mining(rateHours = 3)` | True, string |
| `get_reward()` | Number |
| `set_reward(coin_amount = 1)` | True, string |
| `get_mined_coins()` | Number |
| `reset_password_coin(newPassword)` | True, string |

## Shared validation and implementation notes

Valid coin and computer helper, accessible computer and active network.

Shared diagnostic strings: `Unknown error: Unable to access to local computer`, `error: No internet access.`.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `create_subwallet`

Creates a subwallet using wallet ID, PIN, username and password; delegates validation to blockchain backend.

**Signature**

```text
obj.create_subwallet(walletID, pin, subWalletUser, subWalletPass)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `walletID` | String | Required |
| `pin` | String | Required |
| `subWalletUser` | String | Required |
| `subWalletPass` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.


## 2. `set_address`

Sets coin address after resolving an IP or other router address; backend may return an error.

**Signature**

```text
obj.set_address(address)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `address` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.


## 3. `get_address`

Returns the configured coin address.

**Signature**

```text
obj.get_address()
```

**Parameters**

No explicit arguments.

**Returns:** String; see shared receiver/argument handling above.

**Usage**

```text
address = coin.get_address()
if address == null then
    print("No value returned.")
else
    print("Coin address: " + address)
end if
```


## 4. `transaction`

Transfers in-game coins between subwallets; amount converted to integer and must be at least 1. Uses a coin lock.

**Signature**

```text
obj.transaction(subWalletOrig, subWalletDest, valAmount)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `subWalletOrig` | String | Required |
| `subWalletDest` | String | Required |
| `valAmount` | Number | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: amount value cannot be less than 1`


## 5. `get_subwallet`

Looks up an existing subwallet and constructs its object.

**Signature**

```text
obj.get_subwallet(subWalletUser)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `subWalletUser` | String | Required |

**Returns:** SubWallet object, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `get_subwallet: The account does not exist`

**Usage**

```text
// Set username to the in-game subwallet account name.
subwallet = coin.get_subwallet(username)
if subwallet == null then
    print("Account lookup returned no result.")
else if typeof(subwallet) == "string" then
    print(subwallet)
else
    print("Subwallet information: " + subwallet.get_info())
end if
```


## 6. `get_subwallets`

Enumerates subwallets for this coin, preserving backend order.

**Signature**

```text
obj.get_subwallets()
```

**Parameters**

No explicit arguments.

**Returns:** List of SubWallet objects; see shared receiver/argument handling above.


## 7. `get_cycle_mining`

Returns configured mining cycle time.

**Signature**

```text
obj.get_cycle_mining()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
cycleHours = coin.get_cycle_mining()
if cycleHours == null then
    print("No value returned.")
else
    print("Mining cycle (hours): " + cycleHours)
end if
```


## 8. `set_cycle_mining`

Sets mining cycle in hours, integer conversion, range 1–2160 inclusive.

**Signature**

```text
obj.set_cycle_mining(rateHours = 3)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `rateHours` | Number | `3` |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `the mining cycle cannot exceed the maximum of 2160 hours`
- `the mining cycle cannot be less than 1 hour`


## 9. `get_reward`

Returns mining reward amount.

**Signature**

```text
obj.get_reward()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
reward = coin.get_reward()
if reward == null then
    print("No value returned.")
else
    print("Mining reward: " + reward)
end if
```


## 10. `set_reward`

Sets reward; raw numeric value cannot exceed 100,000,000 and integer conversion must be at least 1. Backend can report missing coin.

**Signature**

```text
obj.set_reward(coin_amount = 1)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `coin_amount` | Number | `1` |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Error: The reward cannot be less than 1 coin`
- `Error: Coin does not exist`


## 11. `get_mined_coins`

Returns total mined coins.

**Signature**

```text
obj.get_mined_coins()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
mined = coin.get_mined_coins()
if mined == null then
    print("No value returned.")
else
    print("Coins mined: " + mined)
end if
```


## 12. `reset_password_coin`

Resets coin password for current player. Uses filename validator and 16-character limit. Missing/non-string newPassword is not explicitly guarded after casting, so a null-reference failure is possible.

**Signature**

```text
obj.reset_password_coin(newPassword)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `newPassword` | String | Required |

**Returns:** True, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `reset_password: only alphanumeric characters are allowed as password`
- `reset_password: name and password cannot exceed the 16 character limit.`


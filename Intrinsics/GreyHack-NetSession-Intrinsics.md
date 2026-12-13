# Grey Hack — NetSession Intrinsics API Reference

## Overview

NetSession operations require a valid network-session helper. Calls return `null` if the receiver is missing or invalid.

Signatures use registered names and omit the implicit `self` receiver, a `GreyMap` handle. Signatures use `obj` for the receiver. Usage examples refer to an existing valid `session`. Object creation and public aliases are outside the scope of this reference.

Invalid receivers or arguments may return `null`. Delegated calls can throw exceptions. Check each method's return values to interpret error strings.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `dump_lib()` | MetaLib object |
| `get_num_users()` | Number |
| `get_num_portforward()` | Number |
| `get_num_conn_gateway()` | Number |
| `is_any_active_user()` | True or False |
| `is_root_active_user()` | True or False |
| `flood_connection()` | null |

## Shared validation and implementation notes

Valid network-session helper. Missing or invalid receiver returns null.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `dump_lib`

Constructs remote MetaLib object from session library, retaining session routing context.

**Signature**

```text
obj.dump_lib()
```

**Parameters**

No explicit arguments.

**Returns:** MetaLib object; see shared receiver/argument handling above.


## 2. `get_num_users`

Returns number of users on session computer.

**Signature**

```text
obj.get_num_users()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
userCount = session.get_num_users()
if userCount == null then
    print("No value returned.")
else
    print("Users: " + userCount)
end if
```


## 3. `get_num_portforward`

Counts router port entries pointing to session computer LAN IP.

**Signature**

```text
obj.get_num_portforward()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
ruleCount = session.get_num_portforward()
if ruleCount == null then
    print("No value returned.")
else
    print("Port forwarding rules: " + ruleCount)
end if
```


## 4. `get_num_conn_gateway`

Returns number of computers connected to gateway, as reported by LAN backend.

**Signature**

```text
obj.get_num_conn_gateway()
```

**Parameters**

No explicit arguments.

**Returns:** Number; see shared receiver/argument handling above.

**Usage**

```text
connectionCount = session.get_num_conn_gateway()
if connectionCount == null then
    print("No value returned.")
else
    print("Gateway connections: " + connectionCount)
end if
```


## 5. `is_any_active_user`

Resets computer cache and checks whether any user is active.

**Signature**

```text
obj.is_any_active_user()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Usage**

```text
activeUser = session.is_any_active_user()
if activeUser == null then
    print("Status unavailable.")
else if activeUser == true then
    print("A user is active.")
else if activeUser == false then
    print("No users are active.")
else
    print(activeUser)
end if
```


## 6. `is_root_active_user`

Resets computer cache and checks whether root is active.

**Signature**

```text
obj.is_root_active_user()
```

**Parameters**

No explicit arguments.

**Returns:** True or False; see shared receiver/argument handling above.

**Usage**

```text
activeRoot = session.is_root_active_user()
if activeRoot == null then
    print("Status unavailable.")
else if activeRoot == true then
    print("A root user is active.")
else if activeRoot == false then
    print("No root user is active.")
else
    print(activeRoot)
end if
```


## 7. `flood_connection`

Runs the simulated connection flooding operation, subject to in-game protections and server response. May block until stopped or cause a simulated reboot; prints status rather than returning success Boolean.

**Signature**

```text
obj.flood_connection()
```

**Parameters**

No explicit arguments.

**Returns:** null; see shared receiver/argument handling above.


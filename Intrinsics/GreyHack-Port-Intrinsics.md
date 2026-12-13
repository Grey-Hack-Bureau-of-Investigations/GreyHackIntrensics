# Grey Hack — Port Intrinsics API Reference

**Registered intrinsics:** 3

## Overview

This reference covers the registered intrinsic names used in Grey Hack. Where applicable, `self` is the receiver. Numeric flags are registered as numbers.

Public aliases and object binding are outside the scope of this reference. Delegated calls may define additional validation and return behavior.

## Quick reference

| Intrinsic | Description |
|---|---|
| `get_lan_ip()` | Return the LAN address associated with the port |
| `is_closed()` | Check whether the port is closed |
| `port_number()` | Return the external port number |

The source repeats this class three times; identical registrations are documented once.

## `get_lan_ip`

Return the LAN address associated with the port.


**Signature**

```text
get_lan_ip()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result(interpreter.hostData.GetPort(var2).lanIP);
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("self") is GreyMap var2))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_closed`

Check whether the port is closed.


**Signature**

```text
is_closed()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return !(context.interpreter as GreyInterpreter).hostData.GetPort(var4).isClosed ? Intrinsic.Result.False : Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("self") is GreyMap var4))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `port_number`

Return the external port number.


**Signature**

```text
port_number()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Implementation note:** Returns externalPort, not internalPort.

**Return paths (source expressions)**

```csharp
intrinsic3.code = (IntrinsicCode) ((context, partialResult) => context.GetVar("self") is GreyMap var5 ? new Intrinsic.Result((double) (context.interpreter as GreyInterpreter).hostData.GetPort(var5).externalPort) : Intrinsic.Result.Null);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

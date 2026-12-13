# Grey Hack — Port Intrinsics API Reference

**Source:** `PortIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 3  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `get_lan_ip()` | Return the LAN address associated with the port |
| `is_closed()` | Check whether the port is closed |
| `port_number()` | Return the external port number |

The source repeats this class three times; identical registrations are documented once.

## `get_lan_ip`

Return the LAN address associated with the port.

**Source:** uploaded text, starting at line 1507.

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

**Source:** uploaded text, starting at line 1517.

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

**Source:** uploaded text, starting at line 1525.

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

# Grey Hack — Router Intrinsics API Reference

**Source:** `RouterIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 12  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `public_ip()` | Return public IP |
| `essid_name()` | Return ESSID |
| `bssid_name()` | Return BSSID |
| `local_ip()` | Return local IP |
| `net_speed()` | Return network speed |
| `firewall_rules()` | Return firewall rules |
| `kernel_version()` | Return kernel version |
| `devices_lan_ip()` | List LAN device addresses |
| `device_ports(address)` | List device ports |
| `ping_port(port)` | Retrieve port object |
| `port_info(port)` | Return port service/version information |
| `used_ports()` | List used ports |

## `public_ip`

Return public IP.

**Source:** uploaded text, starting at line 3171.

**Signature**

```text
public_ip()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(helperRouter.publicIp.ToString());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var2)
if (helperRouter != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `essid_name`

Return ESSID.

**Source:** uploaded text, starting at line 3183.

**Signature**

```text
essid_name()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(helperRouter.GetEssid());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var4)
if (helperRouter != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `bssid_name`

Return BSSID.

**Source:** uploaded text, starting at line 3195.

**Signature**

```text
bssid_name()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(helperRouter.GetBssid());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var6)
if (helperRouter != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `local_ip`

Return local IP.

**Source:** uploaded text, starting at line 3207.

**Signature**

```text
local_ip()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(helperRouter.localIp.ToString());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var8)
if (helperRouter != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `net_speed`

Return network speed.

**Source:** uploaded text, starting at line 3219.

**Signature**

```text
net_speed()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((double) router.GetNetworkLan().netSpeed);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var10)
if (router != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `firewall_rules`

Return firewall rules.

**Source:** uploaded text, starting at line 3233.

**Signature**

```text
firewall_rules()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) result);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var12)
if (router != null)
if (device != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `kernel_version`

Return kernel version.

**Source:** uploaded text, starting at line 3263.

**Signature**

```text
kernel_version()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(library.GetStrVersion());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var14)
if (router != null)
if (archivo != null && archivo.IsBinario() && archivo.IsTypeFile(FileSystem.Fichero.TypeFile.Library))
if (library.IsValidLibrary(archivo, "kernel_router.so"))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `devices_lan_ip`

List LAN device addresses.

**Source:** uploaded text, starting at line 3283.

**Signature**

```text
devices_lan_ip()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) new ValList(values));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var16)
if (router != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `device_ports`

List device ports.

**Source:** uploaded text, starting at line 3301.

**Signature**

```text
device_ports(address)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `address` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("device_ports: Invalid arguments");
return Intrinsic.Result.Null;
return new Intrinsic.Result($"device_ports: {str} is unreachable");
return new Intrinsic.Result((Value) result);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var17 != null && var18 != null)
if (string.IsNullOrEmpty(str))
if (router != null)
if (flag && !mainRouter.GetComputersIPs().Contains(str))
if (!networkLan.Ping(lanPcIp, str))
if (puertos != null)
if (ip.IsLanIp() || puertos.allPorts[index].isVisible)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `ping_port`

Retrieve port object.

**Source:** uploaded text, starting at line 3343.

**Signature**

```text
ping_port(port)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `port` | Number | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) interpreter.CreatePort(puertoInfoRouter, interpreter.hostData));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var19 != null && var20 != null)
if (router != null)
if (puertoInfoRouter != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `port_info`

Return port service/version information.

**Source:** uploaded text, starting at line 3364.

**Signature**

```text
port_info(port)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `port` | Object / map | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(hostData.GetRouter(var23).GetPortVersion(port));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("port") is GreyMap var24)
if (hostData != null)
if (port != null && context.GetVar("self") is GreyMap var23)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `used_ports`

List used ports.

**Source:** uploaded text, starting at line 3381.

**Signature**

```text
used_ports()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) result);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.GetVar("self") is GreyMap var26)
if (router != null)
if (puertos.allPorts[index].isVisible)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

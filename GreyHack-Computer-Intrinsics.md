# Grey Hack — Computer Intrinsics API Reference

**Source:** `ComputerIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 23  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `get_ports()` | List port objects |
| `is_network_active()` | Check network connectivity |
| `get_name()` | Return machine name |
| `reboot(safeMode = 0.0)` | Reboot computer |
| `active_net_card()` | Return active network card |
| `network_gateway()` | Return gateway |
| `show_procs()` | Return formatted process listing |
| `close_program(PID)` | Close a process by PID |
| `lan_ip()` | Return LAN IP |
| `public_ip_pc()` | Return public IP |
| `File(path)` | Get filesystem resource handle |
| `change_password(user, password)` | Change user password |
| `groups(username)` | Return user groups |
| `create_group(username, groupname)` | Add user to group |
| `delete_group(username, groupname)` | Remove user from group |
| `create_user(user, password)` | Create user |
| `delete_user(user, removeHome = 0.0)` | Delete user |
| `network_devices()` | Return network device listing |
| `wifi_networks(net_device)` | List visible wireless networks |
| `connect_wifi(net_device, bssid, essid, password)` | Connect wireless interface |
| `connect_ethernet(net_device, address, gateway)` | Configure Ethernet connection |
| `touch(path, nameFile)` | Create a file |
| `create_folder(path, nameFolder = "newFolder")` | Create a folder |

## `get_ports`

List port objects.

**Source:** uploaded text, starting at line 2376.

**Signature**

```text
get_ports()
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
if (var != null)
if (computer != null)
if (puertos.allPorts[index].isVisible)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_network_active`

Check network connectivity.

**Source:** uploaded text, starting at line 2399.

**Signature**

```text
is_network_active()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return computer != null && computer.GetComputer().IsNetworkActive(interpreter) ? Intrinsic.Result.True : Intrinsic.Result.False;
```

**Validation and control-flow checks**

```csharp
if (var == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_name`

Return machine name.

**Source:** uploaded text, starting at line 2410.

**Signature**

```text
get_name()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(computer.GetComputer().GetNombreMaquina());
return new Intrinsic.Result("Unknown");
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `reboot`

Reboot computer.

**Source:** uploaded text, starting at line 2423.

**Signature**

```text
reboot(safeMode = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `safeMode` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("Error: unable to call reboot from a Terminal started automatically from /etc/init.d");
throw new RuntimeException("reboot: unable to use this method in encryption configuration");
return new Intrinsic.Result("Permission denied. Only root or users in the root group can execute this command.");
return new Intrinsic.Result("Error: unable to restart in safe mode on remote computers.");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var1 != null && var2 != null)
if (interpreter.fromInitd)
if (interpreter.hostData.IsPendingSshSec())
if (computer1 != null)
if (!user.IsRoot() && !user.grupos.Contains("root"))
if (computer1.GetComputerID().Equals(interpreter.GetPlayerComputerID()))
if (var2.BoolValue())
if (computer2.isPlayer)
if (interpreter.GetHostComputerID().Equals(computer1.GetComputerID()))
```

**Selected side effects / delegated operations**

```csharp
interpreter.SendData(messageClient);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `active_net_card`

Return active network card.

**Source:** uploaded text, starting at line 2475.

**Signature**

```text
active_net_card()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(computer.GetComputer().GetConfigOS().GetActiveNetCard().ToString());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `network_gateway`

Return gateway.

**Source:** uploaded text, starting at line 2488.

**Signature**

```text
network_gateway()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(computer.GetComputer().GetGateway());
return new Intrinsic.Result("0.0.0.0");
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `show_procs`

Return formatted process listing.

**Source:** uploaded text, starting at line 2501.

**Signature**

```text
show_procs()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
HelperScript.HelperValComputer helperValComputer = !hostData.IsPendingSshSec() ? hostData.GetComputer(var) : throw new RuntimeException("show_procs: unable to use this method in encryption configuration");
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (helperValComputer != null)
if (!computer.IsSpawnedByPlayer())
if (!computer.IsRouter())
if (persona.IsLogged() && !persona.npcInfo.IsDeadOrFired())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `close_program`

Close a process by PID.

**Source:** uploaded text, starting at line 2538.

**Signature**

```text
close_program(PID)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `PID` | Number | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("Permission denied. Process protected.");
return Intrinsic.Result.False;
return new Intrinsic.Result($"Permission denied. PID {PID.ToString()} belongs to user <b>{proceso.nombreUser}</b>");
return new Intrinsic.Result("Permission denied. Process protected.");
return new Intrinsic.Result("Unable to close this process. The process belongs to this script.");
return Intrinsic.Result.True;
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var3 != null && var4 != null)
if (computer3 != null)
if (PID >= 12000)
if (proceso == null)
if (!shellUser.Equals("root") && !proceso.nombreUser.Equals(shellUser))
if (proceso.isProtected)
if (flag && PID == interpreter.PID)
if (PID == hostData.subPID && proceso.isScript && proceso.playerID == interpreter.GetPlayerID() && proceso.remotePID == interpreter.terminalPID)
if (flag && PID == interpreter.terminalPID)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `lan_ip`

Return LAN IP.

**Source:** uploaded text, starting at line 2583.

**Signature**

```text
lan_ip()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(computer.GetComputer().GetLocalIP());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `public_ip_pc`

Return public IP.

**Source:** uploaded text, starting at line 2596.

**Signature**

```text
public_ip_pc()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(computer.GetComputer().GetPublicIP());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `File`

Get filesystem resource handle.

**Source:** uploaded text, starting at line 2609.

**Signature**

```text
File(path)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("File: Invalid arguments");
return Intrinsic.Result.Null;
return new Intrinsic.Result((Value) interpreter.CreateFile(fichero, computer5, interpreter.hostData));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var5 != null)
if (var6 == null || string.IsNullOrEmpty(var6.value))
if (computer5 != null)
if (strArray.Length == 1 || strArray[0].Length > 0)
if (computer6.GetUser(computer5.GetShellUser()) == null)
if (fichero != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `change_password`

Change user password.

**Source:** uploaded text, starting at line 2639.

**Signature**

```text
change_password(user, password)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `user` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("change_password: Invalid arguments");
return new Intrinsic.Result("Error: only alphanumeric allowed as password.");
return new Intrinsic.Result("Error: the password cannot exceed the limit of 15 characters.");
return new Intrinsic.Result("Denied. Only root user can execute this command.");
return new Intrinsic.Result($"user {str} does not exist");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var7 != null && var8 != null && var9 != null)
if (string.IsNullOrEmpty(var8.value))
if (!OS.IsAlphaNumeric(var9.value))
if (var9.value.Length > 15)
if (computer7 != null)
if (!computer7.GetShellUser().Equals("root"))
if (user == null)
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(computer8);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `groups`

Return user groups.

**Source:** uploaded text, starting at line 2678.

**Signature**

```text
groups(username)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `username` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("groups: Invalid arguments");
return new Intrinsic.Result($"Error: user {nombreUser} does not exist.");
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var10 != null && var11 != null)
if (string.IsNullOrEmpty(var11.value))
if (computer != null)
if (user == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `create_group`

Add user to group.

**Source:** uploaded text, starting at line 2704.

**Signature**

```text
create_group(username, groupname)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `username` | String | Required / no explicit default |
| `groupname` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("create_group: Invalid arguments");
return new Intrinsic.Result("groupname cannot exceed the 15 character limit.");
return new Intrinsic.Result("Error: only alphanumeric allowed as user and group names.");
return new Intrinsic.Result("Denied. Only root user can execute this command.");
return new Intrinsic.Result($"Error: user {str} does not exist.");
return Intrinsic.Result.True;
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var12 != null && var13 != null && var14 != null)
if (string.IsNullOrEmpty(str) || string.IsNullOrEmpty(username))
if (username.Length > 15)
if (!OS.IsAlphaNumeric(str) || !OS.IsAlphaNumeric(username))
if (computer9 != null)
if (!computer9.GetShellUser().Equals("root"))
if (!computer10.ExisteUser(str))
if (user.grupos.Contains(username))
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncUsers(computer10);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `delete_group`

Remove user from group.

**Source:** uploaded text, starting at line 2741.

**Signature**

```text
delete_group(username, groupname)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `username` | String | Required / no explicit default |
| `groupname` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("delete_group: Invalid arguments");
return new Intrinsic.Result("Denied. Only root user can execute this command.");
return new Intrinsic.Result($"Error: user {var17?.ToString()} does not exist.");
return new Intrinsic.Result($"Error: group {var16?.ToString()} not found in user {var17?.ToString()}");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var15 != null && var16 != null && var17 != null)
if (string.IsNullOrEmpty(var17.value) || string.IsNullOrEmpty(var16.value))
if (computer11 != null)
if (!computer11.GetShellUser().Equals("root"))
if (!computer12.ExisteUser(var17.ToString()))
if (!computer12.GetUser(var17.ToString()).RemoveGroup(var16.ToString()))
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncUsers(computer12);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `create_user`

Create user.

**Source:** uploaded text, starting at line 2770.

**Signature**

```text
create_user(user, password)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `user` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("create_user: Invalid arguments");
return new Intrinsic.Result("username cannot exceed the 15 character limit.");
return new Intrinsic.Result("password cannot exceed the 15 character limit.");
return new Intrinsic.Result("Error: only alphanumeric allowed as user name and password.");
return new Intrinsic.Result("Denied. Only root user can execute this command.");
return new Intrinsic.Result(resultStr);
return new Intrinsic.Result("Denied. Maximum number of registered users reached.");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var18 != null && var19 != null && var20 != null)
if (string.IsNullOrEmpty(str))
if (str.Length > 15)
if (passwordUser.Length > 15)
if (!OS.IsAlphaNumeric(str) || !OS.IsAlphaNumeric(var20.value))
if (computer13 != null)
if (!computer13.GetShellUser().Equals("root"))
if (!string.IsNullOrEmpty(resultStr))
if (computer14.GetNumUsers() >= 16 /*0x10*/)
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(computer14);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `delete_user`

Delete user.

**Source:** uploaded text, starting at line 2816.

**Signature**

```text
delete_user(user, removeHome = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `user` | String | Required / no explicit default |
| `removeHome` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("delete_user: Invalid arguments");
return new Intrinsic.Result("Denied. Only root user can execute this command.");
return new Intrinsic.Result($"can't delete user. {nombreUser} does not exist");
return new Intrinsic.Result("the root user can't be deleted.");
return new Intrinsic.Result("sorry, at the moment that account can't be deleted.");
return new Intrinsic.Result($"user {nombreUser} not found.");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var21 != null && var22 != null && var23 != null)
if (string.IsNullOrEmpty(var22.value))
if (computer15 != null)
if (!computer15.GetShellUser().Equals("root"))
if (user == null)
if (user.nombreUsuario.Equals("root"))
if (!user.isDeletable)
if (!computer16.DeleteUser(nombreUser, var23.BoolValue()))
if (computer16.GetFileSystem().GetCarpeta("/home") != null)
if (computer16.GetFileSystem().GetCarpeta("/etc") != null)
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(computer16);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `network_devices`

Return network device listing.

**Source:** uploaded text, starting at line 2860.

**Signature**

```text
network_devices()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (computer != null)
if (networkDevices[index].isWifi)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `wifi_networks`

List visible wireless networks.

**Source:** uploaded text, starting at line 2894.

**Signature**

```text
wifi_networks(net_device)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `net_device` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result($"wifi_networks: {var25?.ToString()} not found.");
return new Intrinsic.Result($"wifi_networks: {var25?.ToString()} is not a wifi card.");
return new Intrinsic.Result("wifi_networks: wifi card is disabled");
return new Intrinsic.Result((Value) new ValList(values));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var24 != null && var25 != null)
if (computer17 != null && idName.Length >= 4)
if (networkDevice == null)
if (!networkDevice.isWifi)
if (computer18.GetConfigOS().GetActiveNetCard() == ConfigOS.ActiveNetCard.NONE)
if (networkLan == null || networkLan.FindRouterID(routerNodeList[index].GetRouterID()) != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `connect_wifi`

Connect wireless interface.

**Source:** uploaded text, starting at line 2935.

**Signature**

```text
connect_wifi(net_device, bssid, essid, password)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `net_device` | String | Required / no explicit default |
| `bssid` | String | Required / no explicit default |
| `essid` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("connect_wifi: permission denied. Guest users can not execute this method");
return new Intrinsic.Result("connect_wifi: wifi configuration is currently unavailable on this device.");
return new Intrinsic.Result("connect_wifi: Network device not found");
return new Intrinsic.Result("connect_wifi: Only wifi cards are supported");
return new Intrinsic.Result("connect_wifi: You must wait a moment before reconnecting to another network.");
return new Intrinsic.Result("Can't connect. Incorrect password.");
return Intrinsic.Result.True;
return new Intrinsic.Result($"Can't connect. Router not found. Bssid: {var28?.ToString()}. Essid: {var29?.ToString()}");
return new Intrinsic.Result("connect_wifi: rented computers cannot connect to another network.");
return new Intrinsic.Result("can't connect: the remote server has been temporarily disabled due to non-payment");
return new Intrinsic.Result("Can't connect. Target is out of reach.");
return new Intrinsic.Result("Can't connect. Incorrect password.");
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var26 != null && var27 != null && var28 != null && var29 != null && var30 != null)
if (computer19 != null)
if (computer19.GetShellUser().Equals("guest"))
if (computer20.IsSmartPhone())
if (networkDevice == null)
if (!networkDevice.isWifi)
if (switchConnWatch.IsRunning && switchConnWatch.ElapsedMilliseconds < 1000L)
if (networkLan1 != null)
if (routerLan != null)
if (lanRouter != null)
if (!lanRouter.GetPassword().Equals(var30.ToString()))
if (router == null)
if (computer20.GetConfigOS().isRented && !computer20.GetPublicIP().Equals(router.GetPublicIP()))
if (networkLan2 != null && networkLan2.disabledNetwork)
if (!PlayerUtils.IsInRange(computer20, router.GetPublicIP(), interpreter))
if (!router.GetPassword().Equals(var30.ToString()))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `connect_ethernet`

Configure Ethernet connection.

**Source:** uploaded text, starting at line 3004.

**Signature**

```text
connect_ethernet(net_device, address, gateway)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `net_device` | String | Required / no explicit default |
| `address` | String | Required / no explicit default |
| `gateway` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("connect_ethernet: Invalid arguments");
return new Intrinsic.Result("connect_ethernet: No internet connection");
return new Intrinsic.Result("connect_ethernet: unknown error: unable to retrieve current computer");
return new Intrinsic.Result("connect_ethernet: permission denied. Guest users can not execute this method");
return new Intrinsic.Result("Error: Invalid IP address");
return new Intrinsic.Result("Error: invalid gateway");
return new Intrinsic.Result("Error: the IP address and the gateway must belong to the same subnet");
return new Intrinsic.Result("connect_ethernet: Network device not found");
return new Intrinsic.Result("connect_ethernet: Only ethernet cards are supported");
return new Intrinsic.Result("connect_ethernet: You must wait a moment before reconnecting to another network.");
return Intrinsic.Result.Null;
return new Intrinsic.Result(resultStr);
```

**Validation and control-flow checks**

```csharp
if (var32 == null || var33 == null || var34 == null || var31 == null)
if (!interpreter.GetPlayerComputer().IsNetworkActive(interpreter))
if (computer21 == null)
if (computer21.GetShellUser().Equals("guest"))
if (!IP.IsValidIP(str1))
if (!IP.IsValidIP(str2))
if (!IP.IsSameSubnet(str1, str2))
if (networkDevice == null)
if (networkDevice.isWifi)
if (switchConnWatch.IsRunning && switchConnWatch.ElapsedMilliseconds < 1000L)
if (mainRouter == null)
if (string.IsNullOrEmpty(resultStr) && computer22.isPlayer)
```

**Selected side effects / delegated operations**

```csharp
interpreter.SendData(messageClient);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `touch`

Create a file.

**Source:** uploaded text, starting at line 3060.

**Signature**

```text
touch(path, nameFile)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | Required / no explicit default |
| `nameFile` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("touch: unable to use this method in encryption configuration");
return new Intrinsic.Result("Error: invalid path");
return new Intrinsic.Result("Error: nameFile must be string");
return new Intrinsic.Result("Error: only alphanumeric allowed as file name.");
return new Intrinsic.Result("Error: name cannot exceed the limit of 128 characters.");
return new Intrinsic.Result("touch: path too large");
return new Intrinsic.Result("Error: invalid path");
return new Intrinsic.Result("The file already exists");
return !string.IsNullOrEmpty(resultStr) ? new Intrinsic.Result(resultStr) : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostData.IsPendingSshSec())
if (var35 == null)
if (var36 == null)
if (!OS.IsValidFileName(str4))
if (str4.Length > 128 /*0x80*/)
if (var37 != null)
if (Path.ReachedMaxFolders(str3))
if (!OS.IsValidPath(str3))
if (computer23 != null)
if (computer24.GetFileSystem().GetFichero($"{str3}/{str4}".Replace("//", "/")) != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `create_folder`

Create a folder.

**Source:** uploaded text, starting at line 3105.

**Signature**

```text
create_folder(path, nameFolder = "newFolder")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | Required / no explicit default |
| `nameFolder` | String | `"newFolder"` |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("create_folder: unable to use this method in encryption configuration");
return new Intrinsic.Result("create_folder: Invalid arguments");
return new Intrinsic.Result("Error: only alphanumeric allowed as folder name.");
return new Intrinsic.Result("Error: name cannot exceed the limit of 128 characters.");
return new Intrinsic.Result("create_folder: path too large");
return new Intrinsic.Result("Error: invalid path");
return !string.IsNullOrEmpty(resultStr) ? new Intrinsic.Result(resultStr) : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (interpreter.hostData.IsPendingSshSec())
if (var39 == null || var40 == null)
if (!OS.IsValidFileName(str))
if (str.Length > 128 /*0x80*/)
if (var38 != null)
if (Path.ReachedMaxFolders(path))
if (!OS.IsValidPath(path))
if (computer25 != null)
if (strArray.Length == 1 || strArray[0].Length > 0)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

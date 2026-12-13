# Grey Hack — Player Intrinsics API Reference

**Source:** `PlayerIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 30  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `typeof(type_object)` | Return runtime type name |
| `get_router(address = "")` | Get router handle |
| `get_switch(address)` | Get switch handle |
| `nslookup(address)` | Resolve a unique hostname |
| `active_user()` | Return active username |
| `home_dir()` | Return home directory |
| `current_path()` | Return current directory |
| `launch_path()` | Return launch directory |
| `mail_login(user, password)` | Log in to in-game mail |
| `get_shell(user = "", password = "")` | Get shell handle |
| `get_custom_object()` | Create custom object |
| `get_abs_path(path, basePath = "")` | Resolve absolute path |
| `cd(path = "")` | Change current directory |
| `user_input(inputMsg = "", isPassword = 0.0, anyKey = 0.0, addToHistory = 0.0, echo = 1.0)` | Wait for user input |
| `poll_input()` | Poll user input |
| `include_lib(libPath)` | Load a supported game library |
| `exit(msg = "")` | Exit program |
| `user_mail_address()` | Return user email address |
| `user_bank_number()` | Return user bank account number |
| `whois(address)` | Return IP registration information |
| `command_info(keyCommand)` | Return command manual entry |
| `clear_screen()` | Clear screen |
| `program_path()` | Return program path |
| `format_columns(output_str)` | Format columns |
| `current_date()` | Return in-game date |
| `is_lan_ip(address)` | Check LAN IP |
| `parent_path(path)` | Return parent path |
| `is_valid_ip(ipAddress)` | Validate IP address |
| `get_ctf(user, password, eventName)` | Get CTF event object |
| `reset_ctf_password(new_password)` | Reset CTF account password |

## `typeof`

Return runtime type name.

**Source:** uploaded text, starting at line 3440.

**Signature**

```text
typeof(type_object)
```

| Parameter | Type | Default |
|---|---|---|
| `type_object` | Value (converted as needed) | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("null");
return new Intrinsic.Result(resultStr);
```

**Validation and control-flow checks**

```csharp
if (var == null)
if (var is ValString)
else if (var is ValList)
else if (var is ValMap)
else if (var is ValNumber)
else if (var is ValFunction)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_router`

Get router handle.

**Source:** uploaded text, starting at line 3464.

**Signature**

```text
get_router(address = "")
```

| Parameter | Type | Default |
|---|---|---|
| `address` | String | `""` |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("get_router: No internet connection");
return Intrinsic.Result.Null;
throw new RuntimeException("An error has occurred in the local network system.\n" + str1);
return new Intrinsic.Result((Value) interpreter.CreateRouter(hostComputer.GetRouter(), interpreter.hostData));
return Intrinsic.Result.Null;
return new Intrinsic.Result((Value) interpreter.CreateRouter(lanRouter, interpreter.hostData));
return new Intrinsic.Result((Value) interpreter.CreateRouter(router, interpreter.hostData));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("address") is ValString var2))
if (!interpreter.GetPlayerComputer().IsNetworkActive(interpreter))
if (!hostComputer.IsNetworkActive(interpreter))
if (!string.IsNullOrEmpty(str1))
if (IP.IsValidIP(str2) || string.IsNullOrEmpty(str2))
if (string.IsNullOrEmpty(str2))
if (ip.IsLanIp())
if (device == null || !device.IsDevice())
if (router != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_switch`

Get switch handle.

**Source:** uploaded text, starting at line 3501.

**Signature**

```text
get_switch(address)
```

| Parameter | Type | Default |
|---|---|---|
| `address` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return new Intrinsic.Result((Value) interpreter.CreateRouter(lanRouter, interpreter.hostData));
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("address") is ValString var4) || !IP.IsValidIP(var4.value))
if (!new IP(str).IsLanIp())
if (device == null || !device.IsDevice() || !device.GetDevice().IsSwitch())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `nslookup`

Resolve a unique hostname.

**Source:** uploaded text, starting at line 3519.

**Signature**

```text
nslookup(address)
```

| Parameter | Type | Default |
|---|---|---|
| `address` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
intrinsic4.code = (IntrinsicCode) ((context, partialResult) => !(context.GetVar("address") is ValString var5) || string.IsNullOrEmpty(var5.value) ? new Intrinsic.Result("nslookup: Invalid arguments") : new Intrinsic.Result(IpGenerator.UniqueNameToIP(var5.value)));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `active_user`

Return active username.

**Source:** uploaded text, starting at line 3523.

**Signature**

```text
active_user()
```


**Return paths (source expressions)**

```csharp
Intrinsic.Create("active_user").code = (IntrinsicCode) ((context, partialResult) => new Intrinsic.Result(((GreyInterpreter) context.interpreter).activeUser));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `home_dir`

Return home directory.

**Source:** uploaded text, starting at line 3524.

**Signature**

```text
home_dir()
```


**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(activeUser.Equals("root") ? "/root" : "/home/" + activeUser);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `current_path`

Return current directory.

**Source:** uploaded text, starting at line 3529.

**Signature**

```text
current_path()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Implementation note:** Although self is registered, the implementation reads the interpreter currentPath.

**Return paths (source expressions)**

```csharp
intrinsic5.code = (IntrinsicCode) ((context, partialResult) => new Intrinsic.Result(((GreyInterpreter) context.interpreter).currentPath));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `launch_path`

Return launch directory.

**Source:** uploaded text, starting at line 3532.

**Signature**

```text
launch_path()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Implementation note:** Although self is registered, the implementation reads the interpreter launchPath.

**Return paths (source expressions)**

```csharp
intrinsic6.code = (IntrinsicCode) ((context, partialResult) => new Intrinsic.Result(((GreyInterpreter) context.interpreter).launchPath));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `mail_login`

Log in to in-game mail.

**Source:** uploaded text, starting at line 3535.

**Signature**

```text
mail_login(user, password)
```

| Parameter | Type | Default |
|---|---|---|
| `user` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("mail_login: Invalid account name.");
Computer computer = !interpreter.hostData.IsPendingSshSec() ? interpreter.GetHostComputer() : throw new RuntimeException("mail_login: unable to use this method in encryption configuration");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("mail_login: No internet access.");
return !string.IsNullOrEmpty(salida) ? new Intrinsic.Result(salida) : new Intrinsic.Result((Value) interpreter.CreateMetaMail(computer.GetID(), interpreter.hostData, interpreter.activeUser, mailAccount));
```

**Validation and control-flow checks**

```csharp
if (var6 == null || var7 == null)
if (strArray.Length != 2 || string.IsNullOrEmpty(strArray[0]) || string.IsNullOrEmpty(strArray[1]))
if (computer == null)
if (!computer.IsNetworkActive(interpreter))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_shell`

Get shell handle.

**Source:** uploaded text, starting at line 3558.

**Signature**

```text
get_shell(user = "", password = "")
```

| Parameter | Type | Default |
|---|---|---|
| `user` | Not explicitly established | `""` |
| `password` | Not explicitly established | `""` |

**Implementation note:** Both arguments default to empty strings.

**Return paths (source expressions)**

```csharp
Computer remoteComputer = !interpreter.hostData.IsPendingSshSec() ? interpreter.GetHostComputer() : throw new RuntimeException("get_shell: unable to use this method in encryption configuration");
return Intrinsic.Result.Null;
return new Intrinsic.Result("get_shell: Invalid arguments");
return new Intrinsic.Result((Value) interpreter.CreateShell(interpreter.hostData, remoteComputer, activeUser, interpreter.GetStartNumBounces(), interpreter.GetLastPrevBounceIP()));
return new Intrinsic.Result((Value) interpreter.CreateShell(interpreter.hostData, remoteComputer, str, interpreter.GetStartNumBounces(), interpreter.GetLastPrevBounceIP()));
return accountDisabled ? new Intrinsic.Result(TranslationManager.GetText("ACCOUNT_DISABLED")) : Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (remoteComputer == null)
if (local1 == null || local2 == null)
if (string.IsNullOrEmpty(str) && string.IsNullOrEmpty(pass))
if (remoteComputer.ValidateUserPass(str, pass, out accountDisabled))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_custom_object`

Create custom object.

**Source:** uploaded text, starting at line 3582.

**Signature**

```text
get_custom_object()
```


**Return paths (source expressions)**

```csharp
return !interpreter.hostData.IsPendingSshSec() ? new Intrinsic.Result((Value) interpreter.CreateCustomObject(interpreter.hostData)) : throw new RuntimeException("get_custom_object: unable to use this method in encryption configuration");
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_abs_path`

Resolve absolute path.

**Source:** uploaded text, starting at line 3590.

**Signature**

```text
get_abs_path(path, basePath = "")
```

| Parameter | Type | Default |
|---|---|---|
| `path` | String | Required / no explicit default |
| `basePath` | String | `""` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("get_abs_path: Invalid arguments");
return new Intrinsic.Result("get_abs_path: path too large");
return new Intrinsic.Result("get_abs_path: basePath too large");
return new Intrinsic.Result(PlayerUtils.GetAbsolutePath(var8.value, currentFolder, interpreter.activeUser));
```

**Validation and control-flow checks**

```csharp
if (var8 == null || var9 == null)
if (var8.value.Length > 1024 /*0x0400*/)
if (var9.value.Length > 64 /*0x40*/)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `cd`

Change current directory.

**Source:** uploaded text, starting at line 3608.

**Signature**

```text
cd(path = "")
```

| Parameter | Type | Default |
|---|---|---|
| `path` | String | `""` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("cd: Invalid arguments");
Computer computer = !interpreter.hostData.IsPendingSshSec() ? interpreter.GetHostComputer() : throw new RuntimeException("cd: unable to use this method in encryption configuration");
return new Intrinsic.Result("Error: No such file or directory");
return new Intrinsic.Result("Error: permission denied");
return new Intrinsic.Result("");
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("path") is ValString var11))
if (computer.GetFileSystem().GetCarpeta(interpreter.currentPath) == null)
if (carpeta == null)
if (!carpeta.TienePermisoEjecucion(user))
if (lastVm != null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.SendData(messageClient);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `user_input`

Wait for user input.

**Source:** uploaded text, starting at line 3637.

**Signature**

```text
user_input(inputMsg = "", isPassword = 0.0, anyKey = 0.0, addToHistory = 0.0, echo = 1.0)
```

| Parameter | Type | Default |
|---|---|---|
| `inputMsg` | String | `""` |
| `isPassword` | Number | `0.0` |
| `anyKey` | Number | `0.0` |
| `addToHistory` | Number | `0.0` |
| `echo` | Number | `1.0` |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
throw new RuntimeException("user_input: unable to use this method in encryption configuration");
return new Intrinsic.Result("user_input: Invalid arguments");
return new Intrinsic.Result(interpreter.WaitInput(msgInput, var13.BoolValue(), var14.BoolValue(), var15.BoolValue(), var16.BoolValue()));
```

**Validation and control-flow checks**

```csharp
if (hostData == null)
if (hostData.IsPendingSshSec())
if (var12 == null || var13 == null || var14 == null || var15 == null || var16 == null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.RemoveScriptLimit();
return new Intrinsic.Result(interpreter.WaitInput(msgInput, var13.BoolValue(), var14.BoolValue(), var15.BoolValue(), var16.BoolValue()));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `poll_input`

Poll user input.

**Source:** uploaded text, starting at line 3663.

**Signature**

```text
poll_input()
```


**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
throw new RuntimeException("poll_input: unable to use this method in encryption configuration");
return new Intrinsic.Result(interpreter.PollInput());
```

**Validation and control-flow checks**

```csharp
if (hostData == null)
if (hostData.IsPendingSshSec())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `include_lib`

Load a supported game library.

**Source:** uploaded text, starting at line 3673.

**Signature**

```text
include_lib(libPath)
```

| Parameter | Type | Default |
|---|---|---|
| `libPath` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("include_lib: Invalid arguments");
return new Intrinsic.Result((Value) interpreter.CreateService(id, library.GetIdLib(), interpreter.hostData, activeUser));
return new Intrinsic.Result((Value) interpreter.CreateBlockchainLib(id, interpreter.hostData, activeUser));
return new Intrinsic.Result((Value) interpreter.CreateSmartAppliance(id, interpreter.hostData, activeUser));
return new Intrinsic.Result((Value) interpreter.CreateAptLib(id, interpreter.hostData, activeUser));
return new Intrinsic.Result((Value) interpreter.CreateMetaXploitLib(id, interpreter.hostData, library.GetVersion(), activeUser));
return new Intrinsic.Result((Value) interpreter.CreateCryptoLib(id, interpreter.hostData, activeUser));
return new Intrinsic.Result((Value) interpreter.CreateTrafficNet(id, interpreter.hostData, activeUser));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("libPath") is ValString var18) || string.IsNullOrEmpty(var18.value))
if (archivo != null && archivo.IsTypeFile(FileSystem.Fichero.TypeFile.Library))
if (!string.IsNullOrEmpty(contenido))
case VersionsControl.IdLib.LIBSSH:
case VersionsControl.IdLib.LIBFTP:
case VersionsControl.IdLib.LIBHTTP:
case VersionsControl.IdLib.LIBRSHELL:
case VersionsControl.IdLib.LIBREPOSITORY:
case VersionsControl.IdLib.BLOCKCHAIN:
case VersionsControl.IdLib.LIBSMARTAPPLIANCE:
case VersionsControl.IdLib.APTCLIENT:
case VersionsControl.IdLib.METAXPLOIT:
case VersionsControl.IdLib.CRYPTO:
case VersionsControl.IdLib.LIBTRAFFICNET:
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `exit`

Exit program.

**Source:** uploaded text, starting at line 3717.

**Signature**

```text
exit(msg = "")
```

| Parameter | Type | Default |
|---|---|---|
| `msg` | Value (converted as needed) | `""` |

**Return paths (source expressions)**

```csharp
return PlayerUtils.ExitCommand(interpreter);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (local != null)
if (!string.IsNullOrEmpty(output))
context.vm.standardOutput(output);
if (!interpreter.hostData.IsPendingVM() || interpreter.isBash)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `user_mail_address`

Return user email address.

**Source:** uploaded text, starting at line 3735.

**Signature**

```text
user_mail_address()
```


**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(mailAddress);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostComputer != null && hostComputer.isPlayer)
if (!string.IsNullOrEmpty(mailAddress))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `user_bank_number`

Return user bank account number.

**Source:** uploaded text, starting at line 3746.

**Signature**

```text
user_bank_number()
```


**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(userBank.userName);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostComputer != null && hostComputer.isPlayer)
if (userBank != null && !string.IsNullOrEmpty(userBank.userName))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `whois`

Return IP registration information.

**Source:** uploaded text, starting at line 3757.

**Signature**

```text
whois(address)
```

| Parameter | Type | Default |
|---|---|---|
| `address` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("whois: Invalid arguments");
return new Intrinsic.Result("Invalid IP address: " + var19.value);
return new Intrinsic.Result("Error: the IP address must be public");
return new Intrinsic.Result(resultStr);
```

**Validation and control-flow checks**

```csharp
if (var19 == null || string.IsNullOrEmpty(var19.value))
if (!IP.IsValidIP(var19.value))
if (IP.IsLanIp(var19.value))
if (router != null)
if (admin == null)
if (router.GetTipoRed() == ServerMap.TipoRed.RentServer && networkLan.IsSuperAdminRental())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `command_info`

Return command manual entry.

**Source:** uploaded text, starting at line 3792.

**Signature**

```text
command_info(keyCommand)
```

| Parameter | Type | Default |
|---|---|---|
| `keyCommand` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
intrinsic16.code = (IntrinsicCode) ((context, partialResult) => !(context.GetVar("keyCommand") is ValString var20) || string.IsNullOrEmpty(var20.value) ? new Intrinsic.Result("command_info: Invalid arguments") : new Intrinsic.Result(PlayerIntrinsics.BuildManualCommandInfo(var20.value.ToUpperInvariant())));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `clear_screen`

Clear screen.

**Source:** uploaded text, starting at line 3795.

**Signature**

```text
clear_screen()
```


**Return paths (source expressions)**

```csharp
Stopwatch stopwatch = !hostData.IsPendingSshSec() ? hostData.GetClearScreenWatch() : throw new RuntimeException("clear_screen: unable to use this method in encryption configuration");
throw new RuntimeException("You must wait 0.1 seconds before you can launch clear_screen again");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (stopwatch.IsRunning && stopwatch.ElapsedMilliseconds < 100L)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `program_path`

Return program path.

**Source:** uploaded text, starting at line 3806.

**Signature**

```text
program_path()
```


**Return paths (source expressions)**

```csharp
Intrinsic.Create("program_path").code = (IntrinsicCode) ((context, partialResult) => new Intrinsic.Result(((GreyInterpreter) context.interpreter).pathProgram));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `format_columns`

Format columns.

**Source:** uploaded text, starting at line 3807.

**Signature**

```text
format_columns(output_str)
```

| Parameter | Type | Default |
|---|---|---|
| `output_str` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
intrinsic17.code = (IntrinsicCode) ((context, partialResult) => !(context.GetVar("output_str") is ValString var21) || string.IsNullOrEmpty(var21.value) ? new Intrinsic.Result("") : new Intrinsic.Result(ScriptsUtil.FormatColumnas(var21.value)));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `current_date`

Return in-game date.

**Source:** uploaded text, starting at line 3810.

**Signature**

```text
current_date()
```


**Return paths (source expressions)**

```csharp
Intrinsic.Create("current_date").code = (IntrinsicCode) ((context, partialResult) => new Intrinsic.Result(ClockServer.Singleton.GetFechaCompleta()));
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_lan_ip`

Check LAN IP.

**Source:** uploaded text, starting at line 3811.

**Signature**

```text
is_lan_ip(address)
```

| Parameter | Type | Default |
|---|---|---|
| `address` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.False;
return !IP.IsValidIP(str) || !new IP(str).IsLanIp() ? Intrinsic.Result.False : Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("address") is ValString var23) || string.IsNullOrEmpty(var23.value))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `parent_path`

Return parent path.

**Source:** uploaded text, starting at line 3820.

**Signature**

```text
parent_path(path)
```

| Parameter | Type | Default |
|---|---|---|
| `path` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("parent_path: Invalid arguments");
return new Intrinsic.Result(string.IsNullOrEmpty(path) ? "" : Path.GetPathNoFile(path));
```

**Validation and control-flow checks**

```csharp
if (!(context.GetVar("path") is ValString var25) || string.IsNullOrEmpty(var25.value))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_valid_ip`

Validate IP address.

**Source:** uploaded text, starting at line 3829.

**Signature**

```text
is_valid_ip(ipAddress)
```

| Parameter | Type | Default |
|---|---|---|
| `ipAddress` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
intrinsic20.code = (IntrinsicCode) ((context, partialResult) => !(context.GetVar("ipAddress") is ValString var26) || string.IsNullOrEmpty(var26.value) || !IP.IsValidIP(var26.value) ? Intrinsic.Result.False : Intrinsic.Result.True);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_ctf`

Get CTF event object.

**Source:** uploaded text, starting at line 3832.

**Signature**

```text
get_ctf(user, password, eventName)
```

| Parameter | Type | Default |
|---|---|---|
| `user` | Not explicitly established | Required / no explicit default |
| `password` | Not explicitly established | Required / no explicit default |
| `eventName` | Not explicitly established | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("get_ctf: user and password cannot be null");
return Database.Singleton.GetEvent(localString1, localString2, localString3) == null ? new Intrinsic.Result("get_ctf: user or password incorrect") : new Intrinsic.Result((Value) interpreter.CreateCTF(interpreter.GetHostComputerID(), interpreter.hostData, interpreter.activeUser, localString1, localString2));
```

**Validation and control-flow checks**

```csharp
if (localString2 == null || localString3 == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `reset_ctf_password`

Reset CTF account password.

**Source:** uploaded text, starting at line 3846.

**Signature**

```text
reset_ctf_password(new_password)
```

| Parameter | Type | Default |
|---|---|---|
| `new_password` | Not explicitly established | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("reset_ctf_password: password cannot be null");
return new Intrinsic.Result("reset_ctf_password: password can't exceed the maximum limit of 32 characters");
return new Intrinsic.Result("reset_ctf_password: password must be alphanumeric");
return new Intrinsic.Result("reset_ctf_password: you do not have a registered CTF account");
return Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (localString == null)
if (localString.Length > num)
if (!OS.IsAlphaNumeric(localString))
if (ctfAccount == null)
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncConfigOS((Computer) playerComputer);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

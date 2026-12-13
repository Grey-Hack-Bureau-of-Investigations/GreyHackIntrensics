# Grey Hack — Shell Intrinsics API Reference

**Source:** `ShellIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 7  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `connect_service(ipAddress, port, user, password, serviceId = "ssh")` | Connect to a simulated service |
| `start_terminal()` | Start a terminal using the shell |
| `host_computer()` | Create the computer handle associated with the shell |
| `ping(ipAddress)` | Test reachability |
| `scp(path_orig, path_dest, remote_shell, is_upload = 0.0)` | Copy filesystem resources between shells |
| `build(pathSource, pathBinary, allowImport = 0.0)` | Compile source into an executable |
| `launch(path, params = "")` | Launch an executable with arguments |

## `connect_service`

Connect to a simulated service.

**Source:** uploaded text, starting at line 887.

**Signature**

```text
connect_service(ipAddress, port, user, password, serviceId = "ssh")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `ipAddress` | String | Required / no explicit default |
| `port` | Number | Required / no explicit default |
| `user` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |
| `serviceId` | String | `"ssh"` |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Waiting;
return Intrinsic.Result.Null;
throw new RuntimeException("connect_service: No internet connection");
return Intrinsic.Result.Waiting;
return PlayerUtils.ConnectService(interpreter, hostData, helperSshSec, salida, terminalPid, helperSshSec.numBounces, shell.prevBounceIP);
throw new RuntimeException("connect_service: unable to use this method in encryption configuration");
return new Intrinsic.Result("connect_service: Invalid arguments");
return new Intrinsic.Result($"Error: invalid character '{invalidChar}' in password argument.");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("connect_service: No internet access.");
return new Intrinsic.Result("Direct connections cannot be made outside of this network");
return new Intrinsic.Result(service);
return PlayerUtils.ConnectService(interpreter, hostData, targetComputer, shell.remoteNetID, user, puerto, str1, shell.localIp, shell.publicIp, shell.prevBounceIP, shell.numBounces, isFtp, service, terminalPid, str2);
return Intrinsic.Result.Waiting;
return new Intrinsic.Result(service);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (context.interpreter.Paused())
if (var1 == null)
if (!interpreter.GetPlayerComputer().IsNetworkActive(interpreter))
if (partialResult != null && !partialResult.done)
if (helperSshSec.phase == HelperScript.HelperSshSec.Phase.DECODE)
if (helperSshSec.decPass != null && !helperSshSec.decPass.Equals(helperSshSec.pass))
if (hostData.IsPendingSshSec())
if (var1 == null || var3 == null || var4 == null || var5 == null || var6 == null || var2 == null || string.IsNullOrEmpty(var6.value))
if (!OS.IsParamsAllowed(new List<string>()
if (shell != null)
if (remoteComputer == null)
if (!remoteComputer.IsNetworkActive(interpreter))
if (remoteComputer.GetTipoRed() == ServerMap.TipoRed.CTF && !IP.IsLanIp(str1))
if (serviceOffline)
if (targetComputer != null)
if (encFile == null || decFile == null || encFile.IsBinario() || !decFile.IsTypeFile(FileSystem.Fichero.TypeFile.Script))
if (configInfo.message_encrypted_conn)
hostData.AddOutput("Encryption enabled...");
if (!string.IsNullOrEmpty(service))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `start_terminal`

Start a terminal using the shell.

**Source:** uploaded text, starting at line 978.

**Signature**

```text
start_terminal()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
Shell shell = !hostData.IsPendingSshSec() ? hostData.GetShell(var) : throw new RuntimeException("start_terminal: unable to use this method in encryption configuration");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return Intrinsic.Result.False;
return num == 0 ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (shell != null)
if (playerComputer != null)
if (remoteComputer == null)
if (string.IsNullOrEmpty(str4))
if (hostData.GetContStack() > 32 /*0x20*/)
hostData.AddOutput("Program interrupted. Too many stack calls.");
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `host_computer`

Create the computer handle associated with the shell.

**Source:** uploaded text, starting at line 1037.

**Signature**

```text
host_computer()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) interpreter.CreateComputer(shell.remoteNetID, hostData, shell.activeUser, shell.numBounces, shell.prevBounceIP, shell.isFtp));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (hostData != null)
if (shell != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `ping`

Test reachability.

**Source:** uploaded text, starting at line 1055.

**Signature**

```text
ping(ipAddress)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `ipAddress` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("ping: Invalid arguments");
return new Intrinsic.Result("ping: invalid ip address");
return Intrinsic.Result.False;
return !flag ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var7 == null || var8 == null)
if (!IP.IsValidIP(var8.ToString()))
if (shell != null)
if (remoteComputer != null)
if (networkLan == null)
if (flag)
if (IP.IsLanIp(var8.ToString()))
if (computer == null || !computer.IsAvailable())
if (router == null || !router.IsAvailable())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `scp`

Copy filesystem resources between shells.

**Source:** uploaded text, starting at line 1098.

**Signature**

```text
scp(path_orig, path_dest, remote_shell, is_upload = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path_orig` | String | Required / no explicit default |
| `path_dest` | String | Required / no explicit default |
| `remote_shell` | Object / map | Required / no explicit default |
| `is_upload` | Number | `0.0` |

**Implementation note:** The destination must be a folder. `is_upload` swaps the source and destination shell roles.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("scp: Invalid arguments");
Shell shell1 = !hostData.IsPendingSshSec() ? hostData.GetShell(var9) : throw new RuntimeException("scp: unable to use this method in encryption configuration");
return new Intrinsic.Result(str6 + " not found");
return new Intrinsic.Result(str7 + " not found");
return new Intrinsic.Result(str7 + " it's not a folder");
return new Intrinsic.Result(resultStr);
return !hasSkippedItems ? Intrinsic.Result.True : new Intrinsic.Result("Warning: one or more files or folders cannot be copied.");
return !hasSkippedItems ? Intrinsic.Result.True : new Intrinsic.Result("Warning: one or more files or folders cannot be copied.");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var9 != null && var10 != null && var11 != null && var13 != null)
if (string.IsNullOrEmpty(var10.value) || string.IsNullOrEmpty(var11.value))
if (var12 == null && shell2 == null)
if (var13.BoolValue())
if (shell1 != null && shell2 != null)
if (remoteComputer1 != null && remoteComputer2 != null)
if (fichero1 == null)
if (fichero2 == null)
if (!fichero2.IsFolder())
if (!string.IsNullOrEmpty(resultStr))
if (shell2.partialObj)
if (helperError != null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.WaitResultDownload();
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `build`

Compile source into an executable.

**Source:** uploaded text, starting at line 1170.

**Signature**

```text
build(pathSource, pathBinary, allowImport = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `pathSource` | String | Required / no explicit default |
| `pathBinary` | String | Required / no explicit default |
| `allowImport` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("build: Invalid arguments");
return new Intrinsic.Result("pathSource and pathBinary can't be empty");
return new Intrinsic.Result("Invalid shell");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("Can't find " + path);
return new Intrinsic.Result("Can't find " + Path.GetPathNoFile(str8));
return new Intrinsic.Result($"Can't access to {path}. Permission denied.");
return new Intrinsic.Result($"Can't build {archivo.nombre}. Binary file");
return new Intrinsic.Result($"Can't create binary in {str8}. Permission denied.");
return new Intrinsic.Result($"Can't build {archivo.nombre}. Invalid extension.");
return new Intrinsic.Result("Can't compile. Source code is empty");
return new Intrinsic.Result(resultStr);
return new Intrinsic.Result(output);
```

**Validation and control-flow checks**

```csharp
if (var14 == null || var15 == null || var16 == null || var17 == null)
if (string.IsNullOrEmpty(path) || string.IsNullOrEmpty(str8))
if (shell == null)
if (remoteComputer == null)
if (archivo == null)
if (carpeta == null)
if (!archivo.TienePermisoLectura(user) || !remoteComputer.GetFileSystem().TienePermisoAcceso(path, user))
if (archivo.IsBinario())
if (!carpeta.PuedeModificarContenido(user) || !remoteComputer.GetFileSystem().TienePermisoAcceso(str8, user))
if (strArray1.Length == 1 || strArray1.Length == 2 && string.IsNullOrEmpty(strArray1[0]))
if (string.IsNullOrEmpty(str9))
if (string.IsNullOrEmpty(output))
if (length > -1)
if (!string.IsNullOrEmpty(resultStr))
if (var17.BoolValue())
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(remoteComputer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `launch`

Launch an executable with arguments.

**Source:** uploaded text, starting at line 1256.

**Signature**

```text
launch(path, params = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | Required / no explicit default |
| `params` | String | `""` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("launch: Invalid arguments");
Shell shell = !hostData.IsPendingSshSec() ? hostData.GetShell(var18) : throw new RuntimeException("launch: unable to use this method in encryption configuration");
return new Intrinsic.Result("Invalid shell");
return new Intrinsic.Result("Can't find computer");
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return new Intrinsic.Result("Error: Desktop GUI is not running.");
return new Intrinsic.Result("Error: this program can only be run on computers.");
return new Intrinsic.Result("Error: this program can not be executed remotely");
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return Intrinsic.Result.True;
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return !hostData.ResetVM(source, runtimeClock) ? Intrinsic.Result.False : Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (var18 == null || var19 == null || var20 == null || string.IsNullOrEmpty(var19.ToString()))
if (shell == null)
if (remoteComputer == null)
if (archivo == null)
hostData.AddOutput(path + ": command not found");
if (!archivo.IsEjecutable())
hostData.AddOutput(archivo.nombre + " is not an executable file.");
if ((!interpreter.isSafeTerminal ? 0 : (remoteComputer.GetID().Equals(interpreter.GetPlayerComputerID()) ? 1 : 0)) == 0 && !archivo.TienePermisoEjecucion(user) || !remoteComputer.GetFileSystem().TienePermisoAcceso(path, user))
hostData.AddOutput("Can't launch program. Permission denied.");
if (!archivo.IsTypeFile(FileSystem.Fichero.TypeFile.Script))
if (comando.Contains(".exe"))
if (interpreter.isSafeTerminal)
if ((remoteComputer.IsRouter() || remoteComputer.IsCctv() || remoteComputer.IsFridge() || remoteComputer.IsMicrowave()) && !PlayerUtils.IsAllowedCommand(comando))
if (comando.Equals("Chat.exe") && !interpreter.GetPlayerComputerID().Equals(remoteComputer.GetID()))
if (guiCoolDown.HasValue)
if ((nullable.HasValue ? (nullable.GetValueOrDefault() > now ? 1 : 0) : 0) != 0)
interpreter.hostData.AddOutput("Error: You must wait 2 seconds before launching another GUI program consecutively.");
if (proceso != null && proceso.parentPID != -1)
if (!string.IsNullOrEmpty(errorOutput))
hostData.AddOutput(errorOutput);
if (strArray != null)
if (comando.Equals("ScanLan.exe"))
hostData.AddOutput("Error: only script-based commands can be used with this method.");
if (parameters.Count > 0 && !OS.IsParamsAllowed(parameters, out invalidChar))
hostData.AddOutput($"Error: invalid character '{invalidChar}' in program parameters.");
if (hostData.GetContStack() > 32 /*0x20*/)
hostData.AddOutput("Program interrupted. Too many stack calls.");
if (interpreter.isBash)
if (!string.IsNullOrEmpty(errorOutput))
hostData.AddOutput(errorOutput);
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncGuiCooldown(interpreter.GetPlayerID());
interpreter.SendData(messageClient1);
interpreter.SendData(messageClient2);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

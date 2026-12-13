# Grey Hack — Crypto Intrinsics API Reference

**Source:** `CryptoIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 8  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `decipher(encryptPass)` | Decipher a game password representation |
| `aircrack(pathFile)` | Process an in-game wireless capture |
| `airmon(option, device)` | Toggle wireless monitor mode |
| `aireplay(bssid, essid, maxAcks = -1.0)` | Run simulated wireless capture |
| `smtp_user_list(ipAddress, port)` | List SMTP server usernames in the simulation |
| `encrypt(filePath, password)` | Encrypt a file in place |
| `decrypt(filePath, password)` | Decrypt a file in place |
| `is_encrypted(filePath)` | Check file encryption status |

## `decipher`

Decipher a game password representation.

**Source:** uploaded text, starting at line 514.

**Signature**

```text
decipher(encryptPass)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `encryptPass` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
HelperScript.HelperValComputer helperValComputer = !hostData.IsPendingSshSec() ? hostData.GetCryptoLib(var1) : throw new RuntimeException("decipher: unable to use this method in encryption configuration");
return interpreter.GetResultDecipher();
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var1 != null && var2 != null)
if (helperValComputer != null)
if (helperHardwareError != null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.RemoveScriptLimit();
interpreter.SendData(messageClient);
string password = PasswordsEncrypter.Decrypt(var2.value);
computer.UpdateProcesoCpu(helperClientDecipher.subPids);
interpreter.SendData(messageClient);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `aircrack`

Process an in-game wireless capture.

**Source:** uploaded text, starting at line 562.

**Signature**

```text
aircrack(pathFile)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `pathFile` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("aircrack: Invalid arguments");
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return Intrinsic.Result.Null;
return new Intrinsic.Result(router1.GetPassword());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var3 != null && var4 != null)
if (string.IsNullOrEmpty(path))
if (archivo != null)
if (!archivo.TienePermisoLectura(user) || !computer.GetFileSystem().TienePermisoAcceso(path, user))
hostData.AddOutput("Can't open file. Permission denied");
if (!archivo.IsBinario() || archivo.IsTypeFile(FileSystem.Fichero.TypeFile.Script))
hostData.AddOutput("Can't process file. Not valid filecap.");
if (archivo.IsEncrypted())
hostData.AddOutput("Can't process file. File encrypted.");
hostData.AddOutput("Error: filecap corrupted!");
if (helperAireplay.numAcks < num)
hostData.AddOutput("Key not found. More acks needed.");
if (router1 == null)
if (routerLan != null)
if (router1 != null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.SendData(messageClient);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `airmon`

Toggle wireless monitor mode.

**Source:** uploaded text, starting at line 631.

**Signature**

```text
airmon(option, device)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `option` | String | Required / no explicit default |
| `device` | String | Required / no explicit default |

**Implementation note:** Only the exact string `start` enables monitor mode; other nonempty options disable it.

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.False;
return Intrinsic.Result.False;
return new Intrinsic.Result("wifi_networks: wifi card is disabled");
return Intrinsic.Result.False;
return new Intrinsic.Result("airmon: monitor mode can only be activated on wifi cards");
return new Intrinsic.Result("airmon: monitor mode is not supported by the chipset of this network card.");
return Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (var5 == null || var6 == null || var7 == null)
if (string.IsNullOrEmpty(str) || string.IsNullOrEmpty(idName) || idName.Length > 5)
if (computer.GetConfigOS().GetActiveNetCard() == ConfigOS.ActiveNetCard.NONE)
if (networkDevice == null)
if (!networkDevice.isWifi)
if (!networkDevice.monitorSupport)
```

**Selected side effects / delegated operations**

```csharp
networkDevice.SetMonitor(str.Equals("start"));
Database.Singleton.SyncHardwareDB(computer.GetID(), computer.GetHardware());
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `aireplay`

Run simulated wireless capture.

**Source:** uploaded text, starting at line 660.

**Signature**

```text
aireplay(bssid, essid, maxAcks = -1.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `bssid` | String | Required / no explicit default |
| `essid` | String | Required / no explicit default |
| `maxAcks` | Number | `-1.0` |

**Implementation note:** Normal completion returns null; output is delivered through the game client.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("aireplay: Invalid arguments");
return new Intrinsic.Result("wifi_networks: wifi card is disabled");
return new Intrinsic.Result("router not found!");
return new Intrinsic.Result("Can't connect. Target is out of reach.");
return new Intrinsic.Result("aireplay: no wifi card found with monitor mode enabled");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var8 != null)
if (var9 == null || var10 == null || var11 == null || string.IsNullOrEmpty(var9.value) || string.IsNullOrEmpty(var10.value))
if (computer.GetConfigOS().GetActiveNetCard() == ConfigOS.ActiveNetCard.NONE)
if (networkLan != null)
if (routerLan != null)
if (!flag1)
if (router == null)
if (!PlayerUtils.IsInRange(computer, router.GetPublicIP(), interpreter))
if (networkDevices[index].monitorEnabled)
if (!flag2)
context.vm.standardOutput(output);
```

**Selected side effects / delegated operations**

```csharp
interpreter.SendData(messageClient);
interpreter.WaitResultDownload();
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `smtp_user_list`

List SMTP server usernames in the simulation.

**Source:** uploaded text, starting at line 728.

**Signature**

```text
smtp_user_list(ipAddress, port)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `ipAddress` | String | Required / no explicit default |
| `port` | Number | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("Error: Invalid ip address");
return new Intrinsic.Result(salida);
return new Intrinsic.Result((Value) new ValList(values));
```

**Validation and control-flow checks**

```csharp
if (var12 == null || var13 == null || var14 == null)
if (string.IsNullOrEmpty(str) || !IP.IsValidIP(str))
if (!string.IsNullOrEmpty(salida))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `encrypt`

Encrypt a file in place.

**Source:** uploaded text, starting at line 754.

**Signature**

```text
encrypt(filePath, password)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `filePath` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("Error: only alphanumeric allowed as password.");
return new Intrinsic.Result("Error: the password cannot exceed the limit of 15 characters.");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("encrypt: Invalid file path");
return new Intrinsic.Result("encrypt: File not found");
return new Intrinsic.Result("permission denied");
return new Intrinsic.Result("error: file already encrypted");
return Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (var15 == null || var16 == null || var17 == null)
if (!OS.IsAlphaNumeric(var17.value))
if (var17.value.Length > 15)
if (computer == null)
if (!OS.IsValidPath(path))
if (archivo == null)
if (!archivo.TienePermisoEscritura(user) || !computer.GetFileSystem().TienePermisoAcceso(path, user))
if (archivo.IsEncrypted())
```

**Selected side effects / delegated operations**

```csharp
archivo.Encrypt(var17.value);
Database.Singleton.SyncFileSystemDB(computer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `decrypt`

Decrypt a file in place.

**Source:** uploaded text, starting at line 792.

**Signature**

```text
decrypt(filePath, password)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `filePath` | String | Required / no explicit default |
| `password` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("Error: only alphanumeric allowed as password.");
return new Intrinsic.Result("Error: the password cannot exceed the limit of 15 characters.");
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("decrypt: Invalid file path");
return new Intrinsic.Result("decrypt: File not found");
return new Intrinsic.Result("permission denied");
return new Intrinsic.Result("decrypt: The file is not encrypted.");
return new Intrinsic.Result("decrypt: Incorrect password");
return Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (var18 == null || var19 == null || var20 == null)
if (!OS.IsAlphaNumeric(var20.value))
if (var20.value.Length > 15)
if (computer == null)
if (!OS.IsValidPath(path))
if (archivo == null)
if (!computer.GetFileSystem().TienePermisoAcceso(path, computer.GetUser(cryptoLib.GetShellUser())))
if (!archivo.IsEncrypted())
if (!archivo.Decrypt(var20.value))
```

**Selected side effects / delegated operations**

```csharp
if (!archivo.Decrypt(var20.value))
Database.Singleton.SyncFileSystemDB(computer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_encrypted`

Check file encryption status.

**Source:** uploaded text, starting at line 830.

**Signature**

```text
is_encrypted(filePath)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `filePath` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("Unknown error: Unable to access to local computer");
return new Intrinsic.Result("is_encrypted: Invalid file path");
return new Intrinsic.Result("is_encrypted: File not found");
return new Intrinsic.Result("permission denied");
return !archivo.IsEncrypted() ? Intrinsic.Result.False : Intrinsic.Result.True;
```

**Validation and control-flow checks**

```csharp
if (var21 == null || var22 == null)
if (computer == null)
if (!OS.IsValidPath(path))
if (archivo == null)
if (!archivo.TienePermisoLectura(user) || !computer.GetFileSystem().TienePermisoAcceso(path, user))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

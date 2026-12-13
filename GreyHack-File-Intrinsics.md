# Grey Hack — File Intrinsics API Reference

**Source:** `FileIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 25  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `copy(path = "", newName = "")` | Copy a filesystem resource |
| `move(path = "", newName = "")` | Move a filesystem resource |
| `symlink(path = "", newName = "")` | Create a symbolic link |
| `rename(newName = "")` | Rename a resource |
| `path(symlinkOrigPath = 0.0)` | Return the resource path |
| `allow_import()` | Check whether imports are allowed |
| `chmod(typePerm = "", isRecursive = 0.0)` | Change permissions |
| `get_content()` | Read file contents |
| `set_content(content = "")` | Write file contents |
| `is_binary()` | Check binary status (folders also return true) |
| `is_symlink()` | Check symbolic link status |
| `permissions()` | Return permission string |
| `owner()` | Return owner name |
| `set_owner(owner = "", isRecursive = 0.0)` | Change owner |
| `group()` | Return group name |
| `set_group(groupname = "", isRecursive = 0.0)` | Change group |
| `size()` | Return size in bytes as a string |
| `date()` | Return formatted timestamp |
| `has_permission(typePerm = "")` | Check read, write or execute permission |
| `parent()` | Return parent resource handle |
| `name()` | Return resource name |
| `is_folder()` | Check folder status |
| `delete()` | Delete resource |
| `get_folders()` | List child folders |
| `get_files()` | List child files |

## `copy`

Copy a filesystem resource.

**Source:** uploaded text, starting at line 1634.

**Signature**

```text
copy(path = "", newName = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | `""` |
| `newName` | String | `""` |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("copy: unable to use this method in encryption configuration");
return new Intrinsic.Result("copy: Invalid arguments");
return new Intrinsic.Result("Error: only alphanumeric allowed as newname");
return new Intrinsic.Result("copy: name cannot exceed the 128 character limit.");
return new Intrinsic.Result("move: path too large");
return Intrinsic.Result.Null;
return new Intrinsic.Result(resultStr);
return !hasSkippedItems ? Intrinsic.Result.True : new Intrinsic.Result("Warning: one or more files or folders cannot be copied.");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostData.IsPendingSshSec())
if (var2 == null || var3 == null)
if (var1 != null)
if (!OS.IsValidFileName(nameFile))
if (nameFile.Length > 128 /*0x80*/)
if (Path.ReachedMaxFolders(str))
if (file != null)
if (accessibleFile == null)
if (!string.IsNullOrEmpty(resultStr))
if (helperError != null)
```

**Selected side effects / delegated operations**

```csharp
interpreter.WaitResultDownload();
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `move`

Move a filesystem resource.

**Source:** uploaded text, starting at line 1685.

**Signature**

```text
move(path = "", newName = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | `""` |
| `newName` | String | `""` |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("move: unable to use this method in encryption configuration");
return new Intrinsic.Result("move: Invalid arguments");
return new Intrinsic.Result("Error: only alphanumeric allowed as newname");
return new Intrinsic.Result("move: name cannot exceed the 128 character limit.");
return Intrinsic.Result.Null;
return new Intrinsic.Result("move: path too large");
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostData.IsPendingSshSec())
if (var6 == null || var5 == null)
if (var4 != null)
if (!OS.IsValidFileName(nameFile))
if (nameFile.Length > 128 /*0x80*/)
if (file != null)
if (accessibleFile == null)
if (Path.ReachedMaxFolders(str))
if (!string.IsNullOrEmpty(resultStr))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `symlink`

Create a symbolic link.

**Source:** uploaded text, starting at line 1731.

**Signature**

```text
symlink(path = "", newName = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `path` | String | `""` |
| `newName` | String | `""` |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("symlink: unable to use this method in encryption configuration");
return new Intrinsic.Result("symlink: Invalid arguments");
return new Intrinsic.Result("Error: only alphanumeric allowed as newname");
return new Intrinsic.Result("move: name cannot exceed the 128 character limit.");
return Intrinsic.Result.Null;
return new Intrinsic.Result("symlink: path too large");
return new Intrinsic.Result("Error: invalid path");
return new Intrinsic.Result("Error: the symlink creation path cannot be the same as the file path");
return new Intrinsic.Result("Error: path folder not found");
return new Intrinsic.Result("The file already exists");
return !string.IsNullOrEmpty(resultStr) ? new Intrinsic.Result(resultStr) : Intrinsic.Result.True;
return !string.IsNullOrEmpty(resultStr1) ? new Intrinsic.Result(resultStr1) : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (hostData.IsPendingSshSec())
if (var9 == null || var8 == null)
if (var7 != null)
if (!OS.IsValidFileName(nameFile))
if (nameFile.Length > 128 /*0x80*/)
if (file != null)
if (accessibleFile == null)
if (Path.ReachedMaxFolders(str1))
if (!OS.IsValidPath(str1))
if (str1.Equals(ruta))
if (computer.GetFileSystem().GetCarpeta(str1) == null)
if (computer.GetFileSystem().GetFichero($"{str1}/{str2}".Replace("//", "/")) != null)
if (accessibleFile.IsFolder())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `rename`

Rename a resource.

**Source:** uploaded text, starting at line 1789.

**Signature**

```text
rename(newName = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `newName` | Not explicitly established | `""` |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("rename: unable to use this method in encryption configuration");
return Intrinsic.Result.False;
return new Intrinsic.Result("Error: only alphanumeric allowed as newname");
return new Intrinsic.Result("Error: name cannot exceed the limit of 128 characters.");
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.False;
```

**Validation and control-flow checks**

```csharp
if (hostData.IsPendingSshSec())
if (var10 == null)
if (var11 != null)
if (!OS.IsValidFileName(str))
if (str.Length > 128 /*0x80*/)
if (file != null)
if (string.IsNullOrEmpty(resultStr))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `path`

Return the resource path.

**Source:** uploaded text, starting at line 1824.

**Signature**

```text
path(symlinkOrigPath = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `symlinkOrigPath` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var12 != null && var13 != null)
if (file1 != null)
if (var13.BoolValue())
if (file2 == null)
if (file2.IsSymLink())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `allow_import`

Check whether imports are allowed.

**Source:** uploaded text, starting at line 1850.

**Signature**

```text
allow_import()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return file4 == null || file4.IsFolder() || !((FileSystem.Archivo) file4).allowImport ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var != null)
if (file3 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `chmod`

Change permissions.

**Source:** uploaded text, starting at line 1866.

**Signature**

```text
chmod(typePerm = "", isRecursive = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `typePerm` | Value (converted as needed) | `""` |
| `isRecursive` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("chmod: Invalid arguments");
return new Intrinsic.Result("permission denied");
return new Intrinsic.Result(resultStr);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var15 != null)
if (!(context.GetVar("isRecursive") is ValNumber var16))
if (file != null)
if (accessibleFile == null)
if (string.IsNullOrEmpty(resultStr))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_content`

Read file contents.

**Source:** uploaded text, starting at line 1898.

**Signature**

```text
get_content()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
HelperScript.HelperValFile helperValFile = !hostData.IsPendingSshSec() ? hostData.GetFile(var17) : throw new RuntimeException("get_content: unable to use this method in encryption configuration");
return new Intrinsic.Result("Error: can't find the computer of this file");
return Intrinsic.Result.Null;
return new Intrinsic.Result($"can't open {helperValFile.GetPathFile()}. Binary file.");
return new Intrinsic.Result(archivo.GetContenido());
return new Intrinsic.Result($"can't open {helperValFile.GetPathFile()}. Binary file.");
return !archivo.TienePermisoLectura(user) ? new Intrinsic.Result($"can't open {helperValFile.GetPathFile()}. Permission denied.") : new Intrinsic.Result(archivo.GetContenido());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var17 != null)
if (helperValFile != null)
if (remoteComputer == null)
if (accessibleFile == null)
if (accessibleFile.IsFolder())
if (interpreter.IsGameAdmin())
if (archivo.IsBinario())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `set_content`

Write file contents.

**Source:** uploaded text, starting at line 1929.

**Signature**

```text
set_content(content = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `content` | Value (converted as needed) | `""` |

**Implementation note:** Maximum content length is 160,000 characters.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("I can't save the file. The maximum of 160,000 characters has been exceeded.");
HelperScript.HelperValFile helperValFile = !hostData.IsPendingSshSec() ? hostData.GetFile(var18) : throw new RuntimeException("set_content: unable to use this method in encryption configuration");
return Intrinsic.Result.Null;
return new Intrinsic.Result($"can't open {helperValFile.GetPathFile()}. Binary file.");
return Intrinsic.Result.True;
return Intrinsic.Result.False;
```

**Validation and control-flow checks**

```csharp
if (var18 != null && var19 != null)
if (contenido.Length > 160000)
if (helperValFile != null)
if (accessibleFile == null)
if (accessibleFile.IsFolder() || ((FileSystem.Archivo) accessibleFile).IsBinario())
if (archivo.TienePermisoEscritura(user))
if (string.IsNullOrEmpty(archivo.origOwnerID))
else if (!archivo.origOwnerID.Equals(interpreter.GetPlayerID()))
```

**Selected side effects / delegated operations**

```csharp
archivo.SetContenido(contenido, true);
Database.Singleton.SyncFileSystemDB(computer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_binary`

Check binary status (folders also return true).

**Source:** uploaded text, starting at line 1972.

**Signature**

```text
is_binary()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return !file6.IsFolder() && !(file6 as FileSystem.Archivo).IsBinario() ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var20 != null)
if (file5 != null)
if (file6 == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_symlink`

Check symbolic link status.

**Source:** uploaded text, starting at line 1990.

**Signature**

```text
is_symlink()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return !file8.IsSymLink() ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var21 != null)
if (file7 != null)
if (file8 == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `permissions`

Return permission string.

**Source:** uploaded text, starting at line 2008.

**Signature**

```text
permissions()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file10.GetStrPermisos());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var22 != null)
if (file9 != null)
if (file10 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `owner`

Return owner name.

**Source:** uploaded text, starting at line 2025.

**Signature**

```text
owner()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file12.GetNameOwner());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var23 != null)
if (file11 != null)
if (file12 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `set_owner`

Change owner.

**Source:** uploaded text, starting at line 2042.

**Signature**

```text
set_owner(owner = "", isRecursive = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `owner` | String | `""` |
| `isRecursive` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(resultStr2);
return new Intrinsic.Result("set_owner: Invalid arguments");
return Intrinsic.Result.Null;
return new Intrinsic.Result(resultStr3);
return new Intrinsic.Result("");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var25 != null && var26 != null)
if (!string.IsNullOrEmpty(resultStr2))
if (!(context.GetVar("isRecursive") is ValNumber var27))
if (file != null)
if (accessibleFile == null)
if (!string.IsNullOrEmpty(resultStr3))
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(computer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `group`

Return group name.

**Source:** uploaded text, starting at line 2082.

**Signature**

```text
group()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file14.GetNameGroup());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var28 != null)
if (file13 != null)
if (file14 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `set_group`

Change group.

**Source:** uploaded text, starting at line 2099.

**Signature**

```text
set_group(groupname = "", isRecursive = 0.0)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `groupname` | String | `""` |
| `isRecursive` | Number | `0.0` |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(resultStr4);
return new Intrinsic.Result("set_group: Invalid arguments");
return Intrinsic.Result.Null;
return new Intrinsic.Result(resultStr5);
return new Intrinsic.Result("");
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var30 != null && var31 != null)
if (!string.IsNullOrEmpty(resultStr4))
if (!(context.GetVar("isRecursive") is ValNumber var32))
if (file != null)
if (accessibleFile == null)
if (!string.IsNullOrEmpty(resultStr5))
```

**Selected side effects / delegated operations**

```csharp
Database.Singleton.SyncFileSystemDB(computer, true);
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `size`

Return size in bytes as a string.

**Source:** uploaded text, starting at line 2139.

**Signature**

```text
size()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Implementation note:** Return type is string, not number.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file16.GetSizeBytes().ToString());
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var33 != null)
if (file15 != null)
if (file16 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `date`

Return formatted timestamp.

**Source:** uploaded text, starting at line 2156.

**Signature**

```text
date()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Implementation note:** Format: `dd/MMM/yyyy HH:mm` using invariant culture.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file18.GetTimestamp().ToString("dd/MMM/yyyy HH:mm", (IFormatProvider) CultureInfo.InvariantCulture));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var34 != null)
if (file17 != null)
if (file18 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `has_permission`

Check read, write or execute permission.

**Source:** uploaded text, starting at line 2173.

**Signature**

```text
has_permission(typePerm = "")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |
| `typePerm` | Value (converted as needed) | `""` |

**Implementation note:** Recognizes `r`, `w`, and `x`.

**Return paths (source expressions)**

```csharp
return !accessibleFile.TienePermisoLectura(user) ? Intrinsic.Result.False : Intrinsic.Result.True;
return !accessibleFile.TienePermisoEscritura(user) ? Intrinsic.Result.False : Intrinsic.Result.True;
return !accessibleFile.TienePermisoEjecucion(user) ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var35 != null)
if (file != null)
if (remoteComputer != null)
if (accessibleFile != null)
case "r":
case "w":
case "x":
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `parent`

Return parent resource handle.

**Source:** uploaded text, starting at line 2208.

**Signature**

```text
parent()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result((Value) interpreter.CreateFile((FileSystem.Fichero) parent, file19.GetHelperComputer(), interpreter.hostData));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var36 != null)
if (file19 != null)
if (file20 != null)
if (parent != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `name`

Return resource name.

**Source:** uploaded text, starting at line 2230.

**Signature**

```text
name()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(file22.nombre);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var37 != null)
if (file21 != null)
if (file22 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_folder`

Check folder status.

**Source:** uploaded text, starting at line 2247.

**Signature**

```text
is_folder()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return !file24.IsFolder() ? Intrinsic.Result.False : Intrinsic.Result.True;
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var38 != null)
if (file23 != null)
if (file24 != null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `delete`

Delete resource.

**Source:** uploaded text, starting at line 2264.

**Signature**

```text
delete()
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
if (var39 != null)
if (file != null)
if (computer != null)
if (string.IsNullOrEmpty(resultStr))
if (hasSkippedItems)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_folders`

List child folders.

**Source:** uploaded text, starting at line 2295.

**Signature**

```text
get_folders()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("Permission denied: " + file.GetPathFile());
return new Intrinsic.Result((Value) new ValList(values));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var40 != null)
if (file != null)
if (accessibleFile != null && accessibleFile.IsFolder())
if (!accessibleFile.TienePermisoLectura(user))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `get_files`

List child files.

**Source:** uploaded text, starting at line 2322.

**Signature**

```text
get_files()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | Object / receiver | Receiver |

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("Permission denied: " + file.GetPathFile());
return new Intrinsic.Result((Value) new ValList(values));
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var41 != null)
if (file != null)
if (accessibleFile != null && accessibleFile.IsFolder())
if (!accessibleFile.TienePermisoLectura(user))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

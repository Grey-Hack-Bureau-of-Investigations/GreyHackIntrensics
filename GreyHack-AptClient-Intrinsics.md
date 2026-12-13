# Grey Hack — AptClient Intrinsics API Reference

> Source: decompiled `AptClientIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. All operations refer to the Grey Hack game simulation.

## Overview

Valid apt client helper and accessible computer. Network required explicitly for check_upgrade, install and update; local cache/source operations do not explicitly check it. Official package paths exclude metaxploit.so, crypto.so and librshell.so.

**Conventions:** Signatures use the registered intrinsic names and omit the implicit `self` receiver (a `GreyMap` handle). Object creation and public aliases are not established by these classes. Examples assume a valid pre-existing `obj` and are illustrative, not tested. `null` is a possible invalid-receiver/argument result unless otherwise noted; exceptions from delegated calls may also occur. Error strings are not Boolean success values.

## Quick reference

| Intrinsic | Return on valid receiver (including errors) |
|---|---|
| `check_upgrade(filePath)` | True or False, string |
| `install(package, custom_path = "")` | True or False, string |
| `add_repo(repository, port = 1542)` | String |
| `del_repo(repository)` | String |
| `update()` | String or False |
| `search(search)` | String |
| `show(repository)` | String |

## Shared validation and implementation notes

Valid apt client helper and accessible computer. Network required explicitly for check_upgrade, install and update; local cache/source operations do not explicitly check it. Official package paths exclude metaxploit.so, crypto.so and librshell.so.

The source does not establish every backend error, public alias, or runtime object shape. Numeric Boolean values are represented as numbers in the intrinsic implementation.

## 1. `check_upgrade`

Checks whether installed package has a newer version in cached repositories. For non-library third-party packages compares contents; true indicates difference. Requires cache and installed file.

**Signature**

```text
obj.check_upgrade(filePath)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `filePath` | String | Required |

**Returns:** True or False, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `apt_check_upgrade: No internet access.`
- `/etc/apt/aptcache.bin not found. `
- `/etc/apt/aptcache.bin is not a valid apt cache. `
- `package name can not be empty`
- `apt folder content does not exist in the server`
- `/etc/apt/aptcache.bin content is malformed. `

**Illustrative GreyScript usage**

```text
result = obj.check_upgrade("/lib/libssh.so")
print(result)
```

**Source:** combined upload, registration beginning at line 1766.

## 2. `install`

Installs package from cached repository. Official library default destination is /lib; checks disk space and directory permissions. Third-party downloads use separate backend; hack shop branch returns false.

**Signature**

```text
obj.install(package, custom_path = "")
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `package` | String | Required |
| `custom_path` | String | `""` |

**Returns:** True or False, string; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `apt_install: No internet access.`
- `/etc/apt/aptcache.bin not found. `
- `/etc/apt/aptcache.bin is not a valid apt cache. `
- `package name can not be empty`
- `/etc/apt/aptcache.bin content is malformed. `
- `There is not enough free space on the hard disk.`
- `permission denied`
- `apt folder content does not exist in the server`

**Source:** combined upload, registration beginning at line 1864.

## 3. `add_repo`

Adds repository IP and integer port to sources.txt; rejects invalid IP and duplicates; persists configuration. Empty string means success.

**Signature**

```text
obj.add_repo(repository, port = 1542)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `repository` | String | Required |
| `port` | Number | `1542` |

**Returns:** String; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `/etc/apt/sources.txt does not exist`
- `/etc/apt/sources.txt cannot be a binary file`
- `/etc/apt/sources.txt content is malformed.`

**Source:** combined upload, registration beginning at line 1984.

## 4. `del_repo`

Removes named repository key from sources.txt and persists configuration. Empty string means success.

**Signature**

```text
obj.del_repo(repository)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `repository` | String | Required |

**Returns:** String; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `/etc/apt/sources.txt does not exist`
- `/etc/apt/sources.txt cannot be a binary file`
- `/etc/apt/sources.txt content is malformed.`

**Source:** combined upload, registration beginning at line 2024.

## 5. `update`

Refreshes repository cache, creates missing sources file, logs progress/errors, writes aptcache.bin and syncs filesystem. Empty string indicates completion; individual repository failures may be logged even then.

**Signature**

```text
obj.update()
```

**Parameters**

No explicit arguments.

**Returns:** String or False; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `apt_update: No internet access.`
- `/etc/apt/sources.txt does not exist...creating new file`
- `Updating: `
- `/etc/apt/sources.txt content is malformed`

**Source:** combined upload, registration beginning at line 2060.

## 6. `search`

Searches cached package names by substring and returns formatted names/descriptions or not-found error.

**Signature**

```text
obj.search(search)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `search` | String | Required |

**Returns:** String; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `/etc/apt/aptcache.bin not found. `
- `/etc/apt/aptcache.bin is not a valid apt cache. `
- `/etc/apt/aptcache.bin content is malformed. `

**Illustrative GreyScript usage**

```text
result = obj.search("ssh")
print(result)
```

**Source:** combined upload, registration beginning at line 2154.

## 7. `show`

Lists packages in named repository (including official_server), returning formatted names/descriptions. Official entries use Missing description.

**Signature**

```text
obj.show(repository)
```

**Parameters**

| Name | Type | Default |
|---|---|---|
| `repository` | String | Required |

**Returns:** String; see shared receiver/argument handling above.

**Explicit diagnostic strings / prefixes** (as written in source; concatenated suffixes may vary):

- `Unknown error: Unable to access to local computer`
- `/etc/apt/aptcache.bin not found. `
- `/etc/apt/aptcache.bin is not a valid apt cache. `
- `/etc/apt/aptcache.bin content is malformed. `

**Illustrative GreyScript usage**

```text
result = obj.show("official_server")
print(result)
```

**Source:** combined upload, registration beginning at line 2212.

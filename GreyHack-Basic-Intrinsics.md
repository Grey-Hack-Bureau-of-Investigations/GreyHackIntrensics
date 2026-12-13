# Grey Hack — Basic Intrinsics API Reference

**Source:** `BasicIntrinsics` in `Assembly-CSharp.dll`  
**Registered intrinsics:** 9  
**Assembly MVID:** `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`

This reference describes the Grey Hack simulation, not real-world operating systems. Signatures use registered intrinsic names. `self` denotes the receiver where applicable; public aliases and object binding are not established by this file. Examples are illustrative and untested. Delegated return values and validation are not assumed. Numeric flags are represented as numbers in the registration.

## Quick reference

| Intrinsic | Description |
|---|---|
| `md5(value)` | Compute MD5 of a string |
| `reverse()` | Reverse a list in place |
| `split(pattern, regexOptions = "none")` | Split a string |
| `replace_regex(pattern, newval, regexOptions = "none")` | Replace regex matches |
| `is_match(pattern, regexOptions = "none")` | Test regex match |
| `matches(pattern, regexOptions = "none")` | Return regex matches |
| `trim()` | Trim whitespace |
| `lastIndexOf(searchStr)` | Return last ordinal substring index |
| `to_int()` | Parse numeric value (not necessarily an integer) |

## `md5`

Compute MD5 of a string.

**Source:** uploaded text, starting at line 3893.

**Signature**

```text
md5(value)
```

| Parameter | Type | Default |
|---|---|---|
| `value` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
throw new RuntimeException("md5: unable to use this method in encryption configuration");
return !(context.GetVar("value") is ValString var2) ? new Intrinsic.Result("md5: Invalid arguments") : new Intrinsic.Result(Computer.Md5Sum(var2.value));
```

**Validation and control-flow checks**

```csharp
if ((context.interpreter as GreyInterpreter).hostData.IsPendingSshSec())
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `reverse`

Reverse a list in place.

**Source:** uploaded text, starting at line 3901.

**Signature**

```text
reverse()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | List | Receiver |

**Implementation note:** Mutates the list and returns null.

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
if (var3 is ValList)
```

**Selected side effects / delegated operations**

```csharp
((ValList) var3).values.Reverse();
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `split`

Split a string.

**Source:** uploaded text, starting at line 3910.

**Signature**

```text
split(pattern, regexOptions = "none")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |
| `pattern` | String | Required / no explicit default |
| `regexOptions` | String | `"none"` |

**Implementation note:** Regex operations use a 500 ms timeout.

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result("split: Invalid regex option");
return new Intrinsic.Result((Value) new ValList(values));
return new Intrinsic.Result((Value) new ValList(values));
throw new RuntimeException("split: operation timeout");
return new Intrinsic.Result(ex.Message);
throw new RuntimeException(ex.Message);
```

**Validation and control-flow checks**

```csharp
if (!(var4 is ValString) || var5 == null || var6 == null)
if (!((IEnumerable<string>) new string[6]
if (pattern.Length == 0)
if (pattern.Equals("."))
context.interpreter.hostData.AddOutput("<color=yellow>Warning: to split using the dot character you must use split(\"\\.\")</color>");
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `replace_regex`

Replace regex matches.

**Source:** uploaded text, starting at line 3965.

**Signature**

```text
replace_regex(pattern, newval, regexOptions = "none")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |
| `pattern` | String | Required / no explicit default |
| `newval` | String | Required / no explicit default |
| `regexOptions` | String | `"none"` |

**Implementation note:** Regex operations use a 500 ms timeout.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("replace: Invalid regex option");
return new Intrinsic.Result(str);
return new Intrinsic.Result(Regex.Replace(str, var8.value, var9.value, regexOptions, matchTimeout));
throw new RuntimeException("replace: operation timeout");
return new Intrinsic.Result(ex.Message);
throw new RuntimeException(ex.Message);
```

**Validation and control-flow checks**

```csharp
if (!(var7 is ValString) || var8 == null || var9 == null || var10 == null)
if (string.IsNullOrEmpty(var8.value))
if (!((IEnumerable<string>) new string[6]
if (string.IsNullOrEmpty(str))
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `is_match`

Test regex match.

**Source:** uploaded text, starting at line 4012.

**Signature**

```text
is_match(pattern, regexOptions = "none")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |
| `pattern` | String | Required / no explicit default |
| `regexOptions` | String | `"none"` |

**Implementation note:** Regex operations use a 500 ms timeout.

**Return paths (source expressions)**

```csharp
throw new RuntimeException("is_match: Invalid regex option");
return Regex.IsMatch(input, var12.value, regexOptions, matchTimeout) ? Intrinsic.Result.True : Intrinsic.Result.False;
throw new RuntimeException("is_match: operation timeout");
return Intrinsic.Result.False;
```

**Validation and control-flow checks**

```csharp
if (!(var11 is ValString) || var12 == null || var13 == null)
if (string.IsNullOrEmpty(var12.value))
if (!((IEnumerable<string>) new string[6]
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `matches`

Return regex matches.

**Source:** uploaded text, starting at line 4051.

**Signature**

```text
matches(pattern, regexOptions = "none")
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |
| `pattern` | String | Required / no explicit default |
| `regexOptions` | String | `"none"` |

**Implementation note:** Regex operations use a 500 ms timeout.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result("matches: Invalid regex option");
return new Intrinsic.Result((Value) result);
throw new RuntimeException("matches: operation timeout");
return new Intrinsic.Result(ex.Message);
throw new RuntimeException(ex.Message);
```

**Validation and control-flow checks**

```csharp
if (!(var14 is ValString) || var15 == null || var16 == null)
if (string.IsNullOrEmpty(var15.value))
if (!((IEnumerable<string>) new string[6]
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `trim`

Trim whitespace.

**Source:** uploaded text, starting at line 4098.

**Signature**

```text
trim()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |

**Return paths (source expressions)**

```csharp
return var17 is ValString ? new Intrinsic.Result(((ValString) var17).value.Trim()) : Intrinsic.Result.Null;
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `lastIndexOf`

Return last ordinal substring index.

**Source:** uploaded text, starting at line 4105.

**Signature**

```text
lastIndexOf(searchStr)
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | Receiver |
| `searchStr` | String | Required / no explicit default |

**Return paths (source expressions)**

```csharp
return Intrinsic.Result.Null;
return new Intrinsic.Result((double) ((ValString) var18).value.LastIndexOf(str, StringComparison.Ordinal));
```

**Validation and control-flow checks**

```csharp
if (!(var18 is ValString) || var19 == null)
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

## `to_int`

Parse numeric value (not necessarily an integer).

**Source:** uploaded text, starting at line 4117.

**Signature**

```text
to_int()
```

| Parameter | Type | Default |
|---|---|---|
| `self` | String or value (see implementation) | `0.0` |

**Implementation note:** Existing numbers are returned unchanged; strings are parsed as doubles using invariant culture. An unparseable string is returned unchanged.

**Return paths (source expressions)**

```csharp
return new Intrinsic.Result(self);
return double.TryParse(self.ToString(), NumberStyles.Any, (IFormatProvider) CultureInfo.InvariantCulture, out result) ? new Intrinsic.Result(result) : new Intrinsic.Result(self);
return Intrinsic.Result.Null;
```

**Validation and control-flow checks**

```csharp
case ValNumber _:
case ValString _:
```

Return expressions are quoted from the decompilation; internal variables and helper calls are not GreyScript syntax.

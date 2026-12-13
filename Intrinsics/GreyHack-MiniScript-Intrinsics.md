# Grey Hack — MiniScript Core Intrinsics API Reference

## Quick reference

| Signature | Return |
|---|---:|
| `abs(x = 0)` | Number |
| `acos(x = 0)` | Number |
| `asin(x = 0)` | Number |
| `atan(y = 0, x = 1)` | Number |
| `bitwise(operator, num1, num2)` | Number or null |
| `bitAnd(i = 0, j = 0)` | Number |
| `bitOr(i = 0, j = 0)` | Number |
| `bitXor(i = 0, j = 0)` | Number |
| `char(codePoint = 65)` | String |
| `ceil(x = 0)` | Number |
| `code(self)` | Number |
| `cos(radians = 0)` | Number |
| `floor(x = 0)` | Number |
| `funcRef()` | Map |
| `hash(obj)` | Number or null |
| `hasIndex(self, index)` | Number or null |
| `indexes(self)` | List or null |
| `indexOf(self, value, after)` | Number, map key or null |
| `insert(self, index, value)` | List or string |
| `join(self, delimiter = " ")` | String or receiver |
| `len(self)` | Number or null |
| `list()` | Map |
| `log(x = 0, base = 10)` | Number |
| `lower(self)` | String or receiver |
| `map()` | Map |
| `number()` | Map |
| `pi()` | Number |
| `print(s = "", replace_text = 0, parse_newlines = 1)` | Null |
| `pop(self)` | Value, key or null |
| `pull(self)` | Value, key or null |
| `push(self, value)` | Receiver or null |
| `range(from = 0, to = 0, step)` | List |
| `remove(self, k)` | Number, null or string |
| `replace(self, oldval, newval, maxCount)` | Receiver |
| `round(x = 0, decimalPlaces = 0)` | Number |
| `rnd(seed)` | Number |
| `sign(x = 0)` | Number |
| `sin(radians = 0)` | Number |
| `slice(seq, from = 0, to)` | List, string or null |
| `sort(self, byKey, ascending = 1)` | Receiver |
| `sqrt(x = 0)` | Number |
| `str(x = "")` | String |
| `string()` | Map |
| `shuffle(self)` | Null |
| `sum(self)` | Number |
| `tan(radians = 0)` | Number |
| `time()` | Number |
| `upper(self)` | String or receiver |
| `val(self = 0)` | Number or null |
| `values(self)` | List or receiver |
| `wait(seconds = 1)` | Null |
| `yield()` | Null |

## API reference

### `abs`

**Signature:** `abs(x = 0)`  
**Returns:** Number  


Absolute value.

### `acos`

**Signature:** `acos(x = 0)`  
**Returns:** Number  


Inverse cosine in radians; outside [-1,1] produces NaN.

### `asin`

**Signature:** `asin(x = 0)`  
**Returns:** Number  


Inverse sine in radians; outside [-1,1] produces NaN.

### `atan`

**Signature:** `atan(y = 0, x = 1)`  
**Returns:** Number  


atan(y) when x is 1; otherwise atan2(y,x), in radians.

### `bitwise`

**Signature:** `bitwise(operator, num1, num2)`  
**Returns:** Number or null  


Signed 64-bit integer operations &, |, ^, ~, <<, >>, >>>. Operands are converted from doubles to long, result converted back to double; large integers may lose precision. Missing or nonnumeric num2 is treated as zero. Unsupported operator or invalid first operand returns null. Shift counts follow C# long shift semantics (low six bits).

### `bitAnd`

**Signature:** `bitAnd(i = 0, j = 0)`  
**Returns:** Number  


Integer bitwise AND using GetLocalInt (32-bit).

### `bitOr`

**Signature:** `bitOr(i = 0, j = 0)`  
**Returns:** Number  


Integer bitwise OR using GetLocalInt (32-bit).

### `bitXor`

**Signature:** `bitXor(i = 0, j = 0)`  
**Returns:** Number  


Integer bitwise XOR using GetLocalInt (32-bit).

### `char`

**Signature:** `char(codePoint = 65)`  
**Returns:** String  


Converts Unicode code point to string; GreyInterpreter.IsValidUnicodeChar must approve it, otherwise IndexException.

### `ceil`

**Signature:** `ceil(x = 0)`  
**Returns:** Number  


Rounds toward positive infinity.

### `code`

**Signature:** `code(self)`  
**Returns:** Number  


First Unicode code point of receiver converted to string; empty string or disallowed code point throws IndexException.

### `cos`

**Signature:** `cos(radians = 0)`  
**Returns:** Number  


Cosine of radians.

### `floor`

**Signature:** `floor(x = 0)`  
**Returns:** Number  


Rounds toward negative infinity.

### `funcRef`

**Signature:** `funcRef()`  
**Returns:** Map  


Returns the VM's cached function type map. Initially an empty map copied from FunctionType; no built-in name/signature methods are registered. Custom entries belong to this VM's type map, not individual function metadata.

### `hash`

**Signature:** `hash(obj)`  
**Returns:** Number or null  


Calls the object's Hash method; null input returns null. Throws during SSH encryption configuration. Not established as a cryptographic hash.

### `hasIndex`

**Signature:** `hasIndex(self, index)`  
**Returns:** Number or null  


Checks list/string numeric index (including negative indices) or map key. Unsupported receiver returns null.

### `indexes`

**Signature:** `indexes(self)`  
**Returns:** List or null  


Returns map keys or zero-based list/string indices; converts internal ValNull keys to null. String indices count UTF-16 units.

### `indexOf`

**Signature:** `indexOf(self, value, after)`  
**Returns:** Number, map key or null  


Finds matching value in list/map or ordinal substring in string. Optional after starts search after that index/key; negative sequence indices below -1 are adjusted by length. Returns null if not found. Map order follows key enumeration.

### `insert`

**Signature:** `insert(self, index, value)`  
**Returns:** List or string  


Inserts at numeric index; negative indices add length+1. Mutates lists and returns same receiver; strings return a new string. Missing/non-number index, invalid type or out-of-range index throws.

### `join`

**Signature:** `join(self, delimiter = " ")`  
**Returns:** String or receiver  


Joins list elements converted to strings; null elements become empty fields. Delimiter maximum 128 UTF-16 units; checks ValList.maxSize. Non-list returned unchanged.

### `len`

**Signature:** `len(self)`  
**Returns:** Number or null  


List count, map count or string UTF-16 length; unsupported type returns null.

### `list`

**Signature:** `list()`  
**Returns:** Map  


Returns cached per-VM list type map, copied from ListType.

### `log`

**Signature:** `log(x = 0, base = 10)`  
**Returns:** Number  


Logarithm of x in supplied base; uses natural log when base is within 1e-6 of 2.718282.

### `lower`

**Signature:** `lower(self)`  
**Returns:** String or receiver  


Lowercases strings using .NET ToLower; other values unchanged.

### `map`

**Signature:** `map()`  
**Returns:** Map  


Returns cached per-VM map type map, copied from MapType.

### `number`

**Signature:** `number()`  
**Returns:** Map  


Returns cached per-VM number type map; initial map is empty.

### `pi`

**Signature:** `pi()`  
**Returns:** Number  


Returns Math.PI.

### `print`

**Signature:** `print(s = "", replace_text = 0, parse_newlines = 1)`  
**Returns:** Null  


Outputs s (null becomes literal null). Numeric replace_text flag requests output replacement; numeric parse_newlines flag controls newline parsing. Delegates to hostData.AddOutput.

### `pop`

**Signature:** `pop(self)`  
**Returns:** Value, key or null  


Removes and returns last list item or first enumerated map key (not value); empty returns null. GreyMap game objects reject this operation.

### `pull`

**Signature:** `pull(self)`  
**Returns:** Value, key or null  


Removes first list item or first enumerated map key; empty returns null. GreyMap objects reject it.

### `push`

**Signature:** `push(self, value)`  
**Returns:** Receiver or null  


Appends to list or adds map key with value 1; returns same receiver. Rejects self-insertion, null map key and GreyMap objects.

### `range`

**Signature:** `range(from = 0, to = 0, step)`  
**Returns:** List  


Inclusive sequence from start to end, default step chosen by direction. Explicit numeric step overrides; zero throws. Checks capacity against ValList.maxSize. Invalid capacity may throw LimitExceededException.

### `remove`

**Signature:** `remove(self, k)`  
**Returns:** Number, null or string  


Map removes key and returns 1/0; GreyMap rejected. List removes index (negative supported) and returns null. String removes first ordinal occurrence and returns new string or original. Null list/string argument and invalid receiver throw.

### `replace`

**Signature:** `replace(self, oldval, newval, maxCount)`  
**Returns:** Receiver  


Replaces matching values in map/list in place; null maxCount means unlimited, explicit maxCount below 1 does nothing. GreyMap rejected. Direct string invocation throws; string.replace is bound to replace_regex instead.

### `round`

**Signature:** `round(x = 0, decimalPlaces = 0)`  
**Returns:** Number  


Rounds to decimal places, capped at 15; negative places round to powers of ten. Uses .NET midpoint-to-even rounding.

### `rnd`

**Signature:** `rnd(seed)`  
**Returns:** Number  


Returns random double in [0,1). Non-null seed resets interpreter RNG using integer seed; shared with shuffle.

### `sign`

**Signature:** `sign(x = 0)`  
**Returns:** Number  


Returns -1, 0 or 1; Math.Sign rejects NaN.

### `sin`

**Signature:** `sin(radians = 0)`  
**Returns:** Number  


Sine of radians.

### `slice`

**Signature:** `slice(seq, from = 0, to)`  
**Returns:** List, string or null  


Returns shallow list copy or substring with exclusive end; negative bounds relative to length, start clamped to zero and end to length. Omitted end uses length. Empty interval gives empty list/string. Compiler slice syntax calls this intrinsic.

### `sort`

**Signature:** `sort(self, byKey, ascending = 1)`  
**Returns:** Receiver  


Stable LINQ sort of list, mutating it and returning it. Optional byKey selects map field or nested list index; ascending defaults to 1. Non-list or fewer than two entries unchanged. Source directly indexes nested list with negative index in some cases; use nonnegative keys to avoid possible errors.

### `sqrt`

**Signature:** `sqrt(x = 0)`  
**Returns:** Number  


Square root; negative input gives NaN.

### `str`

**Signature:** `str(x = "")`  
**Returns:** String  


Converts value to string; null becomes empty string. Function formatting delegates to ToString, not defined here.

### `string`

**Signature:** `string()`  
**Returns:** Map  


Returns cached per-VM string type map, copied from StringType.

### `shuffle`

**Signature:** `shuffle(self)`  
**Returns:** Null  


Shuffles list entries or map values among existing keys in place, using interpreter RNG. GreyMap rejected.

### `sum`

**Signature:** `sum(self)`  
**Returns:** Number  


Sums DoubleValue of list entries or map values; other types return zero. Null entries are not guarded in this implementation.

### `tan`

**Signature:** `tan(radians = 0)`  
**Returns:** Number  


Tangent of radians.

### `time`

**Signature:** `time()`  
**Returns:** Number  


Returns VM runTime; not wall-clock date/time.

### `upper`

**Signature:** `upper(self)`  
**Returns:** String or receiver  


Uppercases string using .NET ToUpper; other values unchanged.

### `val`

**Signature:** `val(self = 0)`  
**Returns:** Number or null  


Number returned unchanged; string parsed with invariant culture and NumberStyles.Any, failed parse returns 0. Other types return null.

### `values`

**Signature:** `values(self)`  
**Returns:** List or receiver  


Map values copied into list; strings split into UTF-16 code units. List and other values returned unchanged.

### `wait`

**Signature:** `wait(seconds = 1)`  
**Returns:** Null  


Flushes pending output and waits via cancellable Task.Delay; accepted interval approximately 0.01–300 seconds, converted to integer milliseconds. Handles pending script stop. Outside limits throws.

### `yield`

**Signature:** `yield()`  
**Returns:** Null  


Sets VM yielding flag; does not specify a timed delay.

## Type-map bindings

Each type accessor lazily copies its initial map into the current VM. The following bindings are explicit in the source.

| Type map | Built-in methods |
|---|---|
| `funcRef` | None |
| `list` | `hasIndex`, `indexes`, `indexOf`, `insert`, `join`, `len`, `pop`, `pull`, `push`, `shuffle`, `sort`, `sum`, `remove`, `replace`, `values`, `reverse` |
| `string` | `hasIndex`, `indexes`, `indexOf`, `insert`, `code`, `len`, `lower`, `val`, `remove`, `replace` → `replace_regex`, `split`, `upper`, `values`, `to_int`, `trim`, `lastIndexOf`, `is_match`, `matches` |
| `map` | `hasIndex`, `indexes`, `indexOf`, `len`, `pop`, `push`, `pull`, `shuffle`, `sum`, `remove`, `replace`, `values` |
| `number` | None |

## Grey Hack extensions

The type maps also bind methods registered in the separately supplied BasicIntrinsics class. See [Grey Hack Basic Intrinsics](GreyHack-Basic-Intrinsics.md) for implementations. `string.replace` is explicitly an alias of `replace_regex`, not the standard collection `replace`.

## Illustrative examples

```greyscript
print(bitwise("&", 12, 10)) // 8
print(range(3, 1)) // [3, 2, 1]
items = [3, 1, 2]
items.sort
print(items)
print(slice(items, -2))
```

## Function references

`funcRef` returns a map with no initial methods (lines 123–127 and 922–926). The source does not expose function names. To verify how custom methods resolve on function values, inspect ValFunction and ValSeqElem. To verify function string representations, inspect ValFunction.ToString.

## Scopes 
`globals` returns a map of all registered vars,maps and lists in within the codespace. 

```greyscript
a = function(x)
    print(x)
end function

b= 3

c = "Hello World"

print globals.indexes
```
Output:
> [function(x),b,c]

`locals` returns a map of all locals within a function. 
```greyscript
a = function(x)
    b = "hello world"
    c = 4
    return locals
end function

print a(null)
```
Output:
> [{"x":null,"b":"hello world", "c": 4}]

## Scope and omissions

`globals`, `locals`, `outer`, are not registered in this class. They may be implemented elsewhere or unavailable; this file alone does not establish support.

`reverse`, `split`, `replace_regex`, `to_int`, `trim`, `lastIndexOf`, `is_match`, and `matches` are bound from other classes rather than registered here.

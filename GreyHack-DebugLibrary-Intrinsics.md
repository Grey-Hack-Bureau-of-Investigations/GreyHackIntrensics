# Grey Hack — Debug Library Intrinsics API Reference

> Unofficial, source-derived GreyScript reference for the in-game simulated library debugging API. Based on `DebugLibraryIntrinsics` in `Assembly-CSharp.dll`, MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`. Covers all four registered intrinsics. No game version was supplied.

## Contents

- [Conventions](#conventions)
- [Quick reference](#quick-reference)
- [scan_debuglib](#scan_debuglib)
- [apply_patch](#apply_patch)
- [unit_testing](#unit_testing)
- [payload](#payload)
- [Shared validation](#shared-validation)
- [Unverified implementation details](#unverified-implementation-details)

## Conventions

Signatures use the exact registered names and parameter order. `self` is the debug-library receiver map and would normally be implicit in an object-method call. The class does not expose the factory that creates the receiver or the public method aliases. Examples assume that `debugLib` is an existing valid receiver and that the registered names are exposed unchanged; they have not been tested in-game.

All file paths, memory areas, users and vulnerabilities discussed here are simulated Grey Hack objects, not operating-system resources.

## Quick reference

| Intrinsic signature | Return type | Purpose |
|---|---|---|
| [`scan_debuglib(self)`](#scan_debuglib) | String / null | Display the debugging challenge and numbered source code. |
| [`apply_patch(self, path)`](#apply_patch) | String / null | Validate corrected code and record a patch. |
| [`unit_testing(self, error_lines)`](#unit_testing) | String / null | Check the submitted challenge line numbers. |
| [`payload(self, memZone, pathFile = "")`](#payload) | List / string / null | Obtain simulated partial objects associated with a challenge memory area. |

Returned strings may represent success, failure, or informational output. Do not treat every non-null result as successful. No explicit runtime exceptions are thrown by this class, but delegated methods may throw exceptions not handled here.

## scan_debuglib

Display the debugging challenge associated with the referenced library, unless its challenge patch has already been applied.

### Syntax

```greyscript
scan_debuglib(self)
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `self` | Debug-library map | Required | Receiver associated with a library and its challenge. |

### Returns

| Result | Meaning |
|---|---|
| String | Challenge description, optional additional descriptions, and numbered erroneous code. |
| `No potential issues have been found` | The patch for the receiver's challenge seed is already applied. |
| `error: file not found` | The receiver map does not resolve to a debug-library helper. |
| `null` | Wrong receiver type or referenced file is not a library file. |

### Behavior

The library contents are deserialized as a `Library`. The implementation checks `IsPatchApplied(challengeSeed)` before reading the challenge description and code. Each source line is numbered starting at 1 with a minimum width of two digits (`01`, `02`, etc.). Empty lines are preserved by the split operation. The report ends each numbered line with a newline.

Illustrative output layout (placeholders are not literal game output):

```text
Potential problems have been found in the following code:

<challenge description>

<optional additional descriptions>

01: <source line>
02: <source line>
```

### Example

```greyscript
report = debugLib.scan_debuglib()
if report != null then print(report)
```

This operation does not explicitly modify the library in the supplied implementation.

**Source:** lines 25–52.

## apply_patch

Read a non-binary simulated file containing corrected challenge code, validate it against the expected solution, and record the patch in the library.

### Syntax

```greyscript
apply_patch(self, path)
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `self` | Debug-library map | Required | Receiver associated with the library to patch. |
| `path` | String | Required | Path to the file containing corrected code. |

### Returns

| Exact result | Meaning |
|---|---|
| `The patch has been applied correctly.` | Patch recorded and filesystem synchronized. |
| `The patch had already been applied.` | The challenge seed is already marked as patched. |
| `error: The file to apply the patch cannot be binary` | Patch file is missing or binary (both conditions share this message). |
| `error: The patch code is not correct.` | `CodeComparer.IsCodeCorrect` rejected the supplied content. |
| `error: file not found` | Receiver does not resolve to a debug-library helper. |
| `null` | Invalid argument types or target is not a library file. |

### Path resolution

Relative paths are prefixed with the interpreter's `currentPath`, then `//` is replaced with `/`. Absolute paths are otherwise passed through unchanged. The lookup occurs on the computer associated with the debug-library helper, which is not necessarily the script's local computer. No additional path canonicalization is shown in this intrinsic.

### Behavior and side effects

1. Resolve the debug-library receiver.
2. Read the patch file and reject missing or binary files.
3. Compare the file contents to `challenge.CorrectCode` using `CodeComparer`.
4. Confirm the target is a library and acquire a filesystem lock.
5. Check whether this challenge seed is already patched.
6. Call `Library.AddPatch(challengeSeed)`, serialize the library back to its file, and synchronize the filesystem database.

The corrected code is validated, but it is not directly copied into the library by this method. The library's serialized patch state is updated instead. The already-applied check occurs **after** patch-file validation.

### Example

```greyscript
result = debugLib.apply_patch("/home/user/corrected.src")
print(result)
```

The example path is illustrative; the file must already exist on the associated simulated computer and contain the correct challenge solution.

**Source:** lines 53–94.

## unit_testing

Submit the source-line numbers identified as erroneous in the in-game debugging challenge.

### Syntax

```greyscript
unit_testing(self, error_lines)
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `self` | Debug-library map | Required | Receiver associated with the debugging challenge. |
| `error_lines` | List | Required | Source-line numbers submitted for verification. Numeric integers are the intended representation; each element is converted using `IntValue()`. |

### Returns

| Result | Meaning |
|---|---|
| String beginning `Starting testing in selected lines...` | The line-number submission passed; generated challenge information follows. |
| `Error: Previous unit test failed. Access denied.` | The player's zero-day request record is already marked as having failed unit testing. |
| `Test failed: No potential issues have been found` | The challenge is already patched. |
| Failure string ending `Suspicious activity on the API. Access blocked.` | The submitted lines were rejected and the player record was marked as failed. |
| `error: file not found` | Receiver does not resolve to a debug-library helper. |
| `null` | Invalid argument types or target is not a library file. |

### Validation and state

The code checks the player's existing failure status before testing the library. It converts submitted elements to integers, removes duplicates from both the submitted list and expected list, and delegates comparison to `ErrorChecker.AreErrorLinesCorrect`. Exact ordering rules and conversion behavior for nonnumeric elements are not established by this class.

On success, the method initializes `Random` using the challenge seed and calls `GenerateZeroDayVulnerability`. It returns text from `VulnRandomMethods.PrintInfo()` and the generated vulnerability's `PrintInfo()`. Their precise output formats are not supplied.

On a rejected submission, the method calls `FailedUnitTesting()` and synchronizes the player's zero-day request record. The implementation does not establish the duration or reset conditions of the resulting block.

> **Warning:** An incorrect submission can block subsequent unit testing. This is not a harmless trial-and-error validation function.

### Example signature usage

```greyscript
// identifiedLines is a list of independently reviewed challenge line numbers.
result = debugLib.unit_testing(identifiedLines)
print(result)
```

There is no generic correct line list; it depends on the particular generated challenge.

**Source:** lines 95–134.

## payload

Return a list of simulated partial objects for the library's generated challenge memory area.

### Syntax

```greyscript
payload(self, memZone, pathFile = "")
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `self` | Debug-library map | Required | Receiver associated with the library. |
| `memZone` | String | Required | Memory-area identifier checked against the generated challenge. |
| `pathFile` | String | `""` | Requested simulated resource path for a returned File object; defaults to the helper's associated file path when empty. |

### Returns

| Result | Meaning |
|---|---|
| List | Generated partial object values; may be empty. |
| `Error: The file must be a library` | Referenced file is not a library. |
| `Error: The library is patched against this vulnerability.` | Generated challenge seed is marked as patched. |
| `Failed: No vulnerabilities have been found in the specified memory area.` | Memory-area identifier did not match. |
| String beginning `Error acquiring partial object file. Unable to access to resource: ` | Requested simulated filesystem resource was not found; the path is appended. |
| `error: file not found` | Receiver does not resolve to a debug-library helper. |
| `null` | Invalid argument types, unresolved file, or incorrect library location. |

An incorrect library location also emits the following message through `hostData.AddOutput` rather than returning it as a string:

```text
Payload failed. The library must be found on the /lib path
```

### Returned object types

| Type | Description |
|---|---|
| Computer | Partial Computer map registered with the associated simulated computer. |
| File | Partial File map for the requested simulated resource. |
| MetaLib | Additional partial MetaLib value when the File resource is itself a library. |

The method constructs partial maps from intrinsic names supplied by `VulnRandomMethods.GetPObjects`. It explicitly handles Computer and File types; other types are skipped. There is no explicit Shell or Disk case in the supplied switch. Available methods, object count, ordering guarantees and capability sets are not documented by this class.

### Conditions and side effects

The referenced file must be a library in `/lib`, and its generated challenge must not be patched. The memory-area string is compared using `Equals`. File resource lookup passes the requested path directly to the associated computer's filesystem without the explicit relative-path resolution used in `apply_patch`.

Access labels are assigned by the challenge generator. The code preserves the labels `root` and `guest`; other labels are resolved to a simulated account. Computer and MetaLib creation propagate relevant bounce or remote-access information. These values do not imply unrestricted capabilities: the returned maps are explicitly partial objects.

After object construction, if `GetNumPatches()` is greater than zero, the method calls `ResetNumPatches()`, serializes the library, and synchronizes the simulated filesystem under a lock. The effect of that reset on individual patch records cannot be established without the `Library` implementation. The function does not explicitly check the player's unit-testing failure flag; other layers may impose additional restrictions.

### Example return-type handling

```greyscript
// result is the value returned by an in-game payload call.
if typeof(result) == "list" then
    for object in result
        print(typeof(object))
    end for
else
    print(result)
end if
```

This example illustrates handling the heterogeneous result without assuming that each partial object exposes a complete interface.

**Source:** lines 135–230.

## Shared validation

All four intrinsics use the internal `CheckStatus` helper after checking their initial argument types.

```text
CheckStatus(context, receiver, out helperValFile)
```

This is a private C# helper, **not** a registered GreyScript intrinsic. It resolves the receiver through `interpreter.hostData.GetDebugLibrary`. A missing helper produces the exact string `error: file not found`; otherwise the helper returns the internal `Intrinsic.Result.True` sentinel and the calling intrinsic continues. That sentinel is not the documented public success result of any of these four intrinsics.

| Validation | Outcome |
|---|---|
| Receiver is not a GreyMap | null |
| Required string/list argument has wrong type | null |
| Receiver has no associated debug-library helper | `error: file not found` |
| Library is patched | Method-specific informational or error string; `apply_patch` checks after validating corrected code. |

No explicit length limits for strings, patch files, or submitted lists are imposed in this class. Any limits in underlying APIs remain unknown.

**Source:** lines 233–241 and each caller.

## Unverified implementation details

The following classes or methods would be needed to expand or verify the reference:

| Class / method | Information needed |
|---|---|
| `HelperScript.HelperValDebugLibrary` / `GetDebugLibrary` | Receiver lifecycle, permissions, and associated resource metadata. |
| Debug-library factory and method bindings | Public object acquisition and method aliases. |
| `ChallengeGenerator` / `Challenge` | Challenge structure, seed generation, and descriptions. |
| `CodeComparer.IsCodeCorrect` | Code equivalence and accepted patch formatting. |
| `ErrorChecker.AreErrorLinesCorrect` | Line-number comparison semantics. |
| `ZeroDayPlayerInfo` | Failure-block duration and reset rules. |
| `VulnRandomMethods` | Printed output format and partial-object capability definitions. |
| `Library` | Patch state semantics and generated challenge behavior. |
| `GreyInterpreter.CreateMetaLib` / `HelperScript.AddComputer` / `AddFile` | Partial object method bindings and lifecycle. |

This reference documents the supplied implementation only. Public method syntax and illustrative examples have not been verified in-game. Line references correspond to the supplied Markdown source, including its opening code fence.

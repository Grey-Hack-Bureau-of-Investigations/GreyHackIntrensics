# Grey Hack — GUI Intrinsics API Reference

> Unofficial, source-derived GreyScript reference. Based on the supplied decompiled `GuiIntrinsics` class in `Assembly-CSharp.dll` (MVID `1F75A0BD-AD84-4615-9AF1-B8AF38F95011`). Covers all 23 registered intrinsics. No game version was supplied.

## Contents

- [Conventions and limits](#conventions-and-limits)
- [Quick reference](#quick-reference)
- [Window management](#window-management)
- [Widget creation](#widget-creation)
- [Widget updates](#widget-updates)
- [Window lifecycle](#window-lifecycle)
- [Event handling](#event-handling)
- [Example application](#example-application)
- [Unverified implementation details](#unverified-implementation-details)

## Conventions and limits

Signatures below use the exact registered intrinsic names and parameter order. `self` is the receiver map, not an argument normally supplied in object-method syntax. Example method calls are illustrative: the provided class does not expose the maps that bind intrinsics to public GreyScript method names. In particular, `show`, `close`, and `remove` may be aliases. Examples have not been executed in Grey Hack.

| Constraint | Limit |
|---|---:|
| Window title | 64 UTF-16 code units |
| Widget ID | 1–32 UTF-16 code units |
| Widget text (when `HasText` applies), or `set_text` | 4,000 UTF-16 code units |
| Items in a list | 100 |
| Length of each item | 64 UTF-16 code units |
| Default window size | 400 × 300 |
| Default visible rows | 5 |

All `add_*` methods share `AddWidget`: a valid receiver map is needed, and `id` must be a nonempty string. Depending on `GuiState.HasText`, `HasItems`, `HasValue`, and `HasRows`, the helper validates additional arguments. Values are converted using `GuiState.RawValue`; a failed conversion returns an invalid-arguments string. The exact accepted value types and ranges are not visible. Item lists must contain only strings. Numeric rows are converted to integers. IDs exceeding the limit throw; invalid or empty IDs return an error string. ID uniqueness and parent compatibility are not established here.

### Error handling

- `true`: successful mutation or lifecycle action.
- `null`: missing receiver/host, unavailable result or failed delegated operation, depending on intrinsic.
- String such as `add_label: Invalid arguments`: a returned error value, not necessarily an exception.
- Runtime exception: explicit size violations or prohibited encryption-configuration use, where applicable.

Do not assume a non-null return is always successful: some failures return strings.

## Quick reference

| Intrinsic signature | Result |
|---|---|
| [`create_window(title, width = 400, height = 300)`](#create_window) | Window value |
| [`add_label(self, id, text = "")`](#add_label) | Widget map / null |
| [`add_button(self, id, text = "")`](#add_button) | Widget map / null |
| [`add_input(self, id, value = "", isPassword = 0)`](#add_input) | Widget map / null |
| [`add_textarea(self, id, value = "", rows = 5)`](#add_textarea) | Widget map / null |
| [`add_checkbox(self, id, text = "", value = 0)`](#add_checkbox) | Widget map / null |
| [`add_dropdown(self, id, items = [], value = 0)`](#add_dropdown) | Widget map / null |
| [`add_list(self, id, items = [], value = -1, rows = 5)`](#add_list) | Widget map / null |
| [`add_progress(self, id, value = 0)`](#add_progress) | Widget map / null |
| [`add_row(self, id)`](#add_row) | Widget map / null |
| [`add_column(self, id)`](#add_column) | Widget map / null |
| [`set_text(self, text)`](#set_text) | true / null |
| [`set_value(self, value)`](#set_value) | true / null |
| [`set_items(self, items)`](#set_items) | true / null |
| [`set_enabled(self, enabled)`](#set_enabled) | true / null |
| [`set_visible(self, visible)`](#set_visible) | true / null |
| [`set_color(self, color)`](#set_color) | true / null |
| [`remove_widget(self)`](#remove_widget) | true / null |
| [`get_value(self)`](#get_value) | Value / null |
| [`show_window(self)`](#show_window) | true / null |
| [`close_window(self)`](#close_window) | true / null |
| [`wait_event(self)`](#wait_event) | Event map / null |
| [`poll_event(self)`](#poll_event) | Event map / null |

The table shows normal results, not every error path.

## Window management

### create_window

Creates a GUI window through the interpreter.

```text
create_window(title, width = 400, height = 300)
```

**Parameters:** `title`: string, at most 64 UTF-16 code units; `width`, `height`: numbers converted to integers.

**Returns:** Interpreter-provided window value; `null` if host data is unavailable.

**Notes:** Invalid argument types return an error string; oversized title or pending SSH encryption configuration throws a runtime exception. Dimension bounds are not shown.

```greyscript
window = create_window("My App", 600, 400)
```

*Source: supplied `GuiIntrinsics`, lines 23–42.*

## Widget creation

### add_label

Adds a label.

```text
add_label(self, id, text = "")
```

**Parameters:** `text`: string, maximum 4,000 units.

**Returns:** Widget map or `null`.

```greyscript
label = window.add_label("status", "Ready")
```

*Source: supplied `GuiIntrinsics`, lines 44–48.*

### add_button

Adds a button.

```text
add_button(self, id, text = "")
```

**Parameters:** `text`: string, maximum 4,000 units.

**Returns:** Widget map or `null`.

```greyscript
button = window.add_button("run", "Run")
```

*Source: supplied `GuiIntrinsics`, lines 49–53.*

### add_input

Adds a single-line input or password widget.

```text
add_input(self, id, value = "", isPassword = 0)
```

**Parameters:** `value`: initial value, default string; `isPassword`: number interpreted as boolean (0 = normal input, 1 = password).

**Returns:** Widget map or `null`.

**Notes:** Non-numeric `isPassword` returns an error string. Password masking does not establish secure storage.

```greyscript
input = window.add_input("name", "")
password = window.add_input("password", "", 1)
```

*Source: supplied `GuiIntrinsics`, lines 54–59.*

### add_textarea

Adds a multiline text area.

```text
add_textarea(self, id, value = "", rows = 5)
```

**Parameters:** `value`: initial value, default string; `rows`: number converted to integer.

**Returns:** Widget map or `null`.

```greyscript
area = window.add_textarea("notes", "", 8)
```

*Source: supplied `GuiIntrinsics`, lines 60–65.*

### add_checkbox

Adds a checkbox.

```text
add_checkbox(self, id, text = "", value = 0)
```

**Parameters:** `text`: string; `value`: initial state, numeric default 0.

**Returns:** Widget map or `null`.

```greyscript
check = window.add_checkbox("enabled", "Enabled", 1)
```

*Source: supplied `GuiIntrinsics`, lines 66–71.*

### add_dropdown

Adds a dropdown selection control.

```text
add_dropdown(self, id, items = [], value = 0)
```

**Parameters:** `items`: list of strings; `value`: initial selection, numeric default 0.

**Returns:** Widget map or `null`.

**Notes:** Index rules and out-of-range behavior are not shown.

```greyscript
dropdown = window.add_dropdown("mode", ["Basic", "Advanced"], 0)
```

*Source: supplied `GuiIntrinsics`, lines 72–77.*

### add_list

Adds a list selection control.

```text
add_list(self, id, items = [], value = -1, rows = 5)
```

**Parameters:** `items`: list of strings; `value`: initial selection, numeric default -1; `rows`: number converted to integer.

**Returns:** Widget map or `null`.

**Notes:** The meaning of -1 is not established by this file; it likely represents no selection.

```greyscript
listbox = window.add_list("results", ["First", "Second"], -1, 6)
```

*Source: supplied `GuiIntrinsics`, lines 78–84.*

### add_progress

Adds a progress widget.

```text
add_progress(self, id, value = 0)
```

**Parameters:** `value`: initial progress, numeric default 0.

**Returns:** Widget map or `null`.

**Notes:** Progress range and clamping are not shown.

```greyscript
progress = window.add_progress("progress", 0)
```

*Source: supplied `GuiIntrinsics`, lines 85–89.*

### add_row

Adds a row layout container.

```text
add_row(self, id)
```

**Parameters:** No additional arguments.

**Returns:** Widget map or `null`.

**Notes:** Child nesting and layout behavior are delegated to the GUI implementation.

```greyscript
row = window.add_row("actions")
```

*Source: supplied `GuiIntrinsics`, lines 90–93.*

### add_column

Adds a column layout container.

```text
add_column(self, id)
```

**Parameters:** No additional arguments.

**Returns:** Widget map or `null`.

**Notes:** Child nesting and layout behavior are delegated to the GUI implementation.

```greyscript
column = window.add_column("content")
```

*Source: supplied `GuiIntrinsics`, lines 94–97.*

## Widget updates

### set_text

Updates the target text.

```text
set_text(self, text)
```

**Parameters:** `text`: string, maximum 4,000 units.

**Returns:** `true` on success; `null` if target is unavailable or update fails.

**Notes:** Invalid text type returns an error string; oversized text throws.

```greyscript
label.set_text("Complete")
```

*Source: supplied `GuiIntrinsics`, lines 98–111.*

### set_value

Updates the target value.

```text
set_value(self, value)
```

**Parameters:** `value`: forwarded to the GUI implementation; accepted types depend on target.

**Returns:** `true` on success; otherwise `null`.

```greyscript
input.set_value("New value")
```

*Source: supplied `GuiIntrinsics`, lines 112–119.*

### set_items

Replaces the target item list.

```text
set_items(self, items)
```

**Parameters:** `items`: list of strings (maximum 100 items, 64 units each).

**Returns:** `true` on success; otherwise `null`, or an error string for invalid list/type.

**Notes:** Oversized list or item throws. Selection reset behavior is not shown.

```greyscript
dropdown.set_items(["One", "Two"])
```

*Source: supplied `GuiIntrinsics`, lines 120–132.*

### set_enabled

Changes whether a target is enabled.

```text
set_enabled(self, enabled)
```

**Parameters:** `enabled`: number interpreted as boolean.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-numeric argument returns an error string.

```greyscript
button.set_enabled(0)
```

*Source: supplied `GuiIntrinsics`, lines 133–144.*

### set_visible

Changes target visibility.

```text
set_visible(self, visible)
```

**Parameters:** `visible`: number interpreted as boolean.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-numeric argument returns an error string.

```greyscript
label.set_visible(1)
```

*Source: supplied `GuiIntrinsics`, lines 145–156.*

### set_color

Changes target color.

```text
set_color(self, color)
```

**Parameters:** `color`: string forwarded to GUI implementation.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-string argument returns an error string. Supported color formats are unknown.

```greyscript
label.set_color("#00FF00") // format unverified
```

*Source: supplied `GuiIntrinsics`, lines 157–168.*

### remove_widget

Removes a widget.

```text
remove_widget(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Receiver lookup uses the name `remove`; public method alias is unverified.

```greyscript
label.remove_widget() // binding unverified
```

*Source: supplied `GuiIntrinsics`, lines 169–175.*

### get_value

Reads the target value.

```text
get_value(self)
```

**Parameters:** No additional arguments.

**Returns:** GUI-provided value, or `null` if unavailable.

**Notes:** Return type is widget-dependent; exact mapping is not shown.

```greyscript
value = input.get_value
```

*Source: supplied `GuiIntrinsics`, lines 176–185.*

## Window lifecycle

### show_window

Shows a GUI window.

```text
show_window(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Receiver lookup uses `show`; public method alias is unverified.

```greyscript
window.show_window() // binding unverified
```

*Source: supplied `GuiIntrinsics`, lines 186–192.*

### close_window

Closes a GUI window.

```text
close_window(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Receiver lookup uses `close`; public method alias is unverified.

```greyscript
window.close_window() // binding unverified
```

*Source: supplied `GuiIntrinsics`, lines 193–199.*

## Event handling

### wait_event

Requests the next GUI event through WaitGuiEvent. Intended for waiting on an event.

```text
wait_event(self)
```

**Parameters:** No additional arguments.

**Returns:** Event map or `null`.

**Notes:** Requires host data; throws during pending SSH encryption configuration. Calls RemoveScriptLimit and ResetRouterCache before waiting. Blocking details and event fields are not shown.

```greyscript
event = window.wait_event
```

*Source: supplied `GuiIntrinsics`, lines 200–217.*

### poll_event

Requests a GUI event through PollGuiEvent. Intended for polling.

```text
poll_event(self)
```

**Parameters:** No additional arguments.

**Returns:** Event map or `null`.

**Notes:** Requires host data; throws during pending SSH encryption configuration. Exact polling behavior and event fields are not shown.

```greyscript
event = window.poll_event
```

*Source: supplied `GuiIntrinsics`, lines 218–233.*

## Example application

Illustrative GreyScript example using registered names as method names. Verify the receiver bindings in the game before use. This example does not assume any event-map keys.

```greyscript
window = create_window("GUI Demo", 500, 350)
status = window.add_label("status", "Ready")
name = window.add_input("name", "")
mode = window.add_dropdown("mode", ["Basic", "Advanced"], 0)
run = window.add_button("run", "Run")
window.show_window() // may be exposed as show

event = window.wait_event
if event != null then
    print(event)
end if
```

Inspect the event map before implementing dispatch by widget ID or event type. No event keys can be confirmed from this source.

## Unverified implementation details

The supplied file registers and validates the API, but delegates much of the actual GUI behavior. To complete the documentation, inspect these additional types or methods in the assembly:

| Type or method | Information to verify |
|---|---|
| `GreyInterpreter.CreateGuiWindow` | Window object structure, dimension limits, method bindings |
| `GreyInterpreter.AddGuiWidget` | Widget object structure, parent rules, duplicate IDs, nesting |
| `GuiState.HasText`, `HasItems`, `HasValue`, `HasRows` | Exact widget properties |
| `GuiState.RawValue` | Accepted value types, ranges, selection indexing |
| GUI `GetValue`, `SetValue`, `SetItems` | Return types and mutation behavior |
| GUI `SetColor` | Supported color formats and widget types |
| GUI `SetText`, `SetEnabled`, `SetVisible` | Supported target types |
| `GreyInterpreter.WaitGuiEvent`, `PollGuiEvent` | Event map keys, event types, blocking and closure behavior |
| GUI map construction / intrinsic bindings | Actual method names, including `show`, `close`, `remove` |

The limits and registered signatures in this reference are directly supported by the supplied class. Usage examples and inferred control semantics are not runtime-tested. This document does not claim to cover other Grey Hack intrinsic classes.

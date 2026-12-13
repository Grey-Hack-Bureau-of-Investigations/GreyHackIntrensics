# Grey Hack — GUI Intrinsics API Reference

## Overview

Covers 23 registered intrinsics for Grey Hack windows, widgets, and events.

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

Signatures below use the exact registered intrinsic names and parameter order. `self` is the receiver map, not an argument normally supplied in object-method syntax. Example method calls are illustrative: the provided class does not expose the maps that bind intrinsics to public GreyScript method names. In particular, `show`, `close`, and `remove` may be aliases.

Run each example on its own. Each creates its window and any widgets it needs before trying the operation. If your window or widget exposes the shorter names, use show, close, or remove in place of show_window, close_window, or remove_widget.

| Constraint | Limit UTF-16 |
|---|---:|
| Window title | 64 |
| Widget ID | 1–32 |
| Widget text (when `HasText` applies), or `set_text` | 4,000 |
| Items in a list | 100 |
| Length of each item | 64 |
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
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)
```

## Widget creation

### add_label

Adds a label.

```text
add_label(self, id, text = "")
```

**Parameters:** `text`: string, maximum 4,000 units.

**Returns:** Widget map or `null`.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("status", "Ready")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")
```

### add_button

Adds a button.

```text
add_button(self, id, text = "")
```

**Parameters:** `text`: string, maximum 4,000 units.

**Returns:** Widget map or `null`.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("run", "Run")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")
```

### add_input

Adds a single-line input or password widget.

```text
add_input(self, id, value = "", isPassword = 0)
```

**Parameters:** `value`: initial value, default string; `isPassword`: number interpreted as boolean (0 = normal input, 1 = password).

**Returns:** Widget map or `null`.

**Notes:** Non-numeric `isPassword` returns an error string. Password masking does not establish secure storage.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

input = window.add_input("name", "")
if input == null then exit("Could not create input.")
if typeof(input) == "string" then exit(input)
password = window.add_input("password", "", 1)
if password == null then exit("Could not create password.")
if typeof(password) == "string" then exit(password)
if window.show_window() != true then exit("Could not show window.")
```

### add_textarea

Adds a multiline text area.

```text
add_textarea(self, id, value = "", rows = 5)
```

**Parameters:** `value`: initial value, default string; `rows`: number converted to integer.

**Returns:** Widget map or `null`.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

area = window.add_textarea("notes", "", 8)
if area == null then exit("Could not create area.")
if typeof(area) == "string" then exit(area)
if window.show_window() != true then exit("Could not show window.")
```

### add_checkbox

Adds a checkbox.

```text
add_checkbox(self, id, text = "", value = 0)
```

**Parameters:** `text`: string; `value`: initial state, numeric default 0.

**Returns:** Widget map or `null`.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

check = window.add_checkbox("enabled", "Enabled", 1)
if check == null then exit("Could not create check.")
if typeof(check) == "string" then exit(check)
if window.show_window() != true then exit("Could not show window.")
```

### add_dropdown

Adds a dropdown selection control.

```text
add_dropdown(self, id, items = [], value = 0)
```

**Parameters:** `items`: list of strings; `value`: initial selection, numeric default 0.

**Returns:** Widget map or `null`.

**Notes:** Index rules and out-of-range behavior are not shown.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

dropdown = window.add_dropdown("mode", ["Basic", "Advanced"], 0)
if dropdown == null then exit("Could not create dropdown.")
if typeof(dropdown) == "string" then exit(dropdown)
if window.show_window() != true then exit("Could not show window.")
```

### add_list

Adds a list selection control.

```text
add_list(self, id, items = [], value = -1, rows = 5)
```

**Parameters:** `items`: list of strings; `value`: initial selection, numeric default -1; `rows`: number converted to integer.

**Returns:** Widget map or `null`.

**Notes:** The meaning of -1 is not established by this file; it likely represents no selection.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

listbox = window.add_list("results", ["First", "Second"], -1, 6)
if listbox == null then exit("Could not create listbox.")
if typeof(listbox) == "string" then exit(listbox)
if window.show_window() != true then exit("Could not show window.")
```

### add_progress

Adds a progress widget.

```text
add_progress(self, id, value = 0)
```

**Parameters:** `value`: initial progress, numeric default 0.

**Returns:** Widget map or `null`.

**Notes:** Progress range and clamping are not shown.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

progress = window.add_progress("progress", 0)
if progress == null then exit("Could not create progress.")
if typeof(progress) == "string" then exit(progress)
if window.show_window() != true then exit("Could not show window.")
```

### add_row

Adds a row layout container.

```text
add_row(self, id)
```

**Parameters:** No additional arguments.

**Returns:** Widget map or `null`.

**Notes:** Child nesting and layout behavior are delegated to the GUI implementation.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

row = window.add_row("actions")
if row == null then exit("Could not create row.")
if typeof(row) == "string" then exit(row)
if window.show_window() != true then exit("Could not show window.")
```

### add_column

Adds a column layout container.

```text
add_column(self, id)
```

**Parameters:** No additional arguments.

**Returns:** Widget map or `null`.

**Notes:** Child nesting and layout behavior are delegated to the GUI implementation.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

column = window.add_column("content")
if column == null then exit("Could not create column.")
if typeof(column) == "string" then exit(column)
if window.show_window() != true then exit("Could not show window.")
```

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
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("status", "Ready")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")

if label.set_text("Complete") != true then print("set_text failed.")
```

### set_value

Updates the target value.

```text
set_value(self, value)
```

**Parameters:** `value`: forwarded to the GUI implementation; accepted types depend on target.

**Returns:** `true` on success; otherwise `null`.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

input = window.add_input("name", "Guest")
if input == null then exit("Could not create input.")
if typeof(input) == "string" then exit(input)
if window.show_window() != true then exit("Could not show window.")

if input.set_value("New value") != true then print("set_value failed.")
```

### set_items

Replaces the target item list.

```text
set_items(self, items)
```

**Parameters:** `items`: list of strings (maximum 100 items, 64 units each).

**Returns:** `true` on success; otherwise `null`, or an error string for invalid list/type.

**Notes:** Oversized list or item throws. Selection reset behavior is not shown.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

dropdown = window.add_dropdown("mode", ["Basic", "Advanced"], 0)
if dropdown == null then exit("Could not create dropdown.")
if typeof(dropdown) == "string" then exit(dropdown)
if window.show_window() != true then exit("Could not show window.")

if dropdown.set_items(["One", "Two"]) != true then print("set_items failed.")
```

### set_enabled

Changes whether a target is enabled.

```text
set_enabled(self, enabled)
```

**Parameters:** `enabled`: number interpreted as boolean.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-numeric argument returns an error string.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("run", "Run")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")

if button.set_enabled(0) != true then print("set_enabled failed.")
```

### set_visible

Changes target visibility.

```text
set_visible(self, visible)
```

**Parameters:** `visible`: number interpreted as boolean.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-numeric argument returns an error string.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("details", "Task details")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")

if label.set_visible(0) != true then print("set_visible failed.")
```

### set_color

Changes target color.

```text
set_color(self, color)
```

**Parameters:** `color`: string forwarded to GUI implementation.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Non-string argument returns an error string. Supported color formats are unknown. The example shows where a hex color string would go.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("status", "Ready")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")

if label.set_color("#00FF00") != true then print("set_color failed.")
```

### remove_widget

Removes a widget.

```text
remove_widget(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Receiver lookup uses the name `remove`; public method alias is unverified.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("status", "Loading...")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")

if label.remove_widget() != true then print("remove_widget failed.")
```

### get_value

Reads the target value.

```text
get_value(self)
```

**Parameters:** No additional arguments.

**Returns:** GUI-provided value, or `null` if unavailable.

**Notes:** Return type is widget-dependent; exact mapping is not shown.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

input = window.add_input("name", "Guest")
if input == null then exit("Could not create input.")
if typeof(input) == "string" then exit(input)
if window.show_window() != true then exit("Could not show window.")

// Read the current value, initially Guest.
value = input.get_value()
if value != null then print(value)
```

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
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

label = window.add_label("welcome", "Welcome!")
if label == null then exit("Could not create label.")
if typeof(label) == "string" then exit(label)
if window.show_window() != true then exit("Could not show window.")
```

### close_window

Closes a GUI window.

```text
close_window(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Receiver lookup uses `close`; public method alias is unverified.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("done", "Done")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")

// Click Done to generate an event. Any event will close this demo.
event = window.wait_event()
if event != null then
    if window.close_window() != true then print("Could not close window.")
end if
```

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
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("run", "Run")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")

// Click Run to generate a GUI event.
event = window.wait_event()
if event != null then
    print(event)
else
    print("No event returned.")
end if
```

### poll_event

Requests a GUI event through PollGuiEvent. Intended for polling.

```text
poll_event(self)
```

**Parameters:** No additional arguments.

**Returns:** Event map or `null`.

**Notes:** Requires host data; throws during pending SSH encryption configuration. Exact polling behavior and event fields are not shown.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("run", "Run")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")

// Check once for an event that is already queued.
event = window.poll_event()
if event != null then
    print(event)
else
    print("No event returned.")
end if
```

## Example application

This demo builds a form and updates its status label with the current name after the first GUI event. The event can come from any control.

```greyscript
window = create_window("GUI Demo", 500, 350)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

status = window.add_label("status", "Ready")
if status == null then exit("Could not create status.")
if typeof(status) == "string" then exit(status)
name = window.add_input("name", "")
if name == null then exit("Could not create name.")
if typeof(name) == "string" then exit(name)
mode = window.add_dropdown("mode", ["Basic", "Advanced"], 0)
if mode == null then exit("Could not create mode.")
if typeof(mode) == "string" then exit(mode)
run = window.add_button("run", "Run")
if run == null then exit("Could not create run.")
if typeof(run) == "string" then exit(run)
if window.show_window() != true then exit("Could not show window.")

// Enter a name or interact with a control to generate an event.
event = window.wait_event()
if event != null then
    currentName = name.get_value()
    if currentName != null then
        if status.set_text("Name: " + currentName) != true then print("Could not update the label.")
    end if
end if
```

Inspect the event map before implementing dispatch by widget ID or event type. No event keys can be confirmed from this source.

## Unverified implementation details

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

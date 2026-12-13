# Grey Hack — GUI Intrinsics API Reference

## Overview

Covers 23 registered intrinsics for Grey Hack windows, widgets, and events.

## Contents

- [Conventions and limits](#conventions-and-limits)
  - [Widget capabilities](#widget-capabilities)
  - [Widget values](#widget-values)
- [Quick reference](#quick-reference)
- [Window management](#window-management)
- [Widget creation](#widget-creation)
- [Widget updates](#widget-updates)
- [Window lifecycle](#window-lifecycle)
- [Event handling](#event-handling)
  - [Event structure](#event-structure)
- [Example application](#example-application)

## Conventions and limits

Signatures below use the exact registered intrinsic names and parameter order. `self` is the receiver map, not an argument normally supplied in object-method syntax. Examples use the registered names. Depending on the public object bindings, `show`, `close`, and `remove` may be aliases.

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
| Window width (clamped) | 200–1,600 |
| Window height (clamped) | 120–1,000 |
| Visible list/textarea rows (clamped) | 3–20 |
| Widgets per window | 64 |
| Value-reporting widgets per window | 32 |
| Input/password value length | 256 |
| Textarea value length | 2,000 |
| Reserved input text capacity per window | 8,192 |
| Total list items per window | 400 |
| Combined widget captions and item text | 12,000 |
| Pending events | 16 |
| Event value entries | 32 |
| Individual event value length | 2,000 |
| Combined event value length | 8,256 |

All `add_*` methods require a valid window or container and a nonempty string ID. IDs must be unique throughout the window, including nested widgets. Only rows and columns can contain children. Invalid parents return `null`; duplicate IDs and exceeded resource budgets throw runtime exceptions. Item lists must contain only strings. Numeric dimensions and rows are converted to integers before clamping.

Only one window may be open per GUI state. Removing widgets releases their allocated capacity. Input capacity is reserved by widget type, not by current text length: each input/password reserves 256 units and each textarea reserves 2,000. For example, four textareas reserve 8,000 units, leaving insufficient capacity for a single-line input.

### Widget capabilities

| Widget | Text | Value | Items | Rows | Color | Enabled | Event values |
|---|---|---|---|---|---|---|---|
| Label | Yes | — | — | — | — | — | — |
| Button | Yes | — | — | — | Yes | Yes | — |
| Input | — | Yes | — | — | — | Yes | Yes |
| Password | — | Yes | — | — | — | Yes | Yes |
| TextArea | — | Yes | — | Yes | — | Yes | Yes |
| Checkbox | Yes | Yes | — | — | — | Yes | Yes |
| Dropdown | — | Yes | Yes | — | — | Yes | Yes |
| List | — | Yes | Yes | Yes | — | Yes | Yes |
| Progress | — | Yes | — | — | Yes | — | — |
| Row | — | — | — | — | Yes | — | — |
| Column | — | — | — | — | Yes | — | — |

All widget types support `set_visible`. Only Row and Column support child widgets.

### Widget values

| Widget | Type | Accepted values |
|---|---|---|
| Input / Password | String | Up to 256 UTF-16 units; no CR or LF |
| TextArea | String | Up to 2,000 UTF-16 units; multiline allowed |
| Checkbox | Number | Converted to 0 or 1 using boolean conversion |
| Dropdown | Number | Integer index 0 to item count minus 1; 0 if empty |
| List | Number | Integer index 0 to item count minus 1; -1 for no selection |
| Progress | Number | 0 through 1 inclusive |

Invalid argument types can return an error string during creation; invalid values that pass type conversion throw a runtime exception. Progress values are not clamped.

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

**Notes:** Invalid argument types return an error string; oversized title or pending SSH encryption configuration throws a runtime exception. Dimensions are clamped to 200–1,600 wide and 120–1,000 high. Creating a second window before closing the first throws `create_window: a window is already open`.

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

**Parameters:** `value`: string, maximum 256 UTF-16 units, no CR/LF; `isPassword`: number interpreted as boolean (0 = normal input, 1 = password).

**Returns:** Widget map or `null`.

**Notes:** Non-numeric `isPassword` returns an error string. Password masking does not establish secure storage. Password values are included as strings in event snapshots.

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

**Parameters:** `value`: string, maximum 2,000 UTF-16 units; `rows`: number converted to integer and clamped to 3–20.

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

**Parameters:** `text`: string; `value`: numeric state, converted to 0 or 1; default 0.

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

**Notes:** Selection is zero-based. An empty dropdown accepts index 0. Fractional or out-of-range indexes throw an invalid-value exception.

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

**Notes:** Use -1 for no selection, otherwise a zero-based integer item index. Visible rows are clamped to 3–20. All list controls combined may contain at most 400 items.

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

**Notes:** Accepts numbers from 0 to 1 inclusive; invalid values throw rather than clamp. Progress is excluded from event snapshots.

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

**Notes:** May contain widgets and nested rows or columns. Child IDs must still be unique across the window.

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

**Notes:** May contain widgets and nested rows or columns. Child IDs must still be unique across the window.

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

**Notes:** Only labels, buttons and checkboxes support text. Invalid text type returns an error string; unsupported targets, oversized text or exceeded window text budget throw.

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

**Parameters:** `value`: string for input/password/textarea; number for checkbox/dropdown/list/progress. See Widget values above.

**Returns:** `true` on success; `null` for an unavailable widget. Unsupported widgets or invalid values throw.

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

**Notes:** Only dropdowns and lists support items. Oversized lists/items, unsupported widgets or exceeded window budgets throw. Resets dropdown selection to 0 and list selection to -1.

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

**Notes:** Non-numeric argument returns an error string. Only buttons and value-reporting controls can be disabled; unsupported widgets throw. Disabled widgets cannot trigger events.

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

**Notes:** Non-numeric argument returns an error string. All widgets support visibility. Hiding a container also prevents events from its descendants.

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

**Parameters:** `color`: string in exact `#RRGGBB` hexadecimal format.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Only buttons, progress bars, rows and columns support color. Non-string arguments return an error string; unsupported widgets or invalid colors throw. Named colors, short hex and alpha channels are not supported.

```greyscript
window = create_window("Widget demo", 400, 300)
if window == null then exit("Could not create window.")
if typeof(window) == "string" then exit(window)

button = window.add_button("run", "Run")
if button == null then exit("Could not create button.")
if typeof(button) == "string" then exit(button)
if window.show_window() != true then exit("Could not show window.")

if button.set_color("#00FF00") != true then print("set_color failed.")
```

### remove_widget

Removes a widget.

```text
remove_widget(self)
```

**Parameters:** No additional arguments.

**Returns:** `true` on success; otherwise `null`.

**Notes:** Removing a row or column recursively removes all descendants and releases their resource budgets. `remove` may be the public alias.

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

**Notes:** Returns a string for input/password/textarea, a number for checkbox/dropdown/list/progress, or `null` for widgets without values or unavailable widgets. User-entered values update the stored state when an event is consumed.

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

**Notes:** Repeated calls on the same valid window succeed without scheduling another show operation. `show` may be the public alias.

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

**Notes:** Removes the window and all its widget state and pending events. Existing handles become invalid. `close` may be the public alias.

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
if event != null and event.type != "close" then
    if window.close_window() != true then print("Could not close window.")
end if
```

## Event handling

### Event structure

Both event methods return a map with the following fields when an event is available:

| Key | Type | Description |
|---|---|---|
| `type` | String | Lowercase event type |
| `id` | String / null | Triggering widget ID; null for close |
| `values` | Map | Snapshot of all current value-reporting widgets keyed by ID |

| Event type | Trigger |
|---|---|
| `click` | Button interaction |
| `close` | Window closure |
| `submit` | Single-line input or password submission |
| `change` | Checkbox, dropdown or list change |

```greyscript
// Example event map
{
    "type": "click",
    "id": "run",
    "values": {"name": "Guest", "mode": 0}
}
```

Events are queued FIFO, up to 16 pending. Events for an unshown window, mismatched window ID, full queue, or disabled/hidden triggering widget are ignored. Hidden ancestors also prevent events. Invalid widget values in an incoming event are ignored rather than replacing stored values. Snapshots contain all value-reporting widgets, including hidden or disabled widgets and passwords, but exclude progress bars. Consuming a close event removes the window after producing the snapshot.


### wait_event

Requests the next GUI event through WaitGuiEvent. Intended for waiting on an event.

```text
wait_event(self)
```

**Parameters:** No additional arguments.

**Returns:** Event map or `null`.

**Notes:** Requires host data; throws during pending SSH encryption configuration. Calls RemoveScriptLimit and ResetRouterCache before waiting. See Event structure below. Exact interpreter-level blocking and cancellation behavior is not established.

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

**Notes:** Requires host data; throws during pending SSH encryption configuration. See Event structure below. Returns `null` when no event is available; exact interpreter-level synchronization is not established.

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

while true
	if window.show() != true then exit("Could not show window.")
	event = window.wait_event()
	if event != null and event.type != "close" then
    	currentName = event.values["name"]
    	if currentName != null then
        	if status.set_text("Name: " + currentName) != true then print("Could not update the label.")
    	end if
	end if
end while
```

Use `event.type`, `event.id`, and `event.values` to dispatch events. 
A close event invalidates the window and widget handles do not update widgets after consuming it.

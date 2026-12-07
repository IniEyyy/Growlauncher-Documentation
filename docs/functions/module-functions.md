# Module Functions

## Overview

Module functions provide capabilities for creating UI modules, managing categories, shortcuts, and sending notifications in Growlauncher.

Icons are Material Icons names. The launcher resolves each icon string reflectively as `androidx.compose.material.icons.rounded.<Name>`, so `"Verified"`, `"SportsEsports"`, `"Settings"`, and `"Info"` are valid examples. An unknown name falls back to the warning icon.

## Functions

---

### sendDialog()
`sendDialog(dialog:Dialog)`
- **Description**: Send a GL dialog
- **Parameters**: 
    - `dialog: [Dialog](/structs/dialog#dialog)` - Dialog object
- **Returns**: 
    - None
- **Example**:
    ```lua
    sendDialog({title="Ey", message="HEY"})
    ```

---

### addCategory()
`addCategory(name:string, icon:string)`
- **Description**: Add UI category
- **Parameters**: 
    - `name: string` - Category name
    - `icon: string` - Material Icons Rounded name, for example `Verified` or `SportsEsports`
- **Returns**: 
    - None
- **Example**:
    ```lua
    addCategory("Tools", "Verified")
    ```

---

### addShortcut()
`addShortcut(name:string)`
- **Description**: Add shortcut
- **Parameters**: 
    - `name: string` - Shortcut name
- **Returns**: 
    - None
- **Example**:
    ```lua
    addShortcut("FindPath")
    ```

---

### removeShortcut()
`removeShortcut(name:string)`
- **Description**: Remove shortcut
- **Parameters**: 
    - `name: string` - Shortcut name
- **Returns**: 
    - None
- **Example**:
    ```lua
    removeShortcut("FindPath")
    ```

---

### requireModule()
`requireModule(name:string)`
- **Description**: Requires module
- **Parameters**: 
    - `name: string` - Module name
- **Returns**: 
    - None
- **Example**:
    ```lua
    requireModule("IniEy")
    ```

---

### addIntoModule()
`addIntoModule(json:string, category:string)`
- **Description**: Adds a JSON-defined module to a category
- **Parameters**: 
    - `json: string` - JSON module definition
    - `category: string` - Module category
- **Returns**: 
    - None
- **Note**:
    - `text` is the label and `alias` is the value key passed to `onvalue` and `editValue`. If `alias` is empty, `text` is used.
    - Icons follow the same Material Icons Rounded names as `addCategory`.
    - See [Item Types](#item-types) for every `type`, its fields, and the callback payload.
- **Example**:
    ```lua
    addIntoModule([[{
      "text": "ModFly",
      "alias": "ModFly",
      "type": "toggle",
      "icon": "Flight",
      "default": false
    }]], "IniEy")
    editToggle("ModFly", true)
    ```
- **Dropdown example**:
    ```lua
    addIntoModule([[{
      "type": "dropdown",
      "text": "Platform",
      "alias": "platform",
      "value": "[\"Android\", \"Windows\"]",
      "default": 0,
      "description": "Login platform"
    }]], "IniEy")
    ```

---

### sendNotification()
`sendNotification(text:string)`
- **Description**: Send notification popup
- **Parameters**: 
    - `text: string` - Notification text
- **Returns**: 
    - None
- **Example**:
    ```lua
    sendNotification("Saved!")
    ```

---

## Item Types

`addIntoModule` takes one JSON object per call. The `type` field selects the native item. Items that send a value use `alias` as the key, falling back to `text` when `alias` is empty. The integer codes delivered to `onvalue` are listed in [Hooks & Callbacks](/hooks/#type-codes).

### Shared Fields

| Field | Type | Description |
| :- | :- | :- |
| `type` | `string` | Item type |
| `text` | `string?` | Label, defaults to `No Name` |
| `alias` | `string?` | Value key for `onvalue` and `editValue`; defaults to `text` |
| `icon` | `string?` | Material Icons Rounded name for types that show an icon |
| `description` | `string?` | Supporting text |
| `setup` | `boolean?` | Internal saved-state flag, usually omitted |

### Controls

| Type | Fields | `onvalue` |
| :- | :- | :- |
| `toggle` | `default:boolean`, `description`, `autosave`, `expandable`, `list_child`, `always_expand` | type `0`, boolean |
| `toggle_button` | `default:boolean` | type `0`, boolean |
| `slider` | `default:integer`, `min`, `max`, `step`, `use_dot` | type `1`, integer |
| `dropdown` | `value` JSON array string, `default:integer`, `description` | type `1`, zero-based index |
| `input_int` | `default:string`, `label`, `placeholder`, `icon` | type `1`, integer; text that is not a number is not sent |
| `input_string` | `default:string`, `label`, `placeholder`, `icon`, `multiline`, `line_count`, `hidden` | type `5`, string |
| `item_picker` | `item:string`, `default:string` | type `2`, item name |
| `simple_display` | `default` JSON array string, `description`, `icon` | type `1`, selected index |
| `tile_select` | `default:string`, `count:integer` | type `6`, JSON string |

`simple_display` labels come from a JSON array string in `default`. `tile_select` starts with an empty active list; its `default` field is stored for compatibility. A `tile_select` callback receives a JSON string with `list_active` and `sisi`.

### Actions and Display

| Type | Fields | Callback |
| :- | :- | :- |
| `button` | `background:boolean` | `onvalue` type `0`, boolean `false` on click |
| `dialog` | `support_text`, `menu` array | `onDialog(title, alias, isAccepted)` |
| `tooltip` | `support_text`, `icon`, `background` | none |
| `label` | - | none |
| `labelapp` | `description`, `icon` | none |
| `body` | `value` | none |
| `divider` | - | none |
| `display_list` | `default:string` | type `7`, JSON string |

`dialog` uses `text` as the title and `menu` as an array of child item objects. `display_list` is parsed in 7.0.38, but the Compose menu does not render it.

### Internal Types

`autocollect`, `module`, and `spammer_manager` are also parsed. They are used by the built-in menu and are not intended for custom modules.

### Examples

```lua
addIntoModule([[
{
  "type": "slider",
  "text": "Speed",
  "alias": "speed",
  "min": 0,
  "max": 8,
  "step": 1,
  "default": 3
}
]], "Tools")

addIntoModule([[
{
  "type": "input_int",
  "text": "Amount",
  "alias": "amount",
  "default": "1",
  "label": "Amount to add",
  "placeholder": "200",
  "icon": "SettingsInputComponent"
}
]], "Tools")

addIntoModule([[
{
  "type": "input_string",
  "text": "Name",
  "alias": "name",
  "default": "",
  "label": "Display name",
  "placeholder": "Growtopian",
  "icon": "PersonPinCircle"
}
]], "Tools")

addIntoModule([[
{
  "type": "item_picker",
  "text": "Item",
  "alias": "item",
  "item": "Blank",
  "default": "Blank"
}
]], "Tools")

addIntoModule([[
{
  "type": "tile_select",
  "text": "Tiles",
  "alias": "tiles",
  "count": 5,
  "default": "[]"
}
]], "Tools")
```

```lua
addIntoModule([[
{
  "type": "simple_display",
  "text": "Clothes",
  "alias": "clothes",
  "icon": "Checkroom",
  "description": "Click to unequip",
  "default": "[\"Hat\", \"Shirt\"]"
}
]], "Tools")

addIntoModule([[
{
  "type": "tooltip",
  "text": "Note",
  "support_text": "This option only works in a world.",
  "icon": "note_icon"
}
]], "Tools")

addIntoModule([[
{
  "type": "dialog",
  "text": "Confirm",
  "alias": "confirm",
  "support_text": "Apply changes?",
  "menu": [
    {
      "type": "button",
      "text": "Yes",
      "alias": "confirm_yes"
    }
  ]
}
]], "Tools")
```

# Hooks & Callbacks

## Overview

Hook functions allow you to intercept and respond to game events, packets, and UI events in Growlauncher.

## Hook Events

Available hook events that can be intercepted:

> The native dispatcher compares names as lowercase strings, and the official sample scripts register them in lowercase (`removeHook("ondraw")`). The camelCase names below are kept for readability; use the lowercase form when registering.

- `onVariant(var, pkt)` - Variant list received
  - `var: [VariantList](/structs/variants#variantlist)` - Variant data
  - `pkt: [TankPacket](/structs/tiles#tankpacket)` - Packet data

- `onGamePacket(pkt)` - Game packet received
  - `pkt: [TankPacket](/structs/tiles#tankpacket)` - Packet data

- `onSendPacketRaw(pkt)` - Raw packet being sent
  - `pkt: [TankPacket](/structs/tiles#tankpacket)` - Packet data

- `onSendPacket(type,pkt)` - Packet being sent
  - `type: number` - Packet type
  - `pkt: string` - Packet data

- `onValue(type,name,value)` - Value changed
  - `type: number` - Value type
  - `name: string` - Value name
  - `value: string|number|boolean|table` - Value data

- `onDrawImGui(deltaTime)` - ImGui drawing event
  - `deltaTime: number` - Time since last frame

- `onDraw(deltaTime)` - Drawing event
  - `deltaTime: number` - Time since last frame

- `onDialog(title,alias,isAccepted)` - Dialog response
  - `title: string` - Dialog title
  - `alias: string` - Dialog alias
  - `isAccepted: boolean` - Whether dialog was accepted

### onValue type codes

`onvalue` is called with the item code, the `alias` (falling back to `text`), and a type-specific value.

| Code | Item types | `value` |
| :- | :- | :- |
| `0` | `toggle`, `toggle_button`, `button` | boolean; `button` always sends `false` |
| `1` | `slider`, `dropdown`, `input_int`, `simple_display` | integer; `dropdown` and `simple_display` send a zero-based index |
| `2` | `item_picker` | item name string |
| `3` | `autocollect`, `spammer_manager` | JSON string for the built-in tools |
| `4` | `module` | not sent; the item opens its child items |
| `5` | `input_string` | string |
| `6` | `tile_select` | JSON string with `list_active` and `sisi` |
| `7` | `display_list` | JSON string; parsed but not rendered in 7.0.38 |

`dialog` reports through `onDialog` instead. `tooltip`, `label`, `labelapp`, `body`, and `divider` do not call `onvalue`. Item fields are listed in [Module Functions](module-functions#item-types).

## Functions

---

### addHook()
`addHook(func:function, name:string, noret?:boolean)`
- **Description**: Add event hook
- **Parameters**: 
    - `func: function` - Hook function
    - `name: string` - Hook name
    - `noret?: boolean` - No return (deprecated)
- **Returns**: 
    - None
- **Example**:
    ```lua
    addHook(onDraw, "ondraw")
    ```

---

### applyHook()
`applyHook()`
- **Description**: Apply hooks
- **Returns**: 
    - None
- **Example**:
    ```lua
    applyHook()
    ```

---

### removeHook()
`removeHook(name:string)`
- **Description**: Remove event hook
- **Parameters**: 
    - `name: string` - Hook name
- **Returns**: 
    - None
- **Example**:
    ```lua
    removeHook("ondraw")
    ```

---

### AddHookCallback()
`AddHookCallback(func:function, name:string)`
- **Description**: Low-level hook callback
- **Parameters**: 
    - `func: function` - Callback function
    - `name: string` - Callback name
- **Returns**: 
    - None
- **Example**:
    ```lua
    AddHookCallback(function(var, pkt)
        log("Variant received")
    end, "onvariant")
    ```

---

### CallHookCallback()
`CallHookCallback(name:string, ...)`
- **Description**: Call a registered hook callback
- **Parameters**: 
    - `name: string` - Callback name
    - `...` - Arguments to pass
- **Returns**: 
    - None
- **Example**:
    ```lua
    CallHookCallback("onvariant", { v1 = "TestBot" })
    ```

---

### RemoveHookCallback()
`RemoveHookCallback(name:string)`
- **Description**: Remove a hook callback
- **Parameters**: 
    - `name: string` - Callback name
- **Returns**: 
    - None
- **Example**:
    ```lua
    RemoveHookCallback("onvariant")
    ```

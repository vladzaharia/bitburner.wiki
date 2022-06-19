# Class: FocusManager

[_internal/classes/focus/_manager](../wiki/_internal.classes.focus._manager).FocusManager

Manages `IFocusable` objects, executing based on priority.

## Implements

- [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._manager.FocusManager#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.focus._manager.FocusManager#_ns)
- [\_registered](../wiki/_internal.classes.focus._manager.FocusManager#_registered)
- [name](../wiki/_internal.classes.focus._manager.FocusManager#name)

### Methods

- [canFocus](../wiki/_internal.classes.focus._manager.FocusManager#canfocus)
- [focus](../wiki/_internal.classes.focus._manager.FocusManager#focus)
- [getFocusTime](../wiki/_internal.classes.focus._manager.FocusManager#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._manager.FocusManager#getpriority)
- [register](../wiki/_internal.classes.focus._manager.FocusManager#register)
- [shouldRunInBackground](../wiki/_internal.classes.focus._manager.FocusManager#shouldruninbackground)

## Constructors

### constructor

• **new FocusManager**(`ns`)

Creates a new manager capable of handling multiple `IFocusable`s.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object |

#### Defined in

[_internal/classes/focus/_manager.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L25)

## Properties

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/focus/_manager.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L14)

___

### \_registered

• `Private` **\_registered**: [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)[] = `[]`

All registered focus actions.

#### Defined in

[_internal/classes/focus/_manager.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L17)

___

### name

• **name**: `string` = `"Manager"`

The name of the focusable.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[name](../wiki/_internal.interfaces.focus.IFocusable#name)

#### Defined in

[_internal/classes/focus/_manager.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L11)

## Methods

### canFocus

▸ **canFocus**(): `boolean`

Returns whether any registered focus actions are executable.

#### Returns

`boolean`

True if any registered actions are available, false otherwise.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)

#### Defined in

[_internal/classes/focus/_manager.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L41)

___

### focus

▸ **focus**(): `number`

Executes `focus()` on highest priority item which `canFocus()`.

#### Returns

`number`

Whether the focus action was successful.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[focus](../wiki/_internal.interfaces.focus.IFocusable#focus)

#### Defined in

[_internal/classes/focus/_manager.ts:50](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L50)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getFocusTime](../wiki/_internal.interfaces.focus.IFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_manager.ts:90](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L90)

___

### getPriority

▸ **getPriority**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_manager.ts:76](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L76)

___

### register

▸ **register**(`focusable`): `void`

Registers a new `IFocusable` with this manager.

#### Parameters

| Name | Type |
| :------ | :------ |
| `focusable` | [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable) |

#### Returns

`void`

#### Defined in

[_internal/classes/focus/_manager.ts:32](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L32)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Not applicable to the FocusManager.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldRunInBackground](../wiki/_internal.interfaces.focus.IFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_manager.ts:83](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L83)

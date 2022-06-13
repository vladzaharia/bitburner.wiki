# Class: FocusManager

[_internal/classes/focus/_manager](../wiki/_internal.classes.focus._manager).FocusManager

Manages `IFocusable` objects, executing based on priority.

## Implements

- [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._manager.FocusManager#constructor)

### Properties

- [\_registered](../wiki/_internal.classes.focus._manager.FocusManager#_registered)

### Methods

- [canFocus](../wiki/_internal.classes.focus._manager.FocusManager#canfocus)
- [focus](../wiki/_internal.classes.focus._manager.FocusManager#focus)
- [getPriority](../wiki/_internal.classes.focus._manager.FocusManager#getpriority)
- [register](../wiki/_internal.classes.focus._manager.FocusManager#register)

## Constructors

### constructor

• **new FocusManager**()

## Properties

### \_registered

• `Private` **\_registered**: `FocusableEntry`[] = `[]`

All registered focus actions.

#### Defined in

[_internal/classes/focus/_manager.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L16)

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

[_internal/classes/focus/_manager.ts:40](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L40)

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

[_internal/classes/focus/_manager.ts:49](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L49)

___

### getPriority

▸ **getPriority**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_manager.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L21)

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

[_internal/classes/focus/_manager.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L28)

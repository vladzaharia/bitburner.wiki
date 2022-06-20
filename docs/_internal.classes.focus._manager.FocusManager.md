# Class: FocusManager

[_internal/classes/focus/_manager](../wiki/_internal.classes.focus._manager).FocusManager

Manages `IFocusable` objects, executing based on priority.

**`implements`** IFocusable

## Implements

- [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._manager.FocusManager#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.focus._manager.FocusManager#_ns)
- [\_registered](../wiki/_internal.classes.focus._manager.FocusManager#_registered)
- [\_sleepTime](../wiki/_internal.classes.focus._manager.FocusManager#_sleeptime)
- [name](../wiki/_internal.classes.focus._manager.FocusManager#name)

### Methods

- [canFocus](../wiki/_internal.classes.focus._manager.FocusManager#canfocus)
- [clearFocus](../wiki/_internal.classes.focus._manager.FocusManager#clearfocus)
- [decrementFocusTime](../wiki/_internal.classes.focus._manager.FocusManager#decrementfocustime)
- [focus](../wiki/_internal.classes.focus._manager.FocusManager#focus)
- [getFocusTime](../wiki/_internal.classes.focus._manager.FocusManager#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._manager.FocusManager#getpriority)
- [isWorking](../wiki/_internal.classes.focus._manager.FocusManager#isworking)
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

[_internal/classes/focus/_manager.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L28)

## Properties

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/focus/_manager.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L15)

___

### \_registered

• `Private` **\_registered**: [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)[] = `[]`

All registered focus actions.

#### Defined in

[_internal/classes/focus/_manager.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L18)

___

### \_sleepTime

• `Private` **\_sleepTime**: `undefined` \| `number`

#### Defined in

[_internal/classes/focus/_manager.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L20)

___

### name

• **name**: `string` = `"Manager"`

The name of the focusable.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[name](../wiki/_internal.interfaces.focus.IFocusable#name)

#### Defined in

[_internal/classes/focus/_manager.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L12)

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

[_internal/classes/focus/_manager.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L44)

___

### clearFocus

▸ **clearFocus**(): `void`

Clear current focus.

#### Returns

`void`

#### Defined in

[_internal/classes/focus/_manager.ts:89](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L89)

___

### decrementFocusTime

▸ **decrementFocusTime**(): `number`

Decrement focus time and return the new value.

#### Returns

`number`

New focus time after decrementing.

#### Defined in

[_internal/classes/focus/_manager.ts:99](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L99)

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

[_internal/classes/focus/_manager.ts:53](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L53)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getFocusTime](../wiki/_internal.interfaces.focus.IFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_manager.ts:121](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L121)

___

### getPriority

▸ **getPriority**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_manager.ts:107](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L107)

___

### isWorking

▸ **isWorking**(): `boolean`

Check whether the player is focusing on something.

#### Returns

`boolean`

Whether the player is focusing on something.

#### Defined in

[_internal/classes/focus/_manager.ts:82](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L82)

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

[_internal/classes/focus/_manager.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L35)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Not applicable to the FocusManager.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldRunInBackground](../wiki/_internal.interfaces.focus.IFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_manager.ts:114](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L114)

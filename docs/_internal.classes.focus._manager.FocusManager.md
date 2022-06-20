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

- [\_currentFocusable](../wiki/_internal.classes.focus._manager.FocusManager#_currentfocusable)
- [\_ns](../wiki/_internal.classes.focus._manager.FocusManager#_ns)
- [\_registered](../wiki/_internal.classes.focus._manager.FocusManager#_registered)
- [\_sleepTime](../wiki/_internal.classes.focus._manager.FocusManager#_sleeptime)
- [name](../wiki/_internal.classes.focus._manager.FocusManager#name)

### Methods

- [canFocus](../wiki/_internal.classes.focus._manager.FocusManager#canfocus)
- [clearFocus](../wiki/_internal.classes.focus._manager.FocusManager#clearfocus)
- [decrementFocusTime](../wiki/_internal.classes.focus._manager.FocusManager#decrementfocustime)
- [focus](../wiki/_internal.classes.focus._manager.FocusManager#focus)
- [getCheckInterval](../wiki/_internal.classes.focus._manager.FocusManager#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus._manager.FocusManager#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus._manager.FocusManager#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._manager.FocusManager#getpriority)
- [isWorking](../wiki/_internal.classes.focus._manager.FocusManager#isworking)
- [register](../wiki/_internal.classes.focus._manager.FocusManager#register)
- [shouldContinueRunning](../wiki/_internal.classes.focus._manager.FocusManager#shouldcontinuerunning)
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

[_internal/classes/focus/_manager.ts:32](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L32)

## Properties

### \_currentFocusable

• `Private` **\_currentFocusable**: `undefined` \| [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

Currently executing focusable.

#### Defined in

[_internal/classes/focus/_manager.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L21)

___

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

Sleep time left.

#### Defined in

[_internal/classes/focus/_manager.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L24)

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

[_internal/classes/focus/_manager.ts:48](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L48)

___

### clearFocus

▸ **clearFocus**(): `void`

Clear current focus.

#### Returns

`void`

#### Defined in

[_internal/classes/focus/_manager.ts:99](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L99)

___

### decrementFocusTime

▸ **decrementFocusTime**(`decrement?`): `number`

Decrement focus time and return the new value.

#### Parameters

| Name | Type |
| :------ | :------ |
| `decrement` | `number` |

#### Returns

`number`

New focus time after decrementing.

#### Defined in

[_internal/classes/focus/_manager.ts:128](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L128)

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

[_internal/classes/focus/_manager.ts:57](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L57)

___

### getCheckInterval

▸ **getCheckInterval**(): `number`

Gets the check interval from the focusable, defaults to `DEFAULT_CHECK_INTERVAL`

#### Returns

`number`

Amount of time to wait in between soft-sleep checks.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getCheckInterval](../wiki/_internal.interfaces.focus.IFocusable#getcheckinterval)

#### Defined in

[_internal/classes/focus/_manager.ts:119](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L119)

___

### getDetailText

▸ **getDetailText**(): `string`

Not applicable to the FocusManager.

#### Returns

`string`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getDetailText](../wiki/_internal.interfaces.focus.IFocusable#getdetailtext)

#### Defined in

[_internal/classes/focus/_manager.ts:145](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L145)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Gets the focus time left, can be decremented using `decrementFocusTime`.

#### Returns

`number`

Time left to focus.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getFocusTime](../wiki/_internal.interfaces.focus.IFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_manager.ts:110](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L110)

___

### getPriority

▸ **getPriority**(): `number`

Not applicable to the FocusManager.

#### Returns

`number`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_manager.ts:152](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L152)

___

### isWorking

▸ **isWorking**(): `boolean`

Check whether the player is focusing on something.

#### Returns

`boolean`

Whether the player is focusing on something.

#### Defined in

[_internal/classes/focus/_manager.ts:92](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L92)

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

[_internal/classes/focus/_manager.ts:39](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L39)

___

### shouldContinueRunning

▸ **shouldContinueRunning**(): `boolean`

Check if current focusable needs to continue running.

#### Returns

`boolean`

True if it should continue, false otherwise.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldContinueRunning](../wiki/_internal.interfaces.focus.IFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/_manager.ts:138](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L138)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Not applicable to the FocusManager.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldRunInBackground](../wiki/_internal.interfaces.focus.IFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_manager.ts:159](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_manager.ts#L159)

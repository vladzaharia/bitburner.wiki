# Interface: IFocusable

[_internal/interfaces/focus](../wiki/_internal.interfaces.focus).IFocusable

## Implemented by

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)
- [`FocusManager`](../wiki/_internal.classes.focus._manager.FocusManager)

## Table of contents

### Properties

- [name](../wiki/_internal.interfaces.focus.IFocusable#name)

### Methods

- [canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)
- [focus](../wiki/_internal.interfaces.focus.IFocusable#focus)
- [getCheckInterval](../wiki/_internal.interfaces.focus.IFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.interfaces.focus.IFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.interfaces.focus.IFocusable#getfocustime)
- [getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.interfaces.focus.IFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.interfaces.focus.IFocusable#shouldruninbackground)

## Properties

### name

• **name**: `string`

The name of the focusable.

#### Defined in

[_internal/interfaces/focus.d.ts:3](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L3)

## Methods

### canFocus

▸ **canFocus**(): `boolean`

Checks whether we can focus on something.

#### Returns

`boolean`

Whether this action is available.

#### Defined in

[_internal/interfaces/focus.d.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L17)

___

### focus

▸ **focus**(): `number`

Execute focus using `ns.singularity`. If another item is focused on, will switch focus.

#### Returns

`number`

The time to sleep if successfully completed, `-1` otherwise.

#### Defined in

[_internal/interfaces/focus.d.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L24)

___

### getCheckInterval

▸ **getCheckInterval**(): `number`

Gets the check time while soft-sleeping.

#### Returns

`number`

How often to check if the task is complete.

#### Defined in

[_internal/interfaces/focus.d.ts:52](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L52)

___

### getDetailText

▸ **getDetailText**(): `string`

Gets the detail text used for text output.

#### Returns

`string`

Text to use for logs and toasts for this focusable.

#### Defined in

[_internal/interfaces/focus.d.ts:59](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L59)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Gets the focus time to wait after running the action.

#### Returns

`number`

The time to sleep before running the manager again.

#### Defined in

[_internal/interfaces/focus.d.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L45)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Defined in

[_internal/interfaces/focus.d.ts:10](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L10)

___

### shouldContinueRunning

▸ **shouldContinueRunning**(): `boolean`

Checks whether the task should keep on running.

#### Returns

`boolean`

True if this should continue running, false otherwise.

#### Defined in

[_internal/interfaces/focus.d.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L38)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Determines whether this action should run in the background or be focused on.

#### Returns

`boolean`

True if this can run in the background, False if it needs to be in the foreground.

#### Defined in

[_internal/interfaces/focus.d.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L31)

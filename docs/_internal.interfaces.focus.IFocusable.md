# Interface: IFocusable

[_internal/interfaces/focus](../wiki/_internal.interfaces.focus).IFocusable

## Implemented by

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)
- [`FocusManager`](../wiki/_internal.classes.focus._manager.FocusManager)

## Table of contents

### Methods

- [canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)
- [focus](../wiki/_internal.interfaces.focus.IFocusable#focus)
- [getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

## Methods

### canFocus

▸ **canFocus**(): `boolean`

Checks whether we can focus on something.

#### Returns

`boolean`

Whether this action is available.

#### Defined in

[_internal/interfaces/focus.d.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L14)

___

### focus

▸ **focus**(): `number`

Execute focus using `ns.singularity`. If another item is focused on, will switch focus.

#### Returns

`number`

The time to sleep if successfully completed, `-1` otherwise.

#### Defined in

[_internal/interfaces/focus.d.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L21)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Defined in

[_internal/interfaces/focus.d.ts:7](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/focus.d.ts#L7)

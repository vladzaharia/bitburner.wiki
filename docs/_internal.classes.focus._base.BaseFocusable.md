# Class: BaseFocusable

[_internal/classes/focus/_base](../wiki/_internal.classes.focus._base).BaseFocusable

Abstract class handling priority and sleep returns.

**`abstract`**

## Hierarchy

- **`BaseFocusable`**

  ↳ [`FactionFocusable`](../wiki/_internal.classes.focus.factions.FactionFocusable)

  ↳ [`ProgramFocusable`](../wiki/_internal.classes.focus.programs.ProgramFocusable)

## Implements

- [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)
- [\_priority](../wiki/_internal.classes.focus._base.BaseFocusable#_priority)
- [\_sleepTime](../wiki/_internal.classes.focus._base.BaseFocusable#_sleeptime)

### Methods

- [\_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus._base.BaseFocusable#focus)
- [getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

## Constructors

### constructor

• **new BaseFocusable**(`ns`, `priority`, `sleepTime?`)

Constructs a new focusable action.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `priority` | `number` | Priority this action should run at, lower first. |
| `sleepTime` | `number` | Time to sleep after a successful focus event, defaults to 15 minutes. |

#### Defined in

[_internal/classes/focus/_base.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L25)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/focus/_base.ts:10](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L10)

___

### \_priority

• `Private` **\_priority**: `number`

Priority of this focusable.

#### Defined in

[_internal/classes/focus/_base.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L13)

___

### \_sleepTime

• `Private` **\_sleepTime**: `number`

Time to sleep after a successful focus event.

#### Defined in

[_internal/classes/focus/_base.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L16)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Execute focus using `ns.singularity`

#### Returns

`boolean`

Whether the focus action was successful.

#### Defined in

[_internal/classes/focus/_base.ts:60](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L60)

___

### canFocus

▸ **canFocus**(): `boolean`

**`virtual`** Must be overridden by implementing classes.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)

#### Defined in

[_internal/classes/focus/_base.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L38)

___

### focus

▸ **focus**(): `number`

Executes a focus action, returning a predefined sleep time.

#### Returns

`number`

`_sleepTime` if successful, -1 otherwise.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[focus](../wiki/_internal.interfaces.focus.IFocusable#focus)

#### Defined in

[_internal/classes/focus/_base.ts:47](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L47)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getPriority](../wiki/_internal.interfaces.focus.IFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_base.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L31)

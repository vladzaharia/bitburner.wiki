# Class: BaseFocusable

[_internal/classes/focus/_base](../wiki/_internal.classes.focus._base).BaseFocusable

Abstract class handling priority and sleep returns.

**`abstract`**

**`implements`** IFocusable

## Hierarchy

- **`BaseFocusable`**

  ↳ [`TemplateFocusable`](../wiki/_internal.classes.focus._tmpl.TemplateFocusable)

  ↳ [`CompanyFocusable`](../wiki/_internal.classes.focus.companies.CompanyFocusable)

  ↳ [`CrimeFocusable`](../wiki/_internal.classes.focus.crime.CrimeFocusable)

  ↳ [`FactionFocusable`](../wiki/_internal.classes.focus.factions.FactionFocusable)

  ↳ [`ProgramFocusable`](../wiki/_internal.classes.focus.programs.ProgramFocusable)

  ↳ [`TrainingFocusable`](../wiki/_internal.classes.focus.train.TrainingFocusable)

## Implements

- [`IFocusable`](../wiki/_internal.interfaces.focus.IFocusable)

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)
- [\_priority](../wiki/_internal.classes.focus._base.BaseFocusable#_priority)
- [\_sleepTime](../wiki/_internal.classes.focus._base.BaseFocusable#_sleeptime)
- [name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus._base.BaseFocusable#focus)
- [getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)
- [shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

## Constructors

### constructor

• **new BaseFocusable**(`name`, `ns`, `priority`, `sleepTime?`)

Creates a new focusable action.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | The name of this focusable. |
| `ns` | `NS` | The Netscript object. |
| `priority` | `number` | Priority this action should run at, lower first. |
| `sleepTime` | `number` | Time to sleep after a successful focus event, defaults to 15 minutes. |

#### Defined in

[_internal/classes/focus/_base.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L34)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/focus/_base.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L17)

___

### \_priority

• `Private` **\_priority**: `number`

Priority of this focusable.

#### Defined in

[_internal/classes/focus/_base.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L20)

___

### \_sleepTime

• `Private` **\_sleepTime**: `number`

Time to sleep after a successful focus event.

#### Defined in

[_internal/classes/focus/_base.ts:23](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L23)

___

### name

• **name**: `string`

The name of the focusable.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[name](../wiki/_internal.interfaces.focus.IFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L14)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Execute focus using `ns.singularity`, must be implemented by subclass.

**`virtual`** Must be overridden by implementing classes.

#### Returns

`boolean`

Whether the focus action was successful.

#### Defined in

[_internal/classes/focus/_base.ts:105](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L105)

___

### canFocus

▸ **canFocus**(): `boolean`

**`virtual`** Must be overridden by implementing classes.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)

#### Defined in

[_internal/classes/focus/_base.ts:53](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L53)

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

[_internal/classes/focus/_base.ts:62](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L62)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Get time needed for task, defaults to `this._sleepTime`.

#### Returns

`number`

The time to sleep before running the manager again.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getFocusTime](../wiki/_internal.interfaces.focus.IFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_base.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L95)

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

[_internal/classes/focus/_base.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L46)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Checks if the action should run in the background, defaults to if priority is > 50.

#### Returns

`boolean`

True if this can run in the background, False if it needs to be in the foreground.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldRunInBackground](../wiki/_internal.interfaces.focus.IFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_base.ts:81](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L81)

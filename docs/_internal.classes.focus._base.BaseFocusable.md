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

- [\_checkInterval](../wiki/_internal.classes.focus._base.BaseFocusable#_checkinterval)
- [\_detailField](../wiki/_internal.classes.focus._base.BaseFocusable#_detailfield)
- [\_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)
- [\_priority](../wiki/_internal.classes.focus._base.BaseFocusable#_priority)
- [\_sleepTime](../wiki/_internal.classes.focus._base.BaseFocusable#_sleeptime)
- [name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus._base.BaseFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus._base.BaseFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus._base.BaseFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus._base.BaseFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

## Constructors

### constructor

• **new BaseFocusable**(`name`, `ns`, `priority`, `detailField?`, `sleepTime?`, `checkInterval?`)

Creates a new focusable action.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `name` | `string` | `undefined` | The name of this focusable. |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `undefined` | Priority this action should run at, lower first. |
| `detailField?` | `string` | `undefined` | - |
| `sleepTime` | `number` | `DEFAULT_SLEEP_TIME` | Time to sleep after a successful focus event, defaults to 15 minutes. |
| `checkInterval` | `number` | `DEFAULT_CHECK_INTERVAL` | - |

#### Defined in

[_internal/classes/focus/_base.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L44)

## Properties

### \_checkInterval

• `Private` **\_checkInterval**: `number`

Interval to check while sleeping.

#### Defined in

[_internal/classes/focus/_base.ts:30](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L30)

___

### \_detailField

• `Private` **\_detailField**: `undefined` \| `string`

Field to pull detail from.

#### Defined in

[_internal/classes/focus/_base.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L33)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/focus/_base.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L21)

___

### \_priority

• `Private` **\_priority**: `number`

Priority of this focusable.

#### Defined in

[_internal/classes/focus/_base.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L24)

___

### \_sleepTime

• `Private` **\_sleepTime**: `number`

Time to sleep after a successful focus event.

#### Defined in

[_internal/classes/focus/_base.ts:27](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L27)

___

### name

• **name**: `string`

The name of the focusable.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[name](../wiki/_internal.interfaces.focus.IFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L18)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Execute focus using `ns.singularity`, must be implemented by subclass.

**`virtual`** Must be overridden by implementing classes.

#### Returns

`boolean`

Whether the focus action was successful.

#### Defined in

[_internal/classes/focus/_base.ts:151](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L151)

___

### canFocus

▸ **canFocus**(): `boolean`

**`virtual`** Must be overridden by implementing classes.

#### Returns

`boolean`

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[canFocus](../wiki/_internal.interfaces.focus.IFocusable#canfocus)

#### Defined in

[_internal/classes/focus/_base.ts:67](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L67)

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

[_internal/classes/focus/_base.ts:76](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L76)

___

### getCheckInterval

▸ **getCheckInterval**(): `number`

Gets how often to check for task completion, defaults to `this._checkInterval`.

#### Returns

`number`

How often to check for task completion.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getCheckInterval](../wiki/_internal.interfaces.focus.IFocusable#getcheckinterval)

#### Defined in

[_internal/classes/focus/_base.ts:118](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L118)

___

### getDetailText

▸ **getDetailText**(): `string`

Returns value from preset field.

#### Returns

`string`

Value of `this._detailField` if set, "" otherwise

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[getDetailText](../wiki/_internal.interfaces.focus.IFocusable#getdetailtext)

#### Defined in

[_internal/classes/focus/_base.ts:137](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L137)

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

[_internal/classes/focus/_base.ts:109](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L109)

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

[_internal/classes/focus/_base.ts:60](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L60)

___

### shouldContinueRunning

▸ **shouldContinueRunning**(): `boolean`

Checks if the player is still working.

**`virtual`** Can be overridden, but run `super.shouldContinueRunning` if you do.

#### Returns

`boolean`

True if user is still working, false otherwise.

#### Implementation of

[IFocusable](../wiki/_internal.interfaces.focus.IFocusable).[shouldContinueRunning](../wiki/_internal.interfaces.focus.IFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/_base.ts:128](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L128)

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

[_internal/classes/focus/_base.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L95)

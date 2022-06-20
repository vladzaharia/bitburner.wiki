# Class: CrimeFocusable

[_internal/classes/focus/crime](../wiki/_internal.classes.focus.crime).CrimeFocusable

Focusable managing crime.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`CrimeFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.crime.CrimeFocusable#constructor)

### Properties

- [\_crimeTime](../wiki/_internal.classes.focus.crime.CrimeFocusable#_crimetime)
- [\_currentCrime](../wiki/_internal.classes.focus.crime.CrimeFocusable#_currentcrime)
- [\_ns](../wiki/_internal.classes.focus.crime.CrimeFocusable#_ns)
- [name](../wiki/_internal.classes.focus.crime.CrimeFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus.crime.CrimeFocusable#_focus)
- [\_needToKill](../wiki/_internal.classes.focus.crime.CrimeFocusable#_needtokill)
- [\_needToLoseKarma](../wiki/_internal.classes.focus.crime.CrimeFocusable#_needtolosekarma)
- [\_shouldExecute](../wiki/_internal.classes.focus.crime.CrimeFocusable#_shouldexecute)
- [canFocus](../wiki/_internal.classes.focus.crime.CrimeFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.crime.CrimeFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus.crime.CrimeFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus.crime.CrimeFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus.crime.CrimeFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.crime.CrimeFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus.crime.CrimeFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus.crime.CrimeFocusable#shouldruninbackground)

## Constructors

### constructor

• **new CrimeFocusable**(`ns`, `priority?`)

Creates a focuser that manages crime work.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `150` | Priority this focuser should run at, defaults to `50`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/crime.ts:37](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L37)

## Properties

### \_crimeTime

• `Private` **\_crimeTime**: `undefined` \| `number`

Time to sleep, set when executing a task.

#### Defined in

[_internal/classes/focus/crime.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L25)

___

### \_currentCrime

• `Private` **\_currentCrime**: `undefined` \| [`Crimes`](../wiki/_internal.types.crimes#crimes)

Current crime being worked.

#### Defined in

[_internal/classes/focus/crime.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L28)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L21)

___

### name

• **name**: `string`

The name of the focusable.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L18)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Commit a crime.

#### Returns

`boolean`

True if crime was successful, false otherwise.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/crime.ts:55](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L55)

___

### \_needToKill

▸ `Private` **_needToKill**(): `boolean`

Check if we need to kill someone.

#### Returns

`boolean`

True if we still need to kill for a faction invitation.

#### Defined in

[_internal/classes/focus/crime.ts:111](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L111)

___

### \_needToLoseKarma

▸ `Private` **_needToLoseKarma**(): `boolean`

Check if we need to lose karma.

#### Returns

`boolean`

True if we still need to lose karma for a faction invitation.

#### Defined in

[_internal/classes/focus/crime.ts:125](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L125)

___

### \_shouldExecute

▸ `Private` **_shouldExecute**(`crime`): `boolean`

Check if we should commit a crime.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `crime` | [`Crimes`](../wiki/_internal.types.crimes#crimes) | The crime to check if we should commit. |

#### Returns

`boolean`

True if there's a good chance to succeed, false otherwise.

#### Defined in

[_internal/classes/focus/crime.ts:100](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L100)

___

### canFocus

▸ **canFocus**(): `boolean`

Check if we need to commit a crime to meet faction requirements.

#### Returns

`boolean`

True if we need to kill or lose karma.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/crime.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L46)

___

### focus

▸ **focus**(): `number`

Executes a focus action, returning a predefined sleep time.

#### Returns

`number`

`_sleepTime` if successful, -1 otherwise.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[focus](../wiki/_internal.classes.focus._base.BaseFocusable#focus)

#### Defined in

[_internal/classes/focus/_base.ts:76](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L76)

___

### getCheckInterval

▸ **getCheckInterval**(): `number`

Gets how often to check for task completion, defaults to `this._checkInterval`.

#### Returns

`number`

How often to check for task completion.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getCheckInterval](../wiki/_internal.classes.focus._base.BaseFocusable#getcheckinterval)

#### Defined in

[_internal/classes/focus/_base.ts:118](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L118)

___

### getDetailText

▸ **getDetailText**(): `string`

Returns value from preset field.

#### Returns

`string`

Value of `this._detailField` if set, "" otherwise

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getDetailText](../wiki/_internal.classes.focus._base.BaseFocusable#getdetailtext)

#### Defined in

[_internal/classes/focus/_base.ts:137](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L137)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Returns the focus time of the current crime.

#### Returns

`number`

Time needed to focus, 0 if not commiting a crime.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/crime.ts:90](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L90)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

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

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldContinueRunning](../wiki/_internal.classes.focus._base.BaseFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/_base.ts:128](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L128)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Crimes can never run in the background, returns false always.

#### Returns

`boolean`

Always false.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/crime.ts:81](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/crime.ts#L81)

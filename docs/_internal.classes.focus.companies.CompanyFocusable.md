# Class: CompanyFocusable

[_internal/classes/focus/companies](../wiki/_internal.classes.focus.companies).CompanyFocusable

Focusable managing working for companies.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`CompanyFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.companies.CompanyFocusable#constructor)

### Properties

- [\_currentCompany](../wiki/_internal.classes.focus.companies.CompanyFocusable#_currentcompany)
- [\_factionManager](../wiki/_internal.classes.focus.companies.CompanyFocusable#_factionmanager)
- [\_ns](../wiki/_internal.classes.focus.companies.CompanyFocusable#_ns)
- [name](../wiki/_internal.classes.focus.companies.CompanyFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus.companies.CompanyFocusable#_focus)
- [\_getUninvitedMegaCorps](../wiki/_internal.classes.focus.companies.CompanyFocusable#_getuninvitedmegacorps)
- [canFocus](../wiki/_internal.classes.focus.companies.CompanyFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.companies.CompanyFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus.companies.CompanyFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus.companies.CompanyFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus.companies.CompanyFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.companies.CompanyFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus.companies.CompanyFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus.companies.CompanyFocusable#shouldruninbackground)

## Constructors

### constructor

• **new CompanyFocusable**(`ns`, `priority?`)

Creates a focuser that manages working for companies.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `150` | Priority this focuser should run at, defaults to `<>`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/companies.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L35)

## Properties

### \_currentCompany

• `Private` **\_currentCompany**: `undefined` \| [`Companies`](../wiki/_internal.types.companies#companies)

Current company being worked for.

#### Defined in

[_internal/classes/focus/companies.ts:26](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L26)

___

### \_factionManager

• `Private` **\_factionManager**: [`FactionManager`](../wiki/_internal.classes.faction._manager.FactionManager)

Faction manager.

#### Defined in

[_internal/classes/focus/companies.ts:23](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L23)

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

Work for a company, applying if necessary.

#### Returns

`boolean`

Whether the focus was successful.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/companies.ts:64](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L64)

___

### \_getUninvitedMegaCorps

▸ `Private` **_getUninvitedMegaCorps**(): [`IMegaCorporation`](../wiki/_internal.interfaces.company.IMegaCorporation)[]

Get megacorps which do not yet have a faction invite.

#### Returns

[`IMegaCorporation`](../wiki/_internal.interfaces.company.IMegaCorporation)[]

All megacorps which do not have a faction invite.

#### Defined in

[_internal/classes/focus/companies.ts:165](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L165)

___

### canFocus

▸ **canFocus**(): `boolean`

Check if there are any megacorps with unjoined factions.

#### Returns

`boolean`

True if there are megacorps available to focus on.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/companies.ts:55](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L55)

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

Get time needed for task, defaults to `this._sleepTime`.

#### Returns

`number`

The time to sleep before running the manager again.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_base.ts:109](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L109)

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

Check if we have enough rep to stop working early.

#### Returns

`boolean`

True if we should continue working, false if we have enough rep.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldContinueRunning](../wiki/_internal.classes.focus._base.BaseFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/companies.ts:123](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/companies.ts#L123)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Checks if the action should run in the background, defaults to if priority is > 50.

#### Returns

`boolean`

True if this can run in the background, False if it needs to be in the foreground.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_base.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L95)

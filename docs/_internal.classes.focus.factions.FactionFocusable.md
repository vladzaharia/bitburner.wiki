# Class: FactionFocusable

[_internal/classes/focus/factions](../wiki/_internal.classes.focus.factions).FactionFocusable

Focusable managing working for factions.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`FactionFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.factions.FactionFocusable#constructor)

### Properties

- [\_currentFaction](../wiki/_internal.classes.focus.factions.FactionFocusable#_currentfaction)
- [\_ns](../wiki/_internal.classes.focus.factions.FactionFocusable#_ns)
- [name](../wiki/_internal.classes.focus.factions.FactionFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus.factions.FactionFocusable#_focus)
- [\_getFactionToFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#_getfactiontofocus)
- [\_getFocusableFactions](../wiki/_internal.classes.focus.factions.FactionFocusable#_getfocusablefactions)
- [\_getMaxAugmentationRep](../wiki/_internal.classes.focus.factions.FactionFocusable#_getmaxaugmentationrep)
- [\_getNeededAugmentations](../wiki/_internal.classes.focus.factions.FactionFocusable#_getneededaugmentations)
- [\_getPriorityFactions](../wiki/_internal.classes.focus.factions.FactionFocusable#_getpriorityfactions)
- [\_getReachableNeededAugmentations](../wiki/_internal.classes.focus.factions.FactionFocusable#_getreachableneededaugmentations)
- [canFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.factions.FactionFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus.factions.FactionFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus.factions.FactionFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus.factions.FactionFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.factions.FactionFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus.factions.FactionFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus.factions.FactionFocusable#shouldruninbackground)

## Constructors

### constructor

• **new FactionFocusable**(`ns`, `priority?`)

Creates a focuser that manages faction focus.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `200` | Priority this focuser should run at, defaults to `25`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/factions.ts:42](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L42)

## Properties

### \_currentFaction

• `Private` **\_currentFaction**: `undefined` \| [`Factions`](../wiki/_internal.types.factions#factions)

Current faction being worked for.

#### Defined in

[_internal/classes/focus/factions.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L33)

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

Work for the faction with the most augmentations available.

#### Returns

`boolean`

Whether the focus action was successful.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/factions.ts:111](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L111)

___

### \_getFactionToFocus

▸ `Private` **_getFactionToFocus**(): [`Factions`](../wiki/_internal.types.factions#factions)

Determine which is the best faction to focus on.

#### Returns

[`Factions`](../wiki/_internal.types.factions#factions)

Faction with the most augmentations available.

#### Defined in

[_internal/classes/focus/factions.ts:127](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L127)

___

### \_getFocusableFactions

▸ `Private` **_getFocusableFactions**(): [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

Return factions which are can be focused on.

#### Returns

[`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

All Factions which which are accepted and have rep needed to purchase augmentations.

#### Defined in

[_internal/classes/focus/factions.ts:160](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L160)

___

### \_getMaxAugmentationRep

▸ `Private` **_getMaxAugmentationRep**(`faction`): `number`

Get the largest rep requirement of the augmentations offered by `faction`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `faction` | [`IFaction`](../wiki/_internal.interfaces.faction.IFaction) | Faction to check. |

#### Returns

`number`

Largest rep cost of the augmentations offered.

#### Defined in

[_internal/classes/focus/factions.ts:238](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L238)

___

### \_getNeededAugmentations

▸ `Private` **_getNeededAugmentations**(`faction`): [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

Gets unpurchased augmentations for `faction`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `faction` | [`IFaction`](../wiki/_internal.interfaces.faction.IFaction) | The faction to check. |

#### Returns

[`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

The augmentations which aren't purchased.

#### Defined in

[_internal/classes/focus/factions.ts:221](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L221)

___

### \_getPriorityFactions

▸ `Private` **_getPriorityFactions**(): [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

Return factions with priority augmentations.

#### Returns

[`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

All Factions which which are accepted and have priority augmentations available.

#### Defined in

[_internal/classes/focus/factions.ts:182](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L182)

___

### \_getReachableNeededAugmentations

▸ `Private` **_getReachableNeededAugmentations**(`faction`): [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

Gets unpurchased augmentations for `faction` that are within reach.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `faction` | [`IFaction`](../wiki/_internal.interfaces.faction.IFaction) | The faction to check. |

#### Returns

[`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

The augmentations which aren't purchased.

#### Defined in

[_internal/classes/focus/factions.ts:202](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L202)

___

### canFocus

▸ **canFocus**(): `boolean`

User can focus if there's a faction where rep is needed to purchase augmentations.

**`override`**

#### Returns

`boolean`

Whether the user has factions with augmentations available and rep needed.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/factions.ts:73](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L73)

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

Returns high priority if priority factions are available, medium if there's a lot of factions to focus on, default otherwise.

**`override`**

#### Returns

`number`

Whether the user has factions with augmentations available and rep needed.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

#### Defined in

[_internal/classes/focus/factions.ts:52](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L52)

___

### shouldContinueRunning

▸ **shouldContinueRunning**(): `boolean`

Check if we have enough rep for the most expensive augmentation.

#### Returns

`boolean`

True if we need to keep working, false otherwise..

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldContinueRunning](../wiki/_internal.classes.focus._base.BaseFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/factions.ts:82](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L82)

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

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

- [\_ns](../wiki/_internal.classes.focus.factions.FactionFocusable#_ns)
- [name](../wiki/_internal.classes.focus.factions.FactionFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus.factions.FactionFocusable#_focus)
- [\_getFactionToFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#_getfactiontofocus)
- [\_getFocusableFactions](../wiki/_internal.classes.focus.factions.FactionFocusable#_getfocusablefactions)
- [\_getMaxAugmentationRep](../wiki/_internal.classes.focus.factions.FactionFocusable#_getmaxaugmentationrep)
- [\_getNeededAugmentations](../wiki/_internal.classes.focus.factions.FactionFocusable#_getneededaugmentations)
- [\_getReachableNeededAugmentations](../wiki/_internal.classes.focus.factions.FactionFocusable#_getreachableneededaugmentations)
- [canFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.factions.FactionFocusable#focus)
- [getFocusTime](../wiki/_internal.classes.focus.factions.FactionFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.factions.FactionFocusable#getpriority)
- [shouldRunInBackground](../wiki/_internal.classes.focus.factions.FactionFocusable#shouldruninbackground)

## Constructors

### constructor

• **new FactionFocusable**(`ns`, `priority?`)

Creates a focuser that manages faction focus.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `25` | Priority this focuser should run at, defaults to `25`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/factions.ts:36](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L36)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L16)

___

### name

• **name**: `string`

The name of the focusable.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L13)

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

[_internal/classes/focus/factions.ts:55](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L55)

___

### \_getFactionToFocus

▸ `Private` **_getFactionToFocus**(): [`Factions`](../wiki/_internal.types.factions#factions)

Determine which is the best faction to focus on.

#### Returns

[`Factions`](../wiki/_internal.types.factions#factions)

Faction with the most augmentations available.

#### Defined in

[_internal/classes/focus/factions.ts:69](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L69)

___

### \_getFocusableFactions

▸ `Private` **_getFocusableFactions**(): [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

Return factions which are can be focused on.

#### Returns

[`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

All Factions which which are accepted and have rep needed to purchase augmentations.

#### Defined in

[_internal/classes/focus/factions.ts:118](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L118)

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

[_internal/classes/focus/factions.ts:171](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L171)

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

[_internal/classes/focus/factions.ts:154](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L154)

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

[_internal/classes/focus/factions.ts:135](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L135)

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

[_internal/classes/focus/factions.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L46)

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

[_internal/classes/focus/_base.ts:61](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L61)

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

[_internal/classes/focus/_base.ts:94](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L94)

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

[_internal/classes/focus/_base.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L45)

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

[_internal/classes/focus/_base.ts:80](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L80)

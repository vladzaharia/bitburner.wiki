# Class: TrainingFocusable

[_internal/classes/focus/train](../wiki/_internal.classes.focus.train).TrainingFocusable

Focusable managing training stats for faction requirements.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`TrainingFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.train.TrainingFocusable#constructor)

### Properties

- [\_factionManager](../wiki/_internal.classes.focus.train.TrainingFocusable#_factionmanager)
- [\_ns](../wiki/_internal.classes.focus.train.TrainingFocusable#_ns)
- [name](../wiki/_internal.classes.focus.train.TrainingFocusable#name)

### Methods

- [\_checkCombatStats](../wiki/_internal.classes.focus.train.TrainingFocusable#_checkcombatstats)
- [\_focus](../wiki/_internal.classes.focus.train.TrainingFocusable#_focus)
- [\_getCombatFactions](../wiki/_internal.classes.focus.train.TrainingFocusable#_getcombatfactions)
- [\_getHackingFactions](../wiki/_internal.classes.focus.train.TrainingFocusable#_gethackingfactions)
- [canFocus](../wiki/_internal.classes.focus.train.TrainingFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.train.TrainingFocusable#focus)
- [getFocusTime](../wiki/_internal.classes.focus.train.TrainingFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.train.TrainingFocusable#getpriority)
- [shouldRunInBackground](../wiki/_internal.classes.focus.train.TrainingFocusable#shouldruninbackground)

## Constructors

### constructor

• **new TrainingFocusable**(`ns`, `priority?`)

Creates a focuser that manages training stats.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `100` | Priority this focuser should run at, defaults to `100`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/train.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L25)

## Properties

### \_factionManager

• `Private` **\_factionManager**: [`FactionManager`](../wiki/_internal.classes.faction._manager.FactionManager)

Manager of factions

#### Defined in

[_internal/classes/focus/train.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L16)

___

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

### \_checkCombatStats

▸ `Private` **_checkCombatStats**(`combat`): `boolean`

Check combat stats against player.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `combat` | `number` | Combat requirement to check against. |

#### Returns

`boolean`

True if player meets requirement with all stats, false otherwise.

#### Defined in

[_internal/classes/focus/train.ts:143](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L143)

___

### \_focus

▸ `Protected` **_focus**(): `boolean`

Either train at the Powerhouse Gym, or study hacking at Rothman University.

#### Returns

`boolean`

True if the focus was successful, false otherwise.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/train.ts:48](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L48)

___

### \_getCombatFactions

▸ `Private` **_getCombatFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Get factions needing a higher combat stat.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions which have combat requirement higher than current stats, sorted by requirement.

#### Defined in

[_internal/classes/focus/train.ts:104](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L104)

___

### \_getHackingFactions

▸ `Private` **_getHackingFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Get factions needing a higher hacking stat.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions which have hacking requirement higher than current stats, sorted by requirement.

#### Defined in

[_internal/classes/focus/train.ts:123](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L123)

___

### canFocus

▸ **canFocus**(): `boolean`

Check if we need to train to meet faction requirements.

#### Returns

`boolean`

True if there's a faction which requires more combat or hacking experience.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/train.ts:36](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L36)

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

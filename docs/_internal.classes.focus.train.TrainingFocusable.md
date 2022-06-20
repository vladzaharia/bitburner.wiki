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

- [\_currentTraining](../wiki/_internal.classes.focus.train.TrainingFocusable#_currenttraining)
- [\_factionManager](../wiki/_internal.classes.focus.train.TrainingFocusable#_factionmanager)
- [\_ns](../wiki/_internal.classes.focus.train.TrainingFocusable#_ns)
- [name](../wiki/_internal.classes.focus.train.TrainingFocusable#name)

### Methods

- [\_checkCombatStats](../wiki/_internal.classes.focus.train.TrainingFocusable#_checkcombatstats)
- [\_focus](../wiki/_internal.classes.focus.train.TrainingFocusable#_focus)
- [\_getCombatFactions](../wiki/_internal.classes.focus.train.TrainingFocusable#_getcombatfactions)
- [\_getHackingFactions](../wiki/_internal.classes.focus.train.TrainingFocusable#_gethackingfactions)
- [\_learn](../wiki/_internal.classes.focus.train.TrainingFocusable#_learn)
- [\_train](../wiki/_internal.classes.focus.train.TrainingFocusable#_train)
- [canFocus](../wiki/_internal.classes.focus.train.TrainingFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.train.TrainingFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus.train.TrainingFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus.train.TrainingFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus.train.TrainingFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.train.TrainingFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus.train.TrainingFocusable#shouldcontinuerunning)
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

[_internal/classes/focus/train.ts:29](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L29)

## Properties

### \_currentTraining

• `Private` **\_currentTraining**: `undefined` \| [`Workouts`](../wiki/_internal.types.train#workouts) \| [`Courses`](../wiki/_internal.types.train#courses)

Current training or course being done.

#### Defined in

[_internal/classes/focus/train.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L20)

___

### \_factionManager

• `Private` **\_factionManager**: [`FactionManager`](../wiki/_internal.classes.faction._manager.FactionManager)

Manager of factions

#### Defined in

[_internal/classes/focus/train.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L17)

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

[_internal/classes/focus/train.ts:180](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L180)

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

[_internal/classes/focus/train.ts:68](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L68)

___

### \_getCombatFactions

▸ `Private` **_getCombatFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Get factions needing a higher combat stat.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions which have combat requirement higher than current stats, sorted by requirement.

#### Defined in

[_internal/classes/focus/train.ts:141](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L141)

___

### \_getHackingFactions

▸ `Private` **_getHackingFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Get factions needing a higher hacking stat.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions which have hacking requirement higher than current stats, sorted by requirement.

#### Defined in

[_internal/classes/focus/train.ts:160](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L160)

___

### \_learn

▸ `Private` **_learn**(`course`, `university?`): `boolean`

Take a course at a university.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `course` | [`Courses`](../wiki/_internal.types.train#courses) | `undefined` | The course to take. |
| `university` | `string` | `"Rothman University"` | University to take course at. |

#### Returns

`boolean`

True if was successful taking course.

#### Defined in

[_internal/classes/focus/train.ts:126](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L126)

___

### \_train

▸ `Private` **_train**(`workout`, `gym?`): `boolean`

Train a combat stat at a gym.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `workout` | [`Workouts`](../wiki/_internal.types.train#workouts) | `undefined` | The stat to train. |
| `gym` | `string` | `"Powerhouse Gym"` | Gym to train at. |

#### Returns

`boolean`

True if was successful training.

#### Defined in

[_internal/classes/focus/train.ts:112](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L112)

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

[_internal/classes/focus/train.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L56)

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

Returns priority 5 if multipliers make working within reach, default otherwise.

#### Returns

`number`

Priority for task.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

#### Defined in

[_internal/classes/focus/train.ts:40](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/train.ts#L40)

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

Checks if the action should run in the background, defaults to if priority is > 50.

#### Returns

`boolean`

True if this can run in the background, False if it needs to be in the foreground.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_base.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L95)

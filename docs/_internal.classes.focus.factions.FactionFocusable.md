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

### Methods

- [\_focus](../wiki/_internal.classes.focus.factions.FactionFocusable#_focus)
- [\_getAcceptedFactions](../wiki/_internal.classes.focus.factions.FactionFocusable#_getacceptedfactions)
- [\_getFactionToFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#_getfactiontofocus)
- [\_getNeededAugmentations](../wiki/_internal.classes.focus.factions.FactionFocusable#_getneededaugmentations)
- [canFocus](../wiki/_internal.classes.focus.factions.FactionFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.factions.FactionFocusable#focus)
- [getPriority](../wiki/_internal.classes.focus.factions.FactionFocusable#getpriority)

## Constructors

### constructor

• **new FactionFocusable**(`ns`, `priority?`)

Creates a focuser that manages faction focus.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `5` | Priority this focuser should run at, defaults to `5`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/factions.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L21)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:10](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L10)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Execute focus using `ns.singularity`

#### Returns

`boolean`

Whether the focus action was successful.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/factions.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L34)

___

### \_getAcceptedFactions

▸ `Private` **_getAcceptedFactions**(): [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

#### Returns

[`IFaction`](../wiki/_internal.interfaces.faction.IFaction)[]

#### Defined in

[_internal/classes/focus/factions.ts:51](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L51)

___

### \_getFactionToFocus

▸ `Private` **_getFactionToFocus**(): [`Factions`](../wiki/_internal.types.factions#factions)

#### Returns

[`Factions`](../wiki/_internal.types.factions#factions)

#### Defined in

[_internal/classes/focus/factions.ts:42](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L42)

___

### \_getNeededAugmentations

▸ `Private` **_getNeededAugmentations**(`augmentations`): [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `augmentations` | [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[] |

#### Returns

[`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[]

#### Defined in

[_internal/classes/focus/factions.ts:57](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L57)

___

### canFocus

▸ **canFocus**(): `boolean`

User can focus if there's a faction where they have some rep, and augmentations to purchase.

#### Returns

`boolean`

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/factions.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/factions.ts#L28)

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

[_internal/classes/focus/_base.ts:47](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L47)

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

[_internal/classes/focus/_base.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L31)

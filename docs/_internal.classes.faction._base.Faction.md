# Class: Faction

[_internal/classes/faction/_base](../wiki/_internal.classes.faction._base).Faction

Helper class which handles factions in the game.

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.faction._base.Faction#constructor)

### Properties

- [\_faction](../wiki/_internal.classes.faction._base.Faction#_faction)
- [\_ns](../wiki/_internal.classes.faction._base.Faction#_ns)

### Methods

- [canJoin](../wiki/_internal.classes.faction._base.Faction#canjoin)
- [getAugmentations](../wiki/_internal.classes.faction._base.Faction#getaugmentations)
- [getAugmentationsInReach](../wiki/_internal.classes.faction._base.Faction#getaugmentationsinreach)
- [getLocation](../wiki/_internal.classes.faction._base.Faction#getlocation)
- [getName](../wiki/_internal.classes.faction._base.Faction#getname)
- [getNeededAugmentations](../wiki/_internal.classes.faction._base.Faction#getneededaugmentations)
- [getReputation](../wiki/_internal.classes.faction._base.Faction#getreputation)
- [getRequirements](../wiki/_internal.classes.faction._base.Faction#getrequirements)
- [getUniqueAugmentationsInReach](../wiki/_internal.classes.faction._base.Faction#getuniqueaugmentationsinreach)
- [isJoined](../wiki/_internal.classes.faction._base.Faction#isjoined)
- [shouldJoin](../wiki/_internal.classes.faction._base.Faction#shouldjoin)

## Constructors

### constructor

• **new Faction**(`ns`, `faction`)

Create a new faction from an `IFaction` or faction name.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `faction` | `string` \| [`IFaction`](../wiki/_internal.interfaces.faction.IFaction) | Faction to instantiate. |

#### Defined in

[_internal/classes/faction/_base.ts:30](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L30)

## Properties

### \_faction

• `Private` **\_faction**: [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)

The faction this represents

#### Defined in

[_internal/classes/faction/_base.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L21)

___

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/faction/_base.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L18)

## Methods

### canJoin

▸ **canJoin**(): `boolean`

Checks if faction requirements are met.

#### Returns

`boolean`

`true` if requirements are satisfied, false otherwise.

#### Defined in

[_internal/classes/faction/_base.ts:66](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L66)

___

### getAugmentations

▸ **getAugmentations**(`name?`): `string`[]

Returns list of all augmentations.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`Factions`](../wiki/_internal.types.factions#factions) |

#### Returns

`string`[]

All augmentations offered by this faction.

#### Defined in

[_internal/classes/faction/_base.ts:223](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L223)

___

### getAugmentationsInReach

▸ **getAugmentationsInReach**(`name?`): `string`[]

Gets list of augmentations that are "in-reach", ie:
- Rep cost can be reached within 12 hours
- Cost is below 1 billion

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`Factions`](../wiki/_internal.types.factions#factions) |

#### Returns

`string`[]

Augmentations that are within reach of purchasing.

#### Defined in

[_internal/classes/faction/_base.ts:265](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L265)

___

### getLocation

▸ **getLocation**(): `undefined` \| [`Cities`](../wiki/_internal.types.cities#cities)

Get the location to travel to for this faction.

#### Returns

`undefined` \| [`Cities`](../wiki/_internal.types.cities#cities)

The location that we'd need to travel to to get an invitation, `null` if unneeded.

#### Defined in

[_internal/classes/faction/_base.ts:206](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L206)

___

### getName

▸ **getName**(): [`Factions`](../wiki/_internal.types.factions#factions)

Get the faction's name.

#### Returns

[`Factions`](../wiki/_internal.types.factions#factions)

Faction's name.

#### Defined in

[_internal/classes/faction/_base.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L46)

___

### getNeededAugmentations

▸ **getNeededAugmentations**(`name?`): `string`[]

Returns list of augmentations that are not yet purchased.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`Factions`](../wiki/_internal.types.factions#factions) |

#### Returns

`string`[]

Augmentations that are not already owned.

#### Defined in

[_internal/classes/faction/_base.ts:252](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L252)

___

### getReputation

▸ **getReputation**(): `number`

Returns current reputation for the faction.

#### Returns

`number`

Current reputation, as number.

#### Defined in

[_internal/classes/faction/_base.ts:241](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L241)

___

### getRequirements

▸ **getRequirements**(): [`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements)

Returns requirements for the faction.

#### Returns

[`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements)

All augmentations offered by this faction.

#### Defined in

[_internal/classes/faction/_base.ts:232](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L232)

___

### getUniqueAugmentationsInReach

▸ **getUniqueAugmentationsInReach**(`name?`): `string`[]

Gets list of augmentations that are "in-reach" and unique to this faction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`Factions`](../wiki/_internal.types.factions#factions) |

#### Returns

`string`[]

Unique augmentations that are within reach of purchasing.

#### Defined in

[_internal/classes/faction/_base.ts:290](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L290)

___

### isJoined

▸ **isJoined**(`name?`): `boolean`

Checks if the faction has already been joined.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | [`Factions`](../wiki/_internal.types.factions#factions) | The name of the faction to check, defaults to this. |

#### Returns

`boolean`

True if faction has been joined, false otherwise.

#### Defined in

[_internal/classes/faction/_base.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L56)

___

### shouldJoin

▸ **shouldJoin**(): `boolean`

Checks if user should join the faction.

#### Returns

`boolean`

True if the faction has no enemies or more augmentations available than enemies.

#### Defined in

[_internal/classes/faction/_base.ts:175](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_base.ts#L175)

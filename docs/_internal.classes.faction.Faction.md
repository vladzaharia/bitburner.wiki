# Class: Faction

[_internal/classes/faction](../wiki/_internal.classes.faction).Faction

Helper class which handles factions in the game.

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.faction.Faction#constructor)

### Properties

- [\_faction](../wiki/_internal.classes.faction.Faction#_faction)
- [\_ns](../wiki/_internal.classes.faction.Faction#_ns)

### Methods

- [canJoin](../wiki/_internal.classes.faction.Faction#canjoin)
- [getAugmentations](../wiki/_internal.classes.faction.Faction#getaugmentations)
- [getAugmentationsInReach](../wiki/_internal.classes.faction.Faction#getaugmentationsinreach)
- [getLocation](../wiki/_internal.classes.faction.Faction#getlocation)
- [getNeededAugmentations](../wiki/_internal.classes.faction.Faction#getneededaugmentations)
- [getUniqueAugmentationsInReach](../wiki/_internal.classes.faction.Faction#getuniqueaugmentationsinreach)
- [shouldJoin](../wiki/_internal.classes.faction.Faction#shouldjoin)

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

[_internal/classes/faction.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L28)

## Properties

### \_faction

• `Private` **\_faction**: [`IFaction`](../wiki/_internal.interfaces.faction.IFaction)

The faction this represents

#### Defined in

[_internal/classes/faction.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L19)

___

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/faction.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L16)

## Methods

### canJoin

▸ **canJoin**(): `boolean`

Checks if faction requirements are met.

#### Returns

`boolean`

`true` if requirements are satisfied, false otherwise.

#### Defined in

[_internal/classes/faction.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L44)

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

[_internal/classes/faction.ts:194](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L194)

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

[_internal/classes/faction.ts:216](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L216)

___

### getLocation

▸ **getLocation**(): `undefined` \| [`Cities`](../wiki/_internal.types.cities#cities)

Get the location to travel to for this faction.

#### Returns

`undefined` \| [`Cities`](../wiki/_internal.types.cities#cities)

The location that we'd need to travel to to get an invitation, `null` if unneeded.

#### Defined in

[_internal/classes/faction.ts:177](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L177)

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

[_internal/classes/faction.ts:203](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L203)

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

[_internal/classes/faction.ts:241](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L241)

___

### shouldJoin

▸ **shouldJoin**(): `boolean`

Checks if user should join the faction.

#### Returns

`boolean`

True if the faction has no enemies or more augmentations available than enemies.

#### Defined in

[_internal/classes/faction.ts:146](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction.ts#L146)

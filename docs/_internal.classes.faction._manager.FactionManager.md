# Class: FactionManager

[_internal/classes/faction/_manager](../wiki/_internal.classes.faction._manager).FactionManager

Manager handling factions.

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.faction._manager.FactionManager#constructor)

### Properties

- [\_allFactions](../wiki/_internal.classes.faction._manager.FactionManager#_allfactions)
- [\_augmentationMap](../wiki/_internal.classes.faction._manager.FactionManager#_augmentationmap)
- [\_ns](../wiki/_internal.classes.faction._manager.FactionManager#_ns)

### Methods

- [getAugmentations](../wiki/_internal.classes.faction._manager.FactionManager#getaugmentations)
- [getJoinableFactions](../wiki/_internal.classes.faction._manager.FactionManager#getjoinablefactions)
- [getJoinedFactions](../wiki/_internal.classes.faction._manager.FactionManager#getjoinedfactions)
- [getNeededAugmentations](../wiki/_internal.classes.faction._manager.FactionManager#getneededaugmentations)
- [getPurchaseableAugmentations](../wiki/_internal.classes.faction._manager.FactionManager#getpurchaseableaugmentations)
- [getUnjoinedFactions](../wiki/_internal.classes.faction._manager.FactionManager#getunjoinedfactions)

## Constructors

### constructor

• **new FactionManager**(`ns`)

Creates a new manager handling factions.

#### Parameters

| Name | Type |
| :------ | :------ |
| `ns` | `NS` |

#### Defined in

[_internal/classes/faction/_manager.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L28)

## Properties

### \_allFactions

• `Private` **\_allFactions**: [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions, as a `Faction` instance.

#### Defined in

[_internal/classes/faction/_manager.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L19)

___

### \_augmentationMap

• `Private` **\_augmentationMap**: [`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap) = `{}`

All augmentations offered by a faction.

#### Defined in

[_internal/classes/faction/_manager.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L22)

___

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/faction/_manager.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L16)

## Methods

### getAugmentations

▸ **getAugmentations**(): [`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

Get all augmentations offered by all factions.

#### Returns

[`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

All factions' augmentations, by faction name.

#### Defined in

[_internal/classes/faction/_manager.ts:74](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L74)

___

### getJoinableFactions

▸ **getJoinableFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Returns all factions which meet join requirements, as `Faction` instances.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions which can be joined.

#### Defined in

[_internal/classes/faction/_manager.ts:65](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L65)

___

### getJoinedFactions

▸ **getJoinedFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Returns all joined factions, as `Faction` instances.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions that have been joined.

#### Defined in

[_internal/classes/faction/_manager.ts:47](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L47)

___

### getNeededAugmentations

▸ **getNeededAugmentations**(): [`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

Get all augmentations offered by all factions which aren't owned yet.

#### Returns

[`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

All factions' augmentations, by faction name.

#### Defined in

[_internal/classes/faction/_manager.ts:83](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L83)

___

### getPurchaseableAugmentations

▸ **getPurchaseableAugmentations**(): [`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

Get all augmentations offered by all factions which can be purchased.

#### Returns

[`AugmentationMap`](../wiki/_internal.classes.faction._manager#augmentationmap)

All factions' augmentations, by faction name.

#### Defined in

[_internal/classes/faction/_manager.ts:108](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L108)

___

### getUnjoinedFactions

▸ **getUnjoinedFactions**(): [`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

Returns all factions which haven't been joined, as `Faction` instances.

#### Returns

[`Faction`](../wiki/_internal.classes.faction._base.Faction)[]

All factions that haven't been joined.

#### Defined in

[_internal/classes/faction/_manager.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/faction/_manager.ts#L56)

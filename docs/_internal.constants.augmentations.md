# Module: \_internal/constants/augmentations

## Table of contents

### Variables

- [AUGMENTATIONS](../wiki/_internal.constants.augmentations#augmentations)
- [AUGMENTATIONS\_OBJ](../wiki/_internal.constants.augmentations#augmentations_obj)

### Functions

- [GetAugmentedList](../wiki/_internal.constants.augmentations#getaugmentedlist)

## Variables

### AUGMENTATIONS

• `Const` **AUGMENTATIONS**: [`IAugmentation`](../wiki/_internal.interfaces.augmentation.IAugmentation)[]

All augmentations in the game.

#### Defined in

[_internal/constants/augmentations.ts:9](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/augmentations.ts#L9)

___

### AUGMENTATIONS\_OBJ

• `Const` **AUGMENTATIONS\_OBJ**: `Object`

All augmenatations, as an object.

#### Index signature

▪ [key: `string`]: [`IAugmentation`](../wiki/_internal.interfaces.augmentation.IAugmentation)

#### Defined in

[_internal/constants/augmentations.ts:1725](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/augmentations.ts#L1725)

## Functions

### GetAugmentedList

▸ **GetAugmentedList**<`T`\>(`originalList`): `T`[]

Augment list of faction-based entities with list of available augmentations.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ICity`](../wiki/_internal.interfaces.city.ICity) \| [`IMegaCorporation`](../wiki/_internal.interfaces.company.IMegaCorporation) \| [`IFaction`](../wiki/_internal.interfaces.faction.IFaction) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `originalList` | `T`[] | Original list of Cities/MegaCorps/Factions. |

#### Returns

`T`[]

Augmented list.

#### Defined in

[_internal/constants/augmentations.ts:1734](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/augmentations.ts#L1734)

# Interface: ICity

[_internal/interfaces/city](../wiki/_internal.interfaces.city).ICity

A city in Bitburner.

**`interface`**

## Table of contents

### Properties

- [enemies](../wiki/_internal.interfaces.city.ICity#enemies)
- [faction](../wiki/_internal.interfaces.city.ICity#faction)
- [name](../wiki/_internal.interfaces.city.ICity#name)

## Properties

### enemies

• **enemies**: [`Cities`](../wiki/_internal.types.cities#cities)[]

The enemies this city has.

#### Defined in

[_internal/interfaces/city.d.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L14)

___

### faction

• **faction**: `Object`

Faction-specific information for this city.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `augmentations` | [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[] | Augmentations available for purchase. |
| `requirements` | [`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements) | The requirements to gain an invitation to this faction. |

#### Defined in

[_internal/interfaces/city.d.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L17)

___

### name

• **name**: [`Cities`](../wiki/_internal.types.cities#cities)

The name of the city.

#### Defined in

[_internal/interfaces/city.d.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L11)

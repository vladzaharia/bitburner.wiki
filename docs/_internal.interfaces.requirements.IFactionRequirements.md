# Interface: IFactionRequirements

[_internal/interfaces/requirements](../wiki/_internal.interfaces.requirements).IFactionRequirements

Requirements to gain access to a faction.

**`interface`**

## Hierarchy

- [`IAugmentationRequirements`](../wiki/_internal.interfaces.requirements.IAugmentationRequirements)

  ↳ **`IFactionRequirements`**

## Table of contents

### Properties

- [augmentations](../wiki/_internal.interfaces.requirements.IFactionRequirements#augmentations)
- [backdoor](../wiki/_internal.interfaces.requirements.IFactionRequirements#backdoor)
- [clevel](../wiki/_internal.interfaces.requirements.IFactionRequirements#clevel)
- [combat](../wiki/_internal.interfaces.requirements.IFactionRequirements#combat)
- [hacknet](../wiki/_internal.interfaces.requirements.IFactionRequirements#hacknet)
- [karma](../wiki/_internal.interfaces.requirements.IFactionRequirements#karma)
- [killed](../wiki/_internal.interfaces.requirements.IFactionRequirements#killed)
- [level](../wiki/_internal.interfaces.requirements.IFactionRequirements#level)
- [location](../wiki/_internal.interfaces.requirements.IFactionRequirements#location)
- [money](../wiki/_internal.interfaces.requirements.IFactionRequirements#money)
- [notGov](../wiki/_internal.interfaces.requirements.IFactionRequirements#notgov)
- [reputation](../wiki/_internal.interfaces.requirements.IFactionRequirements#reputation)

## Properties

### augmentations

• `Optional` **augmentations**: `number`

Number of augmentations needed.

#### Defined in

[_internal/interfaces/requirements.d.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L34)

___

### backdoor

• `Optional` **backdoor**: `string`

Server needed to backdoor.

#### Defined in

[_internal/interfaces/requirements.d.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L31)

___

### clevel

• `Optional` **clevel**: `boolean`

User needs to be a C-Level executive.

#### Defined in

[_internal/interfaces/requirements.d.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L46)

___

### combat

• `Optional` **combat**: `number`

Combat level (Str, Def, Agi, Dex) needed.

#### Defined in

[_internal/interfaces/requirements.d.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L25)

___

### hacknet

• `Optional` **hacknet**: `boolean`

User needs certain hacknet requirements.

#### Defined in

[_internal/interfaces/requirements.d.ts:43](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L43)

___

### karma

• `Optional` **karma**: `number`

Karma level needed (negative).

#### Defined in

[_internal/interfaces/requirements.d.ts:37](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L37)

___

### killed

• `Optional` **killed**: `number`

Number of people killed.

#### Defined in

[_internal/interfaces/requirements.d.ts:40](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L40)

___

### level

• `Optional` **level**: `number`

Hacking level needed.

#### Defined in

[_internal/interfaces/requirements.d.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L22)

___

### location

• `Optional` **location**: [`Cities`](../wiki/_internal.types.cities#cities)[]

List of cities you have to be in.

#### Defined in

[_internal/interfaces/requirements.d.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L28)

___

### money

• `Optional` **money**: `number`

Amount of money needed.

#### Inherited from

[IAugmentationRequirements](../wiki/_internal.interfaces.requirements.IAugmentationRequirements).[money](../wiki/_internal.interfaces.requirements.IAugmentationRequirements#money)

#### Defined in

[_internal/interfaces/requirements.d.ts:9](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L9)

___

### notGov

• `Optional` **notGov**: `boolean`

User cannot work at CIA / NSA.

#### Defined in

[_internal/interfaces/requirements.d.ts:49](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L49)

___

### reputation

• `Optional` **reputation**: `number`

Company/Faction reputation needed.

#### Inherited from

[IAugmentationRequirements](../wiki/_internal.interfaces.requirements.IAugmentationRequirements).[reputation](../wiki/_internal.interfaces.requirements.IAugmentationRequirements#reputation)

#### Defined in

[_internal/interfaces/requirements.d.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/requirements.d.ts#L12)

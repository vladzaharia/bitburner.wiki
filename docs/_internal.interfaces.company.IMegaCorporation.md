# Interface: IMegaCorporation

[_internal/interfaces/company](../wiki/_internal.interfaces.company).IMegaCorporation

A company with a faction.

**`interface`**

## Hierarchy

- [`ICompany`](../wiki/_internal.interfaces.company.ICompany)

  ↳ **`IMegaCorporation`**

## Table of contents

### Properties

- [faction](../wiki/_internal.interfaces.company.IMegaCorporation#faction)
- [hostname](../wiki/_internal.interfaces.company.IMegaCorporation#hostname)
- [location](../wiki/_internal.interfaces.company.IMegaCorporation#location)
- [name](../wiki/_internal.interfaces.company.IMegaCorporation#name)

## Properties

### faction

• **faction**: `Object`

Faction-specific information for this company.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `augmentations` | [`Augmentations`](../wiki/_internal.types.augmentations#augmentations)[] | Augmentations available for purchase. |
| `requirements` | [`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements) | The requirements to gain an invitation to this faction. |

#### Defined in

[_internal/interfaces/company.d.ts:27](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L27)

___

### hostname

• `Optional` **hostname**: `string`

Hostname of the server, if available.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[hostname](../wiki/_internal.interfaces.company.ICompany#hostname)

#### Defined in

[_internal/interfaces/company.d.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L18)

___

### location

• **location**: [`Cities`](../wiki/_internal.types.cities#cities)

City the company is located in.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[location](../wiki/_internal.interfaces.company.ICompany#location)

#### Defined in

[_internal/interfaces/company.d.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L15)

___

### name

• **name**: [`Companies`](../wiki/_internal.types.companies#companies)

Name of the company.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[name](../wiki/_internal.interfaces.company.ICompany#name)

#### Defined in

[_internal/interfaces/company.d.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L12)

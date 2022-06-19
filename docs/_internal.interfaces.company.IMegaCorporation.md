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
| `requirements` | [`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements) | The requirements to gain an invitation to this faction. |
| `workOffered` | [`WorkTypes`](../wiki/_internal.types.work#worktypes)[] | Types of work offered by this faction. |

#### Defined in

[_internal/interfaces/company.d.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L28)

___

### hostname

• `Optional` **hostname**: `string`

Hostname of the server, if available.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[hostname](../wiki/_internal.interfaces.company.ICompany#hostname)

#### Defined in

[_internal/interfaces/company.d.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L19)

___

### location

• **location**: [`Cities`](../wiki/_internal.types.cities#cities)

City the company is located in.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[location](../wiki/_internal.interfaces.company.ICompany#location)

#### Defined in

[_internal/interfaces/company.d.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L16)

___

### name

• **name**: [`Companies`](../wiki/_internal.types.companies#companies)

Name of the company.

#### Inherited from

[ICompany](../wiki/_internal.interfaces.company.ICompany).[name](../wiki/_internal.interfaces.company.ICompany#name)

#### Defined in

[_internal/interfaces/company.d.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/company.d.ts#L13)

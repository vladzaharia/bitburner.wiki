# Interface: ICity

[_internal/interfaces/city](../wiki/_internal.interfaces.city).ICity

A city in Bitburner.

**`interface`**

## Table of contents

### Properties

- [faction](../wiki/_internal.interfaces.city.ICity#faction)
- [name](../wiki/_internal.interfaces.city.ICity#name)
- [rivals](../wiki/_internal.interfaces.city.ICity#rivals)

## Properties

### faction

• **faction**: `Object`

Faction-specific information for this city.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `requirements` | [`IFactionRequirements`](../wiki/_internal.interfaces.requirements.IFactionRequirements) | The requirements to gain an invitation to this faction. |
| `workOffered` | [`WorkTypes`](../wiki/_internal.types.work#worktypes)[] | Types of work offered by this faction. |

#### Defined in

[_internal/interfaces/city.d.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L17)

___

### name

• **name**: [`Cities`](../wiki/_internal.types.cities#cities)

The name of the city.

#### Defined in

[_internal/interfaces/city.d.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L11)

___

### rivals

• **rivals**: [`Cities`](../wiki/_internal.types.cities#cities)[]

The enemies this city has.

#### Defined in

[_internal/interfaces/city.d.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/city.d.ts#L14)

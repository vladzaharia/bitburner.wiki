# Interface: IAugmentationBenefits

[_internal/interfaces/benefits](../wiki/_internal.interfaces.benefits).IAugmentationBenefits

Benefits from purchasing an augmentation.

**`interface`**

## Table of contents

### Properties

- [agi](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#agi)
- [cha](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#cha)
- [crime](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#crime)
- [def](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#def)
- [dex](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#dex)
- [endgame](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#endgame)
- [focus](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#focus)
- [hack](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#hack)
- [hacknet](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#hacknet)
- [programs](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#programs)
- [startingMoney](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#startingmoney)
- [str](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#str)
- [work](../wiki/_internal.interfaces.benefits.IAugmentationBenefits#work)

## Properties

### agi

• `Optional` **agi**: [`ISkillBenefits`](../wiki/_internal.interfaces.benefits.ISkillBenefits)

Agility skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L21)

___

### cha

• `Optional` **cha**: [`ISkillBenefits`](../wiki/_internal.interfaces.benefits.ISkillBenefits)

Charisma skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L24)

___

### crime

• `Optional` **crime**: `Object`

Crime multipliers.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `money?` | `number` | Money gained from crimes. |
| `success?` | `number` | Success rate of crimes. |

#### Defined in

[_internal/interfaces/benefits.d.ts:57](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L57)

___

### def

• `Optional` **def**: [`ISkillBenefits`](../wiki/_internal.interfaces.benefits.ISkillBenefits)

Defense skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L15)

___

### dex

• `Optional` **dex**: [`ISkillBenefits`](../wiki/_internal.interfaces.benefits.ISkillBenefits)

Dexterity skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L18)

___

### endgame

• `Optional` **endgame**: `boolean`

Red pill gains access to endgame.

#### Defined in

[_internal/interfaces/benefits.d.ts:72](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L72)

___

### focus

• `Optional` **focus**: `boolean`

Removes penalty for not focusing.

#### Defined in

[_internal/interfaces/benefits.d.ts:75](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L75)

___

### hack

• `Optional` **hack**: [`IHackingBenefits`](../wiki/_internal.interfaces.benefits.IHackingBenefits)

Hacking skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:9](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L9)

___

### hacknet

• `Optional` **hacknet**: `Object`

Hacknet multipliers.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `coreCost?` | `number` | Cost of upgrading CPU cores. |
| `cost?` | `number` | Cost of purchasing a new hacknet node. |
| `levelCost?` | `number` | Cost of upgrading level. |
| `money?` | `number` | Money gained from hacknets. |
| `ramCost?` | `number` | Cost of upgrading RAM. |

#### Defined in

[_internal/interfaces/benefits.d.ts:27](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L27)

___

### programs

• `Optional` **programs**: [`Programs`](../wiki/_internal.types.programs#programs)[]

Keeps program between augmentation installs.

#### Defined in

[_internal/interfaces/benefits.d.ts:69](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L69)

___

### startingMoney

• `Optional` **startingMoney**: `number`

Increases player's starting money between augmentation installs.

#### Defined in

[_internal/interfaces/benefits.d.ts:66](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L66)

___

### str

• `Optional` **str**: [`ISkillBenefits`](../wiki/_internal.interfaces.benefits.ISkillBenefits)

Strength skill multipliers.

#### Defined in

[_internal/interfaces/benefits.d.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L12)

___

### work

• `Optional` **work**: `Object`

Company/Faction multipliers.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `company?` | `number` | Reputation gained from working for a company. |
| `faction?` | `number` | Reputation gained from working for a faction. |
| `money?` | `number` | Money gained from working for a company. |

#### Defined in

[_internal/interfaces/benefits.d.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/benefits.d.ts#L45)

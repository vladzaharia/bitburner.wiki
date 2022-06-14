# Interface: IProgram

[_internal/interfaces/program](../wiki/_internal.interfaces.program).IProgram

## Table of contents

### Properties

- [create](../wiki/_internal.interfaces.program.IProgram#create)
- [darkweb](../wiki/_internal.interfaces.program.IProgram#darkweb)
- [isOpener](../wiki/_internal.interfaces.program.IProgram#isopener)
- [name](../wiki/_internal.interfaces.program.IProgram#name)

## Properties

### create

• **create**: `Object`

Acquirable through creating.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `skill` | `number` | Hacking level required to create the program. |
| `time` | `number` | Time it takes to create this program. |

#### Defined in

[_internal/interfaces/program.d.ts:8](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/program.d.ts#L8)

___

### darkweb

• **darkweb**: `Object`

Acquirable through the darkweb.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `cost` | `number` | Cost to purchase the program. |

#### Defined in

[_internal/interfaces/program.d.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/program.d.ts#L17)

___

### isOpener

• `Optional` **isOpener**: `boolean`

Whether program is a port opener.

#### Defined in

[_internal/interfaces/program.d.ts:23](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/program.d.ts#L23)

___

### name

• **name**: [`Programs`](../wiki/_internal.types.programs#programs)

Name of the program.

#### Defined in

[_internal/interfaces/program.d.ts:5](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/program.d.ts#L5)

# Class: Script

[_internal/classes/script/_base](../wiki/_internal.classes.script._base).Script

Path to hack script to execute on hosts.

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.script._base.Script#constructor)

### Properties

- [\_filename](../wiki/_internal.classes.script._base.Script#_filename)
- [\_ns](../wiki/_internal.classes.script._base.Script#_ns)

### Methods

- [execute](../wiki/_internal.classes.script._base.Script#execute)

## Constructors

### constructor

• **new Script**(`ns`, `name`)

Create new script instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `name` | [`Scripts`](../wiki/_internal.types.scripts#scripts) | The name of the script. |

#### Defined in

[_internal/classes/script/_base.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/script/_base.ts#L19)

## Properties

### \_filename

• `Private` **\_filename**: [`Scripts`](../wiki/_internal.types.scripts#scripts)

The name of the script

#### Defined in

[_internal/classes/script/_base.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/script/_base.ts#L11)

___

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/script/_base.ts:8](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/script/_base.ts#L8)

## Methods

### execute

▸ **execute**(`hostname`, `threads`, `args`): `Promise`<`boolean`\>

Execute the script, copying it if necessary.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hostname` | `string` | The hostname on which to execute the script. |
| `threads` | `number` | - |
| `args` | `string`[] | - |

#### Returns

`Promise`<`boolean`\>

Whether the script was successfully executed.

#### Defined in

[_internal/classes/script/_base.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/script/_base.ts#L31)

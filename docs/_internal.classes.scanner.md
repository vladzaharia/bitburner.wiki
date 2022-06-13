# Module: \_internal/classes/scanner

## Table of contents

### Classes

- [Scanner](../wiki/_internal.classes.scanner.Scanner)

### Functions

- [canCrack](../wiki/_internal.classes.scanner#cancrack)
- [canHack](../wiki/_internal.classes.scanner#canhack)

## Functions

### canCrack

▸ **canCrack**(`ns`, `hostname`): `boolean`

Check if `hostname` can be cracked by current port openers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | The hostname to check. |

#### Returns

`boolean`

Whether `hostname` can be cracked.

#### Defined in

[_internal/classes/scanner.ts:198](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L198)

___

### canHack

▸ **canHack**(`ns`, `hostname`): `boolean`

Check if `hostname` can be hacked by current hacking level.

**`export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | The hostname to check. |

#### Returns

`boolean`

Whether `hostname` can be cracked.

#### Defined in

[_internal/classes/scanner.ts:210](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L210)

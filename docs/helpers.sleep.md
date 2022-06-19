# Module: helpers/sleep

## Table of contents

### Functions

- [getHumanDuration](../wiki/helpers.sleep#gethumanduration)
- [sleep](../wiki/helpers.sleep#sleep)

## Importable

### sleep

▸ **sleep**(`ns`, `duration`, `print?`): `Promise`<``true``\>

Sleeps for `duration` and prints a user-readable string.

**`export`**

**`async`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `duration` | `number` | `undefined` | - |
| `print` | `boolean` | `true` | - |

#### Returns

`Promise`<``true``\>

Always returns true

#### Defined in

[helpers/sleep.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/sleep.ts#L13)

## Other

### getHumanDuration

▸ **getHumanDuration**(`duration`): `string`

Converts a duration in ms to a human readable string like "1 hour".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `duration` | `number` | Duration to convert, in ms. |

#### Returns

`string`

#### Defined in

[helpers/sleep.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/sleep.ts#L34)

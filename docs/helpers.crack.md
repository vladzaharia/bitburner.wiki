# Module: helpers/crack

## Table of contents

### Functions

- [crack](../wiki/helpers.crack#crack)
- [getPortOpeners](../wiki/helpers.crack#getportopeners)
- [main](../wiki/helpers.crack#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Crack host(s) from Terminal.

**`export`**

**`example`** Crack single passed in host.
```shell
run /helpers/crack.js [host0]
```

**`example`** Crack multiple passed in hosts.
```shell
run /helpers/crack.js [host0] ... [hostn]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[helpers/crack.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/crack.ts#L22)

## Importable

### crack

▸ **crack**(`ns`, `hostname`): `void`

Crack given host using available port openers and nuke.

**`export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | Hostname to crack |

#### Returns

`void`

#### Defined in

[helpers/crack.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/crack.ts#L41)

___

### getPortOpeners

▸ **getPortOpeners**(`ns`): `string`[]

Get available port openers.

**`export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`string`[]

Port openers available.

#### Defined in

[helpers/crack.ts:64](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/crack.ts#L64)

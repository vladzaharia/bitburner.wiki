# Module: helpers/weaken

## Table of contents

### Functions

- [main](../wiki/helpers.weaken#main)
- [weaken](../wiki/helpers.weaken#weaken)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Weaken host(s) from Terminal.

**`export`**

**`example`** Weaken single passed in host.
```shell
run /helpers/weaken.js [host0]
```

**`example`** Weaken multiple passed in hosts.
```shell
run /helpers/weaken.js [host0] ... [hostn]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[helpers/weaken.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/weaken.ts#L20)

## Importable

### weaken

▸ **weaken**(`ns`, `hostname`): `Promise`<`number`\>

Weaken host at `hostname`.

**`export`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | Host to weaken. |

#### Returns

`Promise`<`number`\>

The amount by which the server's security level was decreased.

#### Defined in

[helpers/weaken.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/weaken.ts#L44)

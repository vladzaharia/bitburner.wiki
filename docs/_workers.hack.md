# Module: \_workers/hack

## Table of contents

### Functions

- [hack](../wiki/_workers.hack#hack)
- [main](../wiki/_workers.hack#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Hack host(s) from Terminal.

**`export`**

**`example`** Hack single passed in host.
```shell
run /helpers/hack.js [host0]
```

**`example`** Hack multiple passed in hosts.
```shell
run /helpers/hack.js [host0] ... [hostn]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[_workers/hack.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_workers/hack.ts#L20)

## Importable

### hack

▸ **hack**(`ns`, `hostname`): `Promise`<`number`\>

Hack host at `hostname`.

**`export`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | Host to hack. |

#### Returns

`Promise`<`number`\>

The amount of money that was hacked.

#### Defined in

[_workers/hack.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/_workers/hack.ts#L44)

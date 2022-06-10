# Module: helpers/route

## Table of contents

### Functions

- [main](../wiki/helpers.route#main)
- [printRoute](../wiki/helpers.route#printroute)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Get route to a host using the Terminal.

**`export`**

**`example`** Gets route to single passed in host.
```shell
run /helpers/backdoor.js [host0]
```

**`example`** Gets route to multiple passed in hosts.
```shell
run /helpers/backdor.js [host0] ... [hostn]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[helpers/route.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/route.ts#L22)

## Importable

### printRoute

▸ **printRoute**(`ns`, `route`): `void`

Print the route to a host.

**`export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `route` | ``false`` \| `string`[] | Route to use to backdoor, including target. |

#### Returns

`void`

#### Defined in

[helpers/route.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/route.ts#L45)

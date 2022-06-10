# Module: helpers/sf4/backdoor

## Table of contents

### Functions

- [backdoor](../wiki/helpers.sf4.backdoor#backdoor)
- [main](../wiki/helpers.sf4.backdoor#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Backdoor a host using the Terminal.

**`alpha`** Does not currently backdoor, only prints out route.

**`example`** Backdoor single passed in host.
```shell
run /helpers/backdoor.js [host0]
```

**`example`** Backdoor multiple passed in hosts.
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

[helpers/sf4/backdoor.ts:23](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/sf4/backdoor.ts#L23)

## Importable

### backdoor

▸ **backdoor**(`ns`, `route`): `Promise`<`void`\>

Connect to a host chain using `route` and backdoor the last server.

**`alpha`** Does not currently backdoor, only prints out route.

**`export`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `route` | ``false`` \| `string`[] | Route to use to backdoor, including target. |

#### Returns

`Promise`<`void`\>

#### Defined in

[helpers/sf4/backdoor.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/sf4/backdoor.ts#L45)

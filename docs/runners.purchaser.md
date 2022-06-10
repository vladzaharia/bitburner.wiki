# Module: runners/purchaser

## Table of contents

### Functions

- [main](../wiki/runners.purchaser#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Automatically maintain personal servers.

Each cycle will:
 - Check for RAM upgrade based on available money.
 - If RAM needs upgrading, sell all purchased servers.
 - Fill available servers up to capacity in pools.

**`export`**

**`example`**
```shell
run /node/ps-control-purchaser.js
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[runners/purchaser.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/runners/purchaser.ts#L35)

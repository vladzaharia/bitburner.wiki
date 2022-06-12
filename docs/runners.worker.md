# Module: runners/worker

## Table of contents

### Functions

- [main](../wiki/runners.worker#main)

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

[runners/worker.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/runners/worker.ts#L24)

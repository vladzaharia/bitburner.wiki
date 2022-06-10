# Module: runners/formulas/hacknet

## Table of contents

### Functions

- [main](../wiki/runners.formulas.hacknet#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Automatically maintain Hacknet nodes, using Formulas API for better prediction algorithms.

Each cycle will:
 - Upgrade any nodes to "baseline" (first node).
 - Compare cost/benefit of each upgrade.
 - Purchase best available upgrade across all nodes or purchase a new node.

**`export`**

**`example`**
```shell
run /node/ps-control-hacknet.js
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[runners/formulas/hacknet.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/runners/formulas/hacknet.ts#L35)

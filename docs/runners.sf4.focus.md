# Module: runners/sf4/focus

## Table of contents

### Functions

- [main](../wiki/runners.sf4.focus#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Automatically manage user's focus.

Each cycle will:
 - Check what is currently focusable.
 - Execute highest priority focusable.

Currently enrolled focusables:
 - Program creation
 - Faction work

**Note:** Requires access to `singularity`, either on BN4 or SF4.

**`export`**

**`example`**
```shell
run /runner/sf4/focus.js
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[runners/sf4/focus.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/runners/sf4/focus.ts#L35)

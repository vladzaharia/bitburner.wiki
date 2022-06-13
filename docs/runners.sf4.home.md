# Module: runners/sf4/home

## Table of contents

### Functions

- [main](../wiki/runners.sf4.home#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Automatically upgrade "home" server.

Each cycle will:
 - Check for cheapest upgrade of Tor, RAM, or Darkweb program.
 - Purchase upgrade, if possible.

**Note:** Requires access to `singularity`, either on BN4 or SF4.

**`export`**

**`example`**
```shell
run /runner/sf4/home.js
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[runners/sf4/home.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/runners/sf4/home.ts#L25)

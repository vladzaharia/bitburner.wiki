# Module: sync

## Table of contents

### Functions

- [main](../wiki/sync#main)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Synchronizes files with hosted version. Base URL can be passed in as `args[0]`.

**`export`**

**`example`** Synchronize with default server
run /sync.js

**`example`** Synchronize with custom server
run /sync.js http://1.2.3.4:8123

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[sync.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/sync.ts#L20)

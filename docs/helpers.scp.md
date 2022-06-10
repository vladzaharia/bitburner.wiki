# Module: helpers/scp

## Table of contents

### Functions

- [main](../wiki/helpers.scp#main)
- [scp](../wiki/helpers.scp#scp)

## Executable

### main

▸ **main**(`ns`): `Promise`<`void`\>

Copy `filename`, along with helper files, to `hostname`.

**`export`**

**`example`** Copy `filename` to `host`.
```shell
run /helpers/scp.js [host] [filename]
```

**`example`** Copy multiple files to `host`.
```shell
run /helpers/hack.js [host] [file0] ... [filen]
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Returns

`Promise`<`void`\>

#### Defined in

[helpers/scp.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/scp.ts#L20)

## Importable

### scp

▸ **scp**(`ns`, `hostname`, `filenames`): `Promise`<`boolean`\>

Copy `filenames`, along with helper scripts in `/helpers` to `hostname`.

**`export`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `hostname` | `string` | The host to copy files to. |
| `filenames` | `string`[] | The files to copy, in addition to all files in `/helpers`. |

#### Returns

`Promise`<`boolean`\>

Whether the files were copied over successfully.

#### Defined in

[helpers/scp.ts:39](https://github.com/vladzaharia/bitburner/blob/main/src/helpers/scp.ts#L39)

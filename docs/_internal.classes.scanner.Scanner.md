# Class: Scanner

[_internal/classes/scanner](../wiki/_internal.classes.scanner).Scanner

Discovers and documents

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.scanner.Scanner#constructor)

### Properties

- [\_hostMap](../wiki/_internal.classes.scanner.Scanner#_hostmap)
- [\_hostnames](../wiki/_internal.classes.scanner.Scanner#_hostnames)
- [\_ns](../wiki/_internal.classes.scanner.Scanner#_ns)
- [\_workers](../wiki/_internal.classes.scanner.Scanner#_workers)

### Methods

- [\_isWorker](../wiki/_internal.classes.scanner.Scanner#_isworker)
- [\_updateHost](../wiki/_internal.classes.scanner.Scanner#_updatehost)
- [\_updateHosts](../wiki/_internal.classes.scanner.Scanner#_updatehosts)
- [\_updateWorkers](../wiki/_internal.classes.scanner.Scanner#_updateworkers)
- [getHost](../wiki/_internal.classes.scanner.Scanner#gethost)
- [getHostnames](../wiki/_internal.classes.scanner.Scanner#gethostnames)
- [getHosts](../wiki/_internal.classes.scanner.Scanner#gethosts)

## Constructors

### constructor

• **new Scanner**(`ns`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `ns` | `NS` |

#### Defined in

[_internal/classes/scanner.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L20)

## Properties

### \_hostMap

• `Private` **\_hostMap**: `Object` = `{}`

#### Index signature

▪ [key: `string`]: [`IHost`](../wiki/_internal.interfaces.host.IHost)

#### Defined in

[_internal/classes/scanner.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L18)

___

### \_hostnames

• `Private` **\_hostnames**: `string`[] = `[]`

#### Defined in

[_internal/classes/scanner.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L17)

___

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/scanner.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L13)

___

### \_workers

• `Private` **\_workers**: `string`[] = `[]`

List of workers

#### Defined in

[_internal/classes/scanner.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L16)

## Methods

### \_isWorker

▸ `Private` **_isWorker**(`hostname`, `updateWorker?`): `boolean`

Checks whether `hostname` is a worker.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `hostname` | `string` | `undefined` | The hostname to check. |
| `updateWorker` | `boolean` | `true` | - |

#### Returns

`boolean`

Whether the hostname is a worker or other host.

#### Defined in

[_internal/classes/scanner.ts:174](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L174)

___

### \_updateHost

▸ `Private` **_updateHost**(`hostname`, `route?`): [`IHost`](../wiki/_internal.interfaces.host.IHost)

Update host information in `_hostMap`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hostname` | `string` | The hostname of the host to update. |
| `route` | `string`[] | The route to host. If not provided, existing route is used. |

#### Returns

[`IHost`](../wiki/_internal.interfaces.host.IHost)

Host object for `hostname`, after it is updated.

#### Defined in

[_internal/classes/scanner.ts:120](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L120)

___

### \_updateHosts

▸ `Private` **_updateHosts**(): `string`[]

Updates all hosts, both the `_hostnames` list and the `_hostMap` mapping.

#### Returns

`string`[]

All discovered hostnames.

#### Defined in

[_internal/classes/scanner.ts:90](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L90)

___

### \_updateWorkers

▸ `Private` **_updateWorkers**(): `string`[]

Updates the list of purchased workers.

#### Returns

`string`[]

Current list of workers.

#### Defined in

[_internal/classes/scanner.ts:157](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L157)

___

### getHost

▸ **getHost**(`hostname`): [`IHost`](../wiki/_internal.interfaces.host.IHost)

Get host object for `hostname`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hostname` | `string` | The hostname to update and lookup. |

#### Returns

[`IHost`](../wiki/_internal.interfaces.host.IHost)

The host object for `hostname`.

#### Defined in

[_internal/classes/scanner.ts:36](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L36)

___

### getHostnames

▸ **getHostnames**(`scanType`): `string`[]

Get all hostnames based on provided `scanType`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `scanType` | [`ScanType`](../wiki/_internal.types.scanner#scantype) | The scan to perform. |

#### Returns

`string`[]

All hostnames, according to the `scanType`.

#### Defined in

[_internal/classes/scanner.ts:81](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L81)

___

### getHosts

▸ **getHosts**(`scanType`): [`IHost`](../wiki/_internal.interfaces.host.IHost)[]

Get all host objects based on provided `scanType`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `scanType` | [`ScanType`](../wiki/_internal.types.scanner#scantype) | The scan to perform. |

#### Returns

[`IHost`](../wiki/_internal.interfaces.host.IHost)[]

All host objects, according to the `scanType`.

#### Defined in

[_internal/classes/scanner.ts:49](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/scanner.ts#L49)

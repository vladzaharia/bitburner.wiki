# Interface: IHost

[_internal/interfaces/host](../wiki/_internal.interfaces.host).IHost

A host that can be connected to.

**`interface`**

## Table of contents

### Properties

- [capabilities](../wiki/_internal.interfaces.host.IHost#capabilities)
- [hostname](../wiki/_internal.interfaces.host.IHost#hostname)
- [money](../wiki/_internal.interfaces.host.IHost#money)
- [ram](../wiki/_internal.interfaces.host.IHost#ram)
- [route](../wiki/_internal.interfaces.host.IHost#route)
- [security](../wiki/_internal.interfaces.host.IHost#security)

## Properties

### capabilities

• **capabilities**: `Object`

Our capabilities against this host.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `crackable` | `boolean` | Can crack this host.  User has more port openers than ports needed. |
| `hackable` | `boolean` | Host can be hack()ed and backdoored.  User's hacking level is above the minimimum. |
| `rooted` | `boolean` | Can execute scripts on this host. |

#### Defined in

[_internal/interfaces/host.d.ts:43](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L43)

___

### hostname

• **hostname**: `string`

Hostname of the host.

#### Defined in

[_internal/interfaces/host.d.ts:7](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L7)

___

### money

• **money**: `Object`

Money properties on this host.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `current` | `number` | Current available money. |
| `max` | `number` | Maximum money for this host. |

#### Defined in

[_internal/interfaces/host.d.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L22)

___

### ram

• **ram**: `Object`

RAM properties on this host.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `current` | `number` | Currently used RAM. |
| `max` | `number` | Maximum RAM on this host. |

#### Defined in

[_internal/interfaces/host.d.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L13)

___

### route

• **route**: `string`[]

Route from "homee" to `hostname`

#### Defined in

[_internal/interfaces/host.d.ts:10](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L10)

___

### security

• **security**: `Object`

Security level properties on this host.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `current` | `number` | Current security level. |
| `hack` | `number` | Minimum hacking level required to hack host. |
| `min` | `number` | Minimum security level for this host. |

#### Defined in

[_internal/interfaces/host.d.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/host.d.ts#L31)

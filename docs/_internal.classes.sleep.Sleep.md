# Class: Sleep

[_internal/classes/sleep](../wiki/_internal.classes.sleep).Sleep

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.sleep.Sleep#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.sleep.Sleep#_ns)
- [\_sleepParams](../wiki/_internal.classes.sleep.Sleep#_sleepparams)
- [\_sleepTime](../wiki/_internal.classes.sleep.Sleep#_sleeptime)
- [\_sleepType](../wiki/_internal.classes.sleep.Sleep#_sleeptype)

### Methods

- [\_deepSleep](../wiki/_internal.classes.sleep.Sleep#_deepsleep)
- [\_isLightSleep](../wiki/_internal.classes.sleep.Sleep#_islightsleep)
- [\_lightSleep](../wiki/_internal.classes.sleep.Sleep#_lightsleep)
- [sleep](../wiki/_internal.classes.sleep.Sleep#sleep)

## Constructors

### constructor

• **new Sleep**(`ns`, `sleepParams`, `sleepType?`)

Constructs a new sleeper.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `sleepParams` | [`ISleep`](../wiki/_internal.interfaces.sleep#isleep) | `undefined` | Parameters for sleeping. |
| `sleepType` | [`SleepType`](../wiki/_internal.types.sleep#sleeptype) | `"deep"` | The type of sleep, defaults to "deep". |

#### Defined in

[_internal/classes/sleep.ts:26](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L26)

## Properties

### \_ns

• `Private` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/sleep.ts:8](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L8)

___

### \_sleepParams

• `Private` **\_sleepParams**: [`ISleep`](../wiki/_internal.interfaces.sleep#isleep)

Sleep parameters.

#### Defined in

[_internal/classes/sleep.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L14)

___

### \_sleepTime

• `Private` **\_sleepTime**: `number` = `0`

Current sleep time.

#### Defined in

[_internal/classes/sleep.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L17)

___

### \_sleepType

• `Private` **\_sleepType**: [`SleepType`](../wiki/_internal.types.sleep#sleeptype)

The type of sleep.

#### Defined in

[_internal/classes/sleep.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L11)

## Methods

### \_deepSleep

▸ `Private` **_deepSleep**(`print?`): `Promise`<``true``\>

Deep sleep according to `sleepParams`.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `print` | `boolean` | `true` | Whether to print debug log. |

#### Returns

`Promise`<``true``\>

#### Defined in

[_internal/classes/sleep.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L56)

___

### \_isLightSleep

▸ `Private` **_isLightSleep**(`a`): a is ILightSleep

Check if `a` is a light script interface.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `a` | `any` | The `ISleep` to check. |

#### Returns

a is ILightSleep

True if `a` is `ILightSleep`, false otherwise.

#### Defined in

[_internal/classes/sleep.ts:103](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L103)

___

### \_lightSleep

▸ `Private` **_lightSleep**(`print?`): `Promise`<`void`\>

Light sleep according to `sleepParams`.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `print` | `boolean` | `true` | Whether to print debug log. |

#### Returns

`Promise`<`void`\>

#### Defined in

[_internal/classes/sleep.ts:73](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L73)

___

### sleep

▸ **sleep**(`print?`): `Promise`<`void`\>

Sleep according to `sleepParams`.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `print` | `boolean` | `true` | Whether to print debug log. |

#### Returns

`Promise`<`void`\>

#### Defined in

[_internal/classes/sleep.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/sleep.ts#L41)

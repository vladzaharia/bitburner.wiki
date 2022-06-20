# Interface: ILightSleep

[_internal/interfaces/sleep](../wiki/_internal.interfaces.sleep).ILightSleep

Light sleep interface.

## Hierarchy

- [`IDeepSleep`](../wiki/_internal.interfaces.sleep.IDeepSleep)

  ↳ **`ILightSleep`**

## Table of contents

### Properties

- [checkInterval](../wiki/_internal.interfaces.sleep.ILightSleep#checkinterval)
- [sleepTime](../wiki/_internal.interfaces.sleep.ILightSleep#sleeptime)

### Methods

- [checkFn](../wiki/_internal.interfaces.sleep.ILightSleep#checkfn)
- [finishFn](../wiki/_internal.interfaces.sleep.ILightSleep#finishfn)

## Properties

### checkInterval

• **checkInterval**: `number`

Interval at which to check.

#### Defined in

[_internal/interfaces/sleep.d.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L19)

___

### sleepTime

• **sleepTime**: `number`

Time to sleep in total.

#### Inherited from

[IDeepSleep](../wiki/_internal.interfaces.sleep.IDeepSleep).[sleepTime](../wiki/_internal.interfaces.sleep.IDeepSleep#sleeptime)

#### Defined in

[_internal/interfaces/sleep.d.ts:6](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L6)

## Methods

### checkFn

▸ **checkFn**(): `boolean`

Function to execute to check.

#### Returns

`boolean`

True to keep working, false to stop.

#### Defined in

[_internal/interfaces/sleep.d.ts:26](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L26)

___

### finishFn

▸ `Optional` **finishFn**(): `void`

Function to execute to when finished sleeping.

#### Returns

`void`

#### Inherited from

[IDeepSleep](../wiki/_internal.interfaces.sleep.IDeepSleep).[finishFn](../wiki/_internal.interfaces.sleep.IDeepSleep#finishfn)

#### Defined in

[_internal/interfaces/sleep.d.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L11)

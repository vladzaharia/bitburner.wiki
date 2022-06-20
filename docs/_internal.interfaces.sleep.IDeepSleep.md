# Interface: IDeepSleep

[_internal/interfaces/sleep](../wiki/_internal.interfaces.sleep).IDeepSleep

Deep sleep interface.

## Hierarchy

- **`IDeepSleep`**

  ↳ [`ILightSleep`](../wiki/_internal.interfaces.sleep.ILightSleep)

## Table of contents

### Properties

- [sleepTime](../wiki/_internal.interfaces.sleep.IDeepSleep#sleeptime)

### Methods

- [finishFn](../wiki/_internal.interfaces.sleep.IDeepSleep#finishfn)

## Properties

### sleepTime

• **sleepTime**: `number`

Time to sleep in total.

#### Defined in

[_internal/interfaces/sleep.d.ts:6](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L6)

## Methods

### finishFn

▸ `Optional` **finishFn**(): `void`

Function to execute to when finished sleeping.

#### Returns

`void`

#### Defined in

[_internal/interfaces/sleep.d.ts:11](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/sleep.d.ts#L11)

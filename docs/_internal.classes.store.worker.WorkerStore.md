# Class: WorkerStore

[_internal/classes/store/worker](../wiki/_internal.classes.store.worker).WorkerStore

Layer on top of `NS` to simplify worker management.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store._base.Store)<`WorkerPurchaseParams`, `WorkerSellParams`\>

  ↳ **`WorkerStore`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store.worker.WorkerStore#constructor)

### Properties

- [\_currentRAM](../wiki/_internal.classes.store.worker.WorkerStore#_currentram)
- [\_ns](../wiki/_internal.classes.store.worker.WorkerStore#_ns)
- [\_workers](../wiki/_internal.classes.store.worker.WorkerStore#_workers)

### Methods

- [\_checkParams](../wiki/_internal.classes.store.worker.WorkerStore#_checkparams)
- [\_getBestRAMPurchase](../wiki/_internal.classes.store.worker.WorkerStore#_getbestrampurchase)
- [\_getWorkerName](../wiki/_internal.classes.store.worker.WorkerStore#_getworkername)
- [\_purchase](../wiki/_internal.classes.store.worker.WorkerStore#_purchase)
- [\_sell](../wiki/_internal.classes.store.worker.WorkerStore#_sell)
- [\_updateCurrentRAM](../wiki/_internal.classes.store.worker.WorkerStore#_updatecurrentram)
- [\_updateWorkers](../wiki/_internal.classes.store.worker.WorkerStore#_updateworkers)
- [canPurchase](../wiki/_internal.classes.store.worker.WorkerStore#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.store.worker.WorkerStore#getavailablemoney)
- [getCurrentRAM](../wiki/_internal.classes.store.worker.WorkerStore#getcurrentram)
- [getPurchaseCost](../wiki/_internal.classes.store.worker.WorkerStore#getpurchasecost)
- [getWorkers](../wiki/_internal.classes.store.worker.WorkerStore#getworkers)
- [purchase](../wiki/_internal.classes.store.worker.WorkerStore#purchase)
- [sell](../wiki/_internal.classes.store.worker.WorkerStore#sell)
- [sellServersIfNeeded](../wiki/_internal.classes.store.worker.WorkerStore#sellserversifneeded)

## Constructors

### constructor

• **new WorkerStore**(`ns`)

Creates a new Hacknet instance which allows for purchasing and upgrading nodes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[constructor](../wiki/_internal.classes.store._base.Store#constructor)

#### Defined in

[_internal/classes/store/worker.ts:46](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L46)

## Properties

### \_currentRAM

• `Private` **\_currentRAM**: `number` = `8`

Current RAM count

#### Defined in

[_internal/classes/store/worker.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L38)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[_ns](../wiki/_internal.classes.store._base.Store#_ns)

#### Defined in

[_internal/classes/store/_base.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L16)

___

### \_workers

• `Private` **\_workers**: `string`[] = `[]`

Current number of nodes purchased.

#### Defined in

[_internal/classes/store/worker.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L35)

## Methods

### \_checkParams

▸ `Protected` **_checkParams**(`params`): `boolean`

Verifies that the RAM is divisible by 8.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerPurchaseParams` \| `WorkerSellParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[_checkParams](../wiki/_internal.classes.store._base.Store#_checkparams)

#### Defined in

[_internal/classes/store/worker.ts:208](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L208)

___

### \_getBestRAMPurchase

▸ `Private` **_getBestRAMPurchase**(): `number`

Gets best available RAM purchase.

#### Returns

`number`

The best available RAM purchase, based on available money.

#### Defined in

[_internal/classes/store/worker.ts:183](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L183)

___

### \_getWorkerName

▸ `Private` **_getWorkerName**(): `string`

#### Returns

`string`

#### Defined in

[_internal/classes/store/worker.ts:237](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L237)

___

### \_purchase

▸ `Protected` **_purchase**(`params`): `Promise`<`boolean`\>

Purchase a new worker with `params.ram`.

**`override`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerPurchaseParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[_purchase](../wiki/_internal.classes.store._base.Store#_purchase)

#### Defined in

[_internal/classes/store/worker.ts:98](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L98)

___

### \_sell

▸ `Protected` **_sell**(`params`): `Promise`<`boolean`\>

Sell a worker with hostnmae `params.hostname`.

**`override`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerSellParams` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[_sell](../wiki/_internal.classes.store._base.Store#_sell)

#### Defined in

[_internal/classes/store/worker.ts:129](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L129)

___

### \_updateCurrentRAM

▸ `Private` **_updateCurrentRAM**(): `number`

Update the current RAM of purchased workers.

#### Returns

`number`

The RAM of the first worker if available, `this._currentRAM` otherwise.

#### Defined in

[_internal/classes/store/worker.ts:255](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L255)

___

### \_updateWorkers

▸ `Private` **_updateWorkers**(): `string`[]

Update the number of workers purchased.

#### Returns

`string`[]

The number of workers purchased.

#### Defined in

[_internal/classes/store/worker.ts:246](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L246)

___

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Checks whether the user can purchase based on parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerPurchaseParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether this transaction is possible.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[canPurchase](../wiki/_internal.classes.store._base.Store#canpurchase)

#### Defined in

[_internal/classes/store/_base.ts:60](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L60)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this store.

#### Returns

`number`

Available money according to `this._budget`.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[getAvailableMoney](../wiki/_internal.classes.store._base.Store#getavailablemoney)

#### Defined in

[_internal/classes/store/_base.ts:42](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L42)

___

### getCurrentRAM

▸ **getCurrentRAM**(): `number`

Gets current RAM value.

#### Returns

`number`

Current RAM value based on available money.

#### Defined in

[_internal/classes/store/worker.ts:75](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L75)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchasing a new worker with `params.ram`.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerPurchaseParams` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[getPurchaseCost](../wiki/_internal.classes.store._base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/worker.ts:65](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L65)

___

### getWorkers

▸ **getWorkers**(): `string`[]

Gets current workers.

#### Returns

`string`[]

All purchased workers.

#### Defined in

[_internal/classes/store/worker.ts:85](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L85)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerPurchaseParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[purchase](../wiki/_internal.classes.store._base.Store#purchase)

#### Defined in

[_internal/classes/store/_base.ts:86](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L86)

___

### sell

▸ **sell**(`params`): `Promise`<`boolean`\>

Sell an item with params `params`, if possible.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `WorkerSellParams` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[sell](../wiki/_internal.classes.store._base.Store#sell)

#### Defined in

[_internal/classes/store/_base.ts:123](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L123)

___

### sellServersIfNeeded

▸ **sellServersIfNeeded**(): `Promise`<`boolean`\>

Check RAM level based on available money, and sell servers if needed.

**`async`**

#### Returns

`Promise`<`boolean`\>

Whether servers were sold.

#### Defined in

[_internal/classes/store/worker.ts:150](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/worker.ts#L150)

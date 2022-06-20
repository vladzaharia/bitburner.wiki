# Class: Store<P, S\>

[_internal/classes/store/_base](../wiki/_internal.classes.store._base).Store

Abstract class representing an entity capable of purchasing and selling.

**`abstract`**

## Type parameters

| Name | Description |
| :------ | :------ |
| `P` | The purchase parameters for implementing classes. |
| `S` | The sell parameters for implementing classes. |

## Hierarchy

- **`Store`**

  ↳ [`AugmentationStore`](../wiki/_internal.classes.store.augmentations.AugmentationStore)

  ↳ [`HacknetStore`](../wiki/_internal.classes.store.hacknet.HacknetStore)

  ↳ [`HomeStore`](../wiki/_internal.classes.store.home.HomeStore)

  ↳ [`WorkerStore`](../wiki/_internal.classes.store.worker.WorkerStore)

## Implements

- [`IPurchaseable`](../wiki/_internal.interfaces.store.IPurchaseable)<`P`\>
- [`ISellable`](../wiki/_internal.interfaces.store.ISellable)<`S`\>

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store._base.Store#constructor)

### Properties

- [\_budget](../wiki/_internal.classes.store._base.Store#_budget)
- [\_ns](../wiki/_internal.classes.store._base.Store#_ns)

### Methods

- [\_checkParams](../wiki/_internal.classes.store._base.Store#_checkparams)
- [\_checkParamsInternal](../wiki/_internal.classes.store._base.Store#_checkparamsinternal)
- [\_purchase](../wiki/_internal.classes.store._base.Store#_purchase)
- [\_sell](../wiki/_internal.classes.store._base.Store#_sell)
- [canPurchase](../wiki/_internal.classes.store._base.Store#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.store._base.Store#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.store._base.Store#getpurchasecost)
- [purchase](../wiki/_internal.classes.store._base.Store#purchase)
- [sell](../wiki/_internal.classes.store._base.Store#sell)

## Constructors

### constructor

• **new Store**<`P`, `S`\>(`ns`, `budget`)

#### Type parameters

| Name |
| :------ |
| `P` |
| `S` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `budget` | `number` | Budget, as whole number or percentage of max money. |

#### Defined in

[_internal/classes/store/_base.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L31)

## Properties

### \_budget

• `Private` `Readonly` **\_budget**: `number`

Budget available to this purchaser.

- If > 1, interpreted as exact budget.
- If < 1, interpreted as percentage of available money.
- Use 0 to disable purchasing.

#### Defined in

[_internal/classes/store/_base.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L24)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/store/_base.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L15)

## Methods

### \_checkParams

▸ `Protected` **_checkParams**(`params`): `boolean`

Verify the purchase parameters, must be overridden by implementing classes.

**`virtual`** Must be overridden by implementing classes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` \| `S` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Defined in

[_internal/classes/store/_base.ts:163](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L163)

___

### \_checkParamsInternal

▸ `Private` **_checkParamsInternal**(`params`): ``true``

Verify the purchase parameters, executed before `canPurchase`, `purchase`, and `sell`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` \| `S` | Parameters for this transaction. |

#### Returns

``true``

Whether the parameters are valid.

#### Defined in

[_internal/classes/store/_base.ts:147](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L147)

___

### \_purchase

▸ `Protected` **_purchase**(`params`): `Promise`<`boolean`\>

Purchase an item, must be overridden by implementing classes.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Defined in

[_internal/classes/store/_base.ts:110](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L110)

___

### \_sell

▸ `Protected` **_sell**(`params`): `Promise`<`boolean`\>

Sell an item with params `params`, must be overridden by implementing classes if supported.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `S` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Defined in

[_internal/classes/store/_base.ts:137](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L137)

___

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Checks whether the user can purchase based on parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`boolean`

Whether this transaction is possible.

#### Implementation of

[IPurchaseable](../wiki/_internal.interfaces.store.IPurchaseable).[canPurchase](../wiki/_internal.interfaces.store.IPurchaseable#canpurchase)

#### Defined in

[_internal/classes/store/_base.ts:59](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L59)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this store.

#### Returns

`number`

Available money according to `this._budget`.

#### Implementation of

[IPurchaseable](../wiki/_internal.interfaces.store.IPurchaseable).[getAvailableMoney](../wiki/_internal.interfaces.store.IPurchaseable#getavailablemoney)

#### Defined in

[_internal/classes/store/_base.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L41)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchase with parameters `params`.

**`virtual`** Must be overridden by implementing classes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Implementation of

[IPurchaseable](../wiki/_internal.interfaces.store.IPurchaseable).[getPurchaseCost](../wiki/_internal.interfaces.store.IPurchaseable#getpurchasecost)

#### Defined in

[_internal/classes/store/_base.ts:73](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L73)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Implementation of

[IPurchaseable](../wiki/_internal.interfaces.store.IPurchaseable).[purchase](../wiki/_internal.interfaces.store.IPurchaseable#purchase)

#### Defined in

[_internal/classes/store/_base.ts:85](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L85)

___

### sell

▸ **sell**(`params`): `Promise`<`boolean`\>

Sell an item with params `params`, if possible.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `S` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Implementation of

[ISellable](../wiki/_internal.interfaces.store.ISellable).[sell](../wiki/_internal.interfaces.store.ISellable#sell)

#### Defined in

[_internal/classes/store/_base.ts:122](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L122)

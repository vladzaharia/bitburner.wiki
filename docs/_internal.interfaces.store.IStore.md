# Interface: IStore<P, S\>

[_internal/interfaces/store](../wiki/_internal.interfaces.store).IStore

Represents a class capable of purchasing and selling, with a percentage of available money allocated to it.

**`interface`**

## Type parameters

| Name | Description |
| :------ | :------ |
| `P` | The purchase parameters for implementing classes. |
| `S` | The sell parameters for implementing classes. |

## Implemented by

- [`Store`](../wiki/_internal.classes.store.base.Store)

## Table of contents

### Methods

- [canPurchase](../wiki/_internal.interfaces.store.IStore#canpurchase)
- [getAvailableMoney](../wiki/_internal.interfaces.store.IStore#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.interfaces.store.IStore#getpurchasecost)
- [purchase](../wiki/_internal.interfaces.store.IStore#purchase)
- [sell](../wiki/_internal.interfaces.store.IStore#sell)

## Methods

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

#### Defined in

[_internal/interfaces/store.d.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/store.d.ts#L21)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this store.

#### Returns

`number`

Available money according to specified budget.

#### Defined in

[_internal/interfaces/store.d.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/store.d.ts#L13)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchase with parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Defined in

[_internal/interfaces/store.d.ts:29](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/store.d.ts#L29)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `P` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Defined in

[_internal/interfaces/store.d.ts:37](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/store.d.ts#L37)

___

### sell

▸ **sell**(`params`): `Promise`<`boolean`\>

Sell an item with parameters `params`, if possible.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `S` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Defined in

[_internal/interfaces/store.d.ts:45](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/store.d.ts#L45)

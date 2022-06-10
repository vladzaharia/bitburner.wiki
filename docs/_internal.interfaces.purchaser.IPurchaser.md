# Interface: IPurchaser<T\>

[_internal/interfaces/purchaser](../wiki/_internal.interfaces.purchaser).IPurchaser

Represents a class capable of purchasing, with a percentage of available money allocated to it.

**`interface`**

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The transaction parameters for implementing classes. |

## Implemented by

- [`Purchaser`](../wiki/_internal.classes.purchaser.base.Purchaser)

## Table of contents

### Methods

- [canPurchase](../wiki/_internal.interfaces.purchaser.IPurchaser#canpurchase)
- [getAvailableMoney](../wiki/_internal.interfaces.purchaser.IPurchaser#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.interfaces.purchaser.IPurchaser#getpurchasecost)
- [purchase](../wiki/_internal.interfaces.purchaser.IPurchaser#purchase)

## Methods

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Checks whether the user can purchase based on parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Parameters for this transaction. |

#### Returns

`boolean`

Whether this transaction is possible.

#### Defined in

[_internal/interfaces/purchaser.d.ts:20](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/purchaser.d.ts#L20)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this purchaser.

#### Returns

`number`

Available money according to specified budget.

#### Defined in

[_internal/interfaces/purchaser.d.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/purchaser.d.ts#L12)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchase with parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Defined in

[_internal/interfaces/purchaser.d.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/purchaser.d.ts#L28)

___

### purchase

▸ **purchase**(`params`): `boolean`

Purchase an item with parameters `params` if there is money available.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the transaction was successful.

#### Defined in

[_internal/interfaces/purchaser.d.ts:36](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/interfaces/purchaser.d.ts#L36)

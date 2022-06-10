# Class: Purchaser<T\>

[_internal/classes/purchaser/base](../wiki/_internal.classes.purchaser.base).Purchaser

Abstract class representing an entity capable of purchasing using parameters `params`.

**`abstract`**

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The transaction parameters for implementing classes. |

## Hierarchy

- **`Purchaser`**

  ↳ [`HacknetPurchaser`](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser)

## Implements

- [`IPurchaser`](../wiki/_internal.interfaces.purchaser.IPurchaser)<`T`\>

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.purchaser.base.Purchaser#constructor)

### Properties

- [\_budget](../wiki/_internal.classes.purchaser.base.Purchaser#_budget)
- [\_ns](../wiki/_internal.classes.purchaser.base.Purchaser#_ns)

### Methods

- [\_purchase](../wiki/_internal.classes.purchaser.base.Purchaser#_purchase)
- [canPurchase](../wiki/_internal.classes.purchaser.base.Purchaser#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.purchaser.base.Purchaser#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.purchaser.base.Purchaser#getpurchasecost)
- [purchase](../wiki/_internal.classes.purchaser.base.Purchaser#purchase)

## Constructors

### constructor

• **new Purchaser**<`T`\>(`ns`, `budget`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |
| `budget` | `number` | Budget, as whole number or percentage of max money. |

#### Defined in

[_internal/classes/purchaser/base.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L28)

## Properties

### \_budget

• `Private` `Readonly` **\_budget**: `number`

Budget available to this purchaser.

- If > 1, interpreted as exact budget.
- If < 1, interpreted as percentage of available money.
- Use 0 to disable purchasing.

#### Defined in

[_internal/classes/purchaser/base.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L21)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Defined in

[_internal/classes/purchaser/base.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L12)

## Methods

### \_purchase

▸ `Protected` **_purchase**(`params`): `boolean`

Purchase an item, must be overridden by implementing classes.

**`virtual`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the transaction was successful.

#### Defined in

[_internal/classes/purchaser/base.ts:97](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L97)

___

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

#### Implementation of

[IPurchaser](../wiki/_internal.interfaces.purchaser.IPurchaser).[canPurchase](../wiki/_internal.interfaces.purchaser.IPurchaser#canpurchase)

#### Defined in

[_internal/classes/purchaser/base.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L56)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this purchaser.

#### Returns

`number`

Available money according to `this._budget`.

#### Implementation of

[IPurchaser](../wiki/_internal.interfaces.purchaser.IPurchaser).[getAvailableMoney](../wiki/_internal.interfaces.purchaser.IPurchaser#getavailablemoney)

#### Defined in

[_internal/classes/purchaser/base.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L38)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchase with parameters `params`.

**`virtual`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Implementation of

[IPurchaser](../wiki/_internal.interfaces.purchaser.IPurchaser).[getPurchaseCost](../wiki/_internal.interfaces.purchaser.IPurchaser#getpurchasecost)

#### Defined in

[_internal/classes/purchaser/base.ts:68](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L68)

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

#### Implementation of

[IPurchaser](../wiki/_internal.interfaces.purchaser.IPurchaser).[purchase](../wiki/_internal.interfaces.purchaser.IPurchaser#purchase)

#### Defined in

[_internal/classes/purchaser/base.ts:78](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L78)

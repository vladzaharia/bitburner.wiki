# Class: AugmentationStore

[_internal/classes/store/augmentations](../wiki/_internal.classes.store.augmentations).AugmentationStore

Layer on top of `NS` to simplify augmentation purchasing.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store._base.Store)<`AugmentationPurchaseParams`, ``null``\>

  ↳ **`AugmentationStore`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store.augmentations.AugmentationStore#constructor)

### Properties

- [\_factionManager](../wiki/_internal.classes.store.augmentations.AugmentationStore#_factionmanager)
- [\_ns](../wiki/_internal.classes.store.augmentations.AugmentationStore#_ns)

### Methods

- [\_checkParams](../wiki/_internal.classes.store.augmentations.AugmentationStore#_checkparams)
- [\_hasEnoughRep](../wiki/_internal.classes.store.augmentations.AugmentationStore#_hasenoughrep)
- [\_purchase](../wiki/_internal.classes.store.augmentations.AugmentationStore#_purchase)
- [\_sell](../wiki/_internal.classes.store.augmentations.AugmentationStore#_sell)
- [canPurchase](../wiki/_internal.classes.store.augmentations.AugmentationStore#canpurchase)
- [getAugmentationToPurchase](../wiki/_internal.classes.store.augmentations.AugmentationStore#getaugmentationtopurchase)
- [getAvailableMoney](../wiki/_internal.classes.store.augmentations.AugmentationStore#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.store.augmentations.AugmentationStore#getpurchasecost)
- [purchase](../wiki/_internal.classes.store.augmentations.AugmentationStore#purchase)
- [sell](../wiki/_internal.classes.store.augmentations.AugmentationStore#sell)

## Constructors

### constructor

• **new AugmentationStore**(`ns`)

Creates a new Augmentation store instance which allows for purchasing and upgrading augmentations.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[constructor](../wiki/_internal.classes.store._base.Store#constructor)

#### Defined in

[_internal/classes/store/augmentations.ts:40](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L40)

## Properties

### \_factionManager

• `Private` **\_factionManager**: [`FactionManager`](../wiki/_internal.classes.faction._manager.FactionManager)

Faction manager to help determine what to buy.

#### Defined in

[_internal/classes/store/augmentations.ts:32](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L32)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[_ns](../wiki/_internal.classes.store._base.Store#_ns)

#### Defined in

[_internal/classes/store/_base.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L16)

## Methods

### \_checkParams

▸ `Protected` **_checkParams**(`params`): `boolean`

Verifies that the augmentation is set

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[_checkParams](../wiki/_internal.classes.store._base.Store#_checkparams)

#### Defined in

[_internal/classes/store/augmentations.ts:174](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L174)

___

### \_hasEnoughRep

▸ `Private` **_hasEnoughRep**(`params`): `boolean`

Check if user has enough rep for this augmentation.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Params for this transaction. |

#### Returns

`boolean`

True if user has enough rep, false otherwise.

#### Defined in

[_internal/classes/store/augmentations.ts:186](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L186)

___

### \_purchase

▸ `Protected` **_purchase**(`params`): `Promise`<`boolean`\>

Purchase a new augmentation `params.augmentation` from `params.faction`.

**`override`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[_purchase](../wiki/_internal.classes.store._base.Store#_purchase)

#### Defined in

[_internal/classes/store/augmentations.ts:149](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L149)

___

### \_sell

▸ `Protected` **_sell**(`params`): `Promise`<`boolean`\>

Sell an item with params `params`, must be overridden by implementing classes if supported.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | ``null`` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[_sell](../wiki/_internal.classes.store._base.Store#_sell)

#### Defined in

[_internal/classes/store/_base.ts:138](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L138)

___

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Check if user has enough money and reputation to purchase this augmentation.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Params for this transaction. |

#### Returns

`boolean`

True if user can purchase, false otherwise.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[canPurchase](../wiki/_internal.classes.store._base.Store#canpurchase)

#### Defined in

[_internal/classes/store/augmentations.ts:55](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L55)

___

### getAugmentationToPurchase

▸ **getAugmentationToPurchase**(): ``null`` \| `AugmentationPurchaseParams`

Get the most expensive augmentation to purchase.

#### Returns

``null`` \| `AugmentationPurchaseParams`

Augmentation to purchase, null if none are available.

#### Defined in

[_internal/classes/store/augmentations.ts:78](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L78)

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

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Get cost of purchasing `params.augmentation`.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Parameters for this transaction. |

#### Returns

`number`

Cost of the transaction.

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[getPurchaseCost](../wiki/_internal.classes.store._base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/augmentations.ts:67](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/augmentations.ts#L67)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `AugmentationPurchaseParams` | Parameters for this transaction. |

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
| `params` | ``null`` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[sell](../wiki/_internal.classes.store._base.Store#sell)

#### Defined in

[_internal/classes/store/_base.ts:123](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L123)

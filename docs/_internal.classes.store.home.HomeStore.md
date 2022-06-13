# Class: HomeStore

[_internal/classes/store/home](../wiki/_internal.classes.store.home).HomeStore

Layer on top of `NS` and `Hacknet` to simplify upgrades on "home".

**Note:** Requires access to `singularity` functions, either in BN4 or with SF4.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store.base.Store)<`HomeParams`, ``null``\>

  ↳ **`HomeStore`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store.home.HomeStore#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.store.home.HomeStore#_ns)

### Methods

- [\_checkParams](../wiki/_internal.classes.store.home.HomeStore#_checkparams)
- [\_purchase](../wiki/_internal.classes.store.home.HomeStore#_purchase)
- [\_sell](../wiki/_internal.classes.store.home.HomeStore#_sell)
- [canPurchase](../wiki/_internal.classes.store.home.HomeStore#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.store.home.HomeStore#getavailablemoney)
- [getCheapestUpgrade](../wiki/_internal.classes.store.home.HomeStore#getcheapestupgrade)
- [getPurchaseCost](../wiki/_internal.classes.store.home.HomeStore#getpurchasecost)
- [purchase](../wiki/_internal.classes.store.home.HomeStore#purchase)
- [sell](../wiki/_internal.classes.store.home.HomeStore#sell)

## Constructors

### constructor

• **new HomeStore**(`ns`)

Creates a new Home store which allows for upgrading RAM and purchasing darkweb upgrades.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[constructor](../wiki/_internal.classes.store.base.Store#constructor)

#### Defined in

[_internal/classes/store/home.ts:30](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L30)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[_ns](../wiki/_internal.classes.store.base.Store#_ns)

#### Defined in

[_internal/classes/store/base.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L15)

## Methods

### \_checkParams

▸ `Protected` **_checkParams**(`params`): `boolean`

Verify the purchase parameters, must be overridden by implementing classes.

**`virtual`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | ``null`` \| `HomeParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[_checkParams](../wiki/_internal.classes.store.base.Store#_checkparams)

#### Defined in

[_internal/classes/store/base.ts:163](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L163)

___

### \_purchase

▸ `Protected` **_purchase**(`params`): `Promise`<`boolean`\>

Purchase an upgrade, using `singularity` functions.

**`override`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HomeParams` | The parameters of this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the purchase was successful.

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[_purchase](../wiki/_internal.classes.store.base.Store#_purchase)

#### Defined in

[_internal/classes/store/home.ts:147](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L147)

___

### \_sell

▸ `Protected` **_sell**(`params`): `Promise`<`boolean`\>

Sell an item with params `params`, must be overridden by implementing classes if supported.

**`virtual`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | ``null`` | Parameters for this sale. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[_sell](../wiki/_internal.classes.store.base.Store#_sell)

#### Defined in

[_internal/classes/store/base.ts:137](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L137)

___

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Checks that user can buy "tor" or Darkweb programs.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HomeParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the user can purchase this upgrade.

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[canPurchase](../wiki/_internal.classes.store.base.Store#canpurchase)

#### Defined in

[_internal/classes/store/home.ts:42](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L42)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this store.

#### Returns

`number`

Available money according to `this._budget`.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[getAvailableMoney](../wiki/_internal.classes.store.base.Store#getavailablemoney)

#### Defined in

[_internal/classes/store/base.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L41)

___

### getCheapestUpgrade

▸ **getCheapestUpgrade**(): ``null`` \| `HomeUpgrade`

Gets the cheapest available upgrade.

**Note:** Will not include utility programs (AutoLink.exe, etc).

#### Returns

``null`` \| `HomeUpgrade`

The cheapest upgrade, either "ram", "tor", or a program name. `null` if none is purchaseable.

#### Defined in

[_internal/classes/store/home.ts:111](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L111)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Gets purchase cost of upgrade, either "ram" for home RAM, "tor" for Tor router, or a program name.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HomeParams` | The parameters for this transaction. |

#### Returns

`number`

The cost of this upgrade.

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[getPurchaseCost](../wiki/_internal.classes.store.base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/home.ts:80](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L80)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HomeParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[purchase](../wiki/_internal.classes.store.base.Store#purchase)

#### Defined in

[_internal/classes/store/base.ts:85](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L85)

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

[Store](../wiki/_internal.classes.store.base.Store).[sell](../wiki/_internal.classes.store.base.Store#sell)

#### Defined in

[_internal/classes/store/base.ts:122](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L122)

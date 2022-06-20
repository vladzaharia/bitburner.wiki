# Class: HomeStore

[_internal/classes/store/home](../wiki/_internal.classes.store.home).HomeStore

Layer on top of `NS` and `Hacknet` to simplify upgrades on "home".

**Note:** Requires access to `singularity` functions, either in BN4 or with SF4.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store._base.Store)<`HomeParams`, ``null``\>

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

[Store](../wiki/_internal.classes.store._base.Store).[constructor](../wiki/_internal.classes.store._base.Store#constructor)

#### Defined in

[_internal/classes/store/home.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L31)

## Properties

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

Verify the purchase parameters, must be overridden by implementing classes.

**`virtual`** Must be overridden by implementing classes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | ``null`` \| `HomeParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[_checkParams](../wiki/_internal.classes.store._base.Store#_checkparams)

#### Defined in

[_internal/classes/store/_base.ts:164](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L164)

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

[Store](../wiki/_internal.classes.store._base.Store).[_purchase](../wiki/_internal.classes.store._base.Store#_purchase)

#### Defined in

[_internal/classes/store/home.ts:148](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L148)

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

[Store](../wiki/_internal.classes.store._base.Store).[canPurchase](../wiki/_internal.classes.store._base.Store#canpurchase)

#### Defined in

[_internal/classes/store/home.ts:43](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L43)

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

### getCheapestUpgrade

▸ **getCheapestUpgrade**(): ``null`` \| `HomeUpgrade`

Gets the cheapest available upgrade.

**Note:** Will not include utility programs (AutoLink.exe, etc).

#### Returns

``null`` \| `HomeUpgrade`

The cheapest upgrade, either "ram", "tor", or a program name. `null` if none is purchaseable.

#### Defined in

[_internal/classes/store/home.ts:112](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L112)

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

[Store](../wiki/_internal.classes.store._base.Store).[getPurchaseCost](../wiki/_internal.classes.store._base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/home.ts:81](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/home.ts#L81)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HomeParams` | Parameters for this transaction. |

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

# Class: HacknetPurchaser

[_internal/classes/store/hacknet](../wiki/_internal.classes.store.hacknet).HacknetPurchaser

Layer on top of `NS` and `Hacknet` to simplify node management.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store.base.Store)<`HacknetParams`, ``null``\>

  ↳ **`HacknetPurchaser`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#constructor)

### Properties

- [\_baseNode](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_basenode)
- [\_hacknet](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_hacknet)
- [\_ns](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_ns)
- [\_numNodes](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_numnodes)

### Methods

- [\_checkParams](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_checkparams)
- [\_purchase](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_purchase)
- [\_purchaseNode](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_purchasenode)
- [\_sell](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_sell)
- [\_updateBaseNodeStats](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_updatebasenodestats)
- [\_updateNumNodes](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_updatenumnodes)
- [\_upgradeNodeToBaseline](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#_upgradenodetobaseline)
- [canPurchase](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#getpurchasecost)
- [purchase](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#purchase)
- [purchaseOnAllNodes](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#purchaseonallnodes)
- [sell](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#sell)
- [upgradeAllNodesToBaseline](../wiki/_internal.classes.store.hacknet.HacknetPurchaser#upgradeallnodestobaseline)

## Constructors

### constructor

• **new HacknetPurchaser**(`ns`)

Creates a new Hacknet instance which allows for purchasing and upgrading nodes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[constructor](../wiki/_internal.classes.store.base.Store#constructor)

#### Defined in

[_internal/classes/store/hacknet.ts:41](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L41)

## Properties

### \_baseNode

• `Private` **\_baseNode**: `NodeStats`

Base node (index 0) to use for upgrades.

#### Defined in

[_internal/classes/store/hacknet.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L34)

___

### \_hacknet

• `Private` `Readonly` **\_hacknet**: `Hacknet`

Hacknet object within NS.

#### Defined in

[_internal/classes/store/hacknet.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L28)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[_ns](../wiki/_internal.classes.store.base.Store#_ns)

#### Defined in

[_internal/classes/store/base.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L15)

___

### \_numNodes

• `Private` **\_numNodes**: `number` = `0`

Current number of nodes purchased.

#### Defined in

[_internal/classes/store/hacknet.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L31)

## Methods

### \_checkParams

▸ `Protected` **_checkParams**(`params`): `boolean`

Verifies the Hacknet purchase transaction.

If `upgrade` is set to "node", checks that `index` is unset.
Otherwise, checks if `index` is set.

**`override`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the parameters are valid.

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[_checkParams](../wiki/_internal.classes.store.base.Store#_checkparams)

#### Defined in

[_internal/classes/store/hacknet.ts:255](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L255)

___

### \_purchase

▸ `Protected` **_purchase**(`params`): `Promise`<`boolean`\>

Upgrade `upgrade` stat on `index` node by `levels` amount.

**`override`**

**`async`**

**`throws`** If trying to upgrade "node" or unknown upgrade type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `HacknetParams` |

#### Returns

`Promise`<`boolean`\>

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[_purchase](../wiki/_internal.classes.store.base.Store#_purchase)

#### Defined in

[_internal/classes/store/hacknet.ts:110](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L110)

___

### \_purchaseNode

▸ `Private` **_purchaseNode**(): `boolean`

Purchase a new node.

#### Returns

`boolean`

#### Defined in

[_internal/classes/store/hacknet.ts:196](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L196)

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

### \_updateBaseNodeStats

▸ `Private` **_updateBaseNodeStats**(): `NodeStats`

Update the base node stats.

#### Returns

`NodeStats`

The statistics of the base node.

#### Defined in

[_internal/classes/store/hacknet.ts:282](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L282)

___

### \_updateNumNodes

▸ `Private` **_updateNumNodes**(): `number`

Update the number of nodes purchased.

#### Returns

`number`

The number of nodes purchased.

#### Defined in

[_internal/classes/store/hacknet.ts:273](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L273)

___

### \_upgradeNodeToBaseline

▸ `Private` **_upgradeNodeToBaseline**(`index`): `Promise`<`boolean`\>

Upgrade node `index` to base node stats.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index of the node to upgrade. |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[_internal/classes/store/hacknet.ts:213](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L213)

___

### canPurchase

▸ **canPurchase**(`params`): `boolean`

Checks whether the user can purchase based on parameters `params`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether this transaction is possible.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[canPurchase](../wiki/_internal.classes.store.base.Store#canpurchase)

#### Defined in

[_internal/classes/store/base.ts:59](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L59)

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

### getPurchaseCost

▸ **getPurchaseCost**(`params`, `useNodes?`): `number`

Gets the price of a hacknet upgrade, multiplied by number of nodes.

**`override`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | `undefined` |
| `useNodes` | `boolean` | `false` |

#### Returns

`number`

The price of the upgrade.

#### Overrides

[Store](../wiki/_internal.classes.store.base.Store).[getPurchaseCost](../wiki/_internal.classes.store.base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/hacknet.ts:68](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L68)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`**

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store.base.Store).[purchase](../wiki/_internal.classes.store.base.Store#purchase)

#### Defined in

[_internal/classes/store/base.ts:85](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/base.ts#L85)

___

### purchaseOnAllNodes

▸ **purchaseOnAllNodes**(`params`): `Promise`<`boolean`\>

Upgrade `upgrade` stat on all nodes by `levels` amount.

**`async`**

**`throws`** If trying to upgrade "node".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for purchasing. |

#### Returns

`Promise`<`boolean`\>

Whether the upgrades were successful.

#### Defined in

[_internal/classes/store/hacknet.ts:153](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L153)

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

___

### upgradeAllNodesToBaseline

▸ **upgradeAllNodesToBaseline**(): `Promise`<`boolean`\>

Upgrade all nodes to base node stats, if needed.

**`async`**

#### Returns

`Promise`<`boolean`\>

#### Defined in

[_internal/classes/store/hacknet.ts:178](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L178)

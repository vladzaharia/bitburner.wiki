# Class: HacknetPurchaser

[_internal/classes/purchaser/hacknet](../wiki/_internal.classes.purchaser.hacknet).HacknetPurchaser

Layer on top of `NS` and `Hacknet` to simplify node management.

## Hierarchy

- [`Purchaser`](../wiki/_internal.classes.purchaser.base.Purchaser)<`HacknetParams`\>

  ↳ **`HacknetPurchaser`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#constructor)

### Properties

- [\_baseNode](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_basenode)
- [\_hacknet](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_hacknet)
- [\_ns](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_ns)
- [\_numNodes](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_numnodes)

### Methods

- [\_purchase](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_purchase)
- [\_purchaseNode](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_purchasenode)
- [\_setBaseNodeStats](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_setbasenodestats)
- [\_setNumNodes](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_setnumnodes)
- [\_upgradeNodeToBaseline](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#_upgradenodetobaseline)
- [canPurchase](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#getpurchasecost)
- [purchase](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#purchase)
- [purchaseOnAllNodes](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#purchaseonallnodes)
- [upgradeAllNodesToBaseline](../wiki/_internal.classes.purchaser.hacknet.HacknetPurchaser#upgradeallnodestobaseline)

## Constructors

### constructor

• **new HacknetPurchaser**(`ns`)

Creates a new Hacknet instance which allows for purchasing and upgrading nodes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[constructor](../wiki/_internal.classes.purchaser.base.Purchaser#constructor)

#### Defined in

[_internal/classes/purchaser/hacknet.ts:39](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L39)

## Properties

### \_baseNode

• `Private` **\_baseNode**: `NodeStats`

Base node (index 0) to use for upgrades.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:32](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L32)

___

### \_hacknet

• `Private` `Readonly` **\_hacknet**: `Hacknet`

Hacknet object within NS.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:26](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L26)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[_ns](../wiki/_internal.classes.purchaser.base.Purchaser#_ns)

#### Defined in

[_internal/classes/purchaser/base.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L12)

___

### \_numNodes

• `Private` **\_numNodes**: `number` = `0`

Current number of nodes purchased.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:29](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L29)

## Methods

### \_purchase

▸ `Protected` **_purchase**(`params`): `boolean`

Upgrade `upgrade` stat on `index` node by `levels` amount.

**`override`**

**`throws`** If trying to upgrade "node" or unknown upgrade type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `HacknetParams` |

#### Returns

`boolean`

#### Overrides

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[_purchase](../wiki/_internal.classes.purchaser.base.Purchaser#_purchase)

#### Defined in

[_internal/classes/purchaser/hacknet.ts:101](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L101)

___

### \_purchaseNode

▸ `Private` **_purchaseNode**(): `boolean`

Purchase a new node.

#### Returns

`boolean`

#### Defined in

[_internal/classes/purchaser/hacknet.ts:183](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L183)

___

### \_setBaseNodeStats

▸ `Private` **_setBaseNodeStats**(): `NodeStats`

Update the base node stats.

#### Returns

`NodeStats`

The statistics of the base node.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:241](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L241)

___

### \_setNumNodes

▸ `Private` **_setNumNodes**(): `number`

Update the number of nodes purchased.

#### Returns

`number`

The number of nodes purchased.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:232](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L232)

___

### \_upgradeNodeToBaseline

▸ `Private` **_upgradeNodeToBaseline**(`index`): `boolean`

Upgrade node `index` to base node stats.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index of the node to upgrade. |

#### Returns

`boolean`

#### Defined in

[_internal/classes/purchaser/hacknet.ts:199](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L199)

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

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[canPurchase](../wiki/_internal.classes.purchaser.base.Purchaser#canpurchase)

#### Defined in

[_internal/classes/purchaser/base.ts:56](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L56)

___

### getAvailableMoney

▸ **getAvailableMoney**(): `number`

Gets the amount of money available to this purchaser.

#### Returns

`number`

Available money according to `this._budget`.

#### Inherited from

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[getAvailableMoney](../wiki/_internal.classes.purchaser.base.Purchaser#getavailablemoney)

#### Defined in

[_internal/classes/purchaser/base.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L38)

___

### getPurchaseCost

▸ **getPurchaseCost**(`params`): `number`

Gets the price of a hacknet upgrade, multiplied by number of nodes.

**`override`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `HacknetParams` |

#### Returns

`number`

The price of the upgrade.

#### Overrides

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[getPurchaseCost](../wiki/_internal.classes.purchaser.base.Purchaser#getpurchasecost)

#### Defined in

[_internal/classes/purchaser/hacknet.ts:66](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L66)

___

### purchase

▸ **purchase**(`params`): `boolean`

Purchase an item with parameters `params` if there is money available.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for this transaction. |

#### Returns

`boolean`

Whether the transaction was successful.

#### Inherited from

[Purchaser](../wiki/_internal.classes.purchaser.base.Purchaser).[purchase](../wiki/_internal.classes.purchaser.base.Purchaser#purchase)

#### Defined in

[_internal/classes/purchaser/base.ts:78](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/base.ts#L78)

___

### purchaseOnAllNodes

▸ **purchaseOnAllNodes**(`params`): `boolean`

Upgrade `upgrade` stat on all nodes by `levels` amount.

**`throws`** If trying to upgrade "node".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for purchasing. |

#### Returns

`boolean`

Whether the upgrades were successful.

#### Defined in

[_internal/classes/purchaser/hacknet.ts:141](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L141)

___

### upgradeAllNodesToBaseline

▸ **upgradeAllNodesToBaseline**(): `Promise`<`boolean`\>

Upgrade all nodes to base node stats, if needed.

#### Returns

`Promise`<`boolean`\>

#### Defined in

[_internal/classes/purchaser/hacknet.ts:165](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/purchaser/hacknet.ts#L165)

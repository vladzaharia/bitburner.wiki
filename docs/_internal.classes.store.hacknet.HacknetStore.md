# Class: HacknetStore

[_internal/classes/store/hacknet](../wiki/_internal.classes.store.hacknet).HacknetStore

Layer on top of `NS` and `Hacknet` to simplify node management.

## Hierarchy

- [`Store`](../wiki/_internal.classes.store._base.Store)<`HacknetParams`, ``null``\>

  ↳ **`HacknetStore`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.store.hacknet.HacknetStore#constructor)

### Properties

- [\_baseNode](../wiki/_internal.classes.store.hacknet.HacknetStore#_basenode)
- [\_hacknet](../wiki/_internal.classes.store.hacknet.HacknetStore#_hacknet)
- [\_ns](../wiki/_internal.classes.store.hacknet.HacknetStore#_ns)
- [\_numNodes](../wiki/_internal.classes.store.hacknet.HacknetStore#_numnodes)

### Methods

- [\_checkParams](../wiki/_internal.classes.store.hacknet.HacknetStore#_checkparams)
- [\_purchase](../wiki/_internal.classes.store.hacknet.HacknetStore#_purchase)
- [\_purchaseNode](../wiki/_internal.classes.store.hacknet.HacknetStore#_purchasenode)
- [\_sell](../wiki/_internal.classes.store.hacknet.HacknetStore#_sell)
- [\_updateBaseNodeStats](../wiki/_internal.classes.store.hacknet.HacknetStore#_updatebasenodestats)
- [\_updateNumNodes](../wiki/_internal.classes.store.hacknet.HacknetStore#_updatenumnodes)
- [\_upgradeNodeToBaseline](../wiki/_internal.classes.store.hacknet.HacknetStore#_upgradenodetobaseline)
- [canPurchase](../wiki/_internal.classes.store.hacknet.HacknetStore#canpurchase)
- [getAvailableMoney](../wiki/_internal.classes.store.hacknet.HacknetStore#getavailablemoney)
- [getPurchaseCost](../wiki/_internal.classes.store.hacknet.HacknetStore#getpurchasecost)
- [purchase](../wiki/_internal.classes.store.hacknet.HacknetStore#purchase)
- [purchaseOnAllNodes](../wiki/_internal.classes.store.hacknet.HacknetStore#purchaseonallnodes)
- [sell](../wiki/_internal.classes.store.hacknet.HacknetStore#sell)
- [upgradeAllNodesToBaseline](../wiki/_internal.classes.store.hacknet.HacknetStore#upgradeallnodestobaseline)

## Constructors

### constructor

• **new HacknetStore**(`ns`)

Creates a new Hacknet instance which allows for purchasing and upgrading nodes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ns` | `NS` | The Netscript object. |

#### Overrides

[Store](../wiki/_internal.classes.store._base.Store).[constructor](../wiki/_internal.classes.store._base.Store#constructor)

#### Defined in

[_internal/classes/store/hacknet.ts:43](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L43)

## Properties

### \_baseNode

• `Private` **\_baseNode**: `NodeStats`

Base node (index 0) to use for upgrades.

#### Defined in

[_internal/classes/store/hacknet.ts:35](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L35)

___

### \_hacknet

• `Private` `Readonly` **\_hacknet**: `Hacknet`

Hacknet object within NS.

#### Defined in

[_internal/classes/store/hacknet.ts:29](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L29)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[_ns](../wiki/_internal.classes.store._base.Store#_ns)

#### Defined in

[_internal/classes/store/_base.ts:16](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L16)

___

### \_numNodes

• `Private` **\_numNodes**: `number` = `0`

Current number of nodes purchased.

#### Defined in

[_internal/classes/store/hacknet.ts:32](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L32)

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

[Store](../wiki/_internal.classes.store._base.Store).[_checkParams](../wiki/_internal.classes.store._base.Store#_checkparams)

#### Defined in

[_internal/classes/store/hacknet.ts:258](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L258)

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

[Store](../wiki/_internal.classes.store._base.Store).[_purchase](../wiki/_internal.classes.store._base.Store#_purchase)

#### Defined in

[_internal/classes/store/hacknet.ts:112](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L112)

___

### \_purchaseNode

▸ `Private` **_purchaseNode**(): `boolean`

Purchase a new node.

#### Returns

`boolean`

#### Defined in

[_internal/classes/store/hacknet.ts:199](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L199)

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

### \_updateBaseNodeStats

▸ `Private` **_updateBaseNodeStats**(): `NodeStats`

Update the base node stats.

#### Returns

`NodeStats`

The statistics of the base node.

#### Defined in

[_internal/classes/store/hacknet.ts:285](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L285)

___

### \_updateNumNodes

▸ `Private` **_updateNumNodes**(): `number`

Update the number of nodes purchased.

#### Returns

`number`

The number of nodes purchased.

#### Defined in

[_internal/classes/store/hacknet.ts:276](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L276)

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

[_internal/classes/store/hacknet.ts:216](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L216)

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

[Store](../wiki/_internal.classes.store._base.Store).[getPurchaseCost](../wiki/_internal.classes.store._base.Store#getpurchasecost)

#### Defined in

[_internal/classes/store/hacknet.ts:70](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L70)

___

### purchase

▸ **purchase**(`params`): `Promise`<`boolean`\>

Purchase an item with parameters `params` if there is money available.

**`virtual`** Must be overridden by implementing classes.

**`async`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `HacknetParams` | Parameters for this transaction. |

#### Returns

`Promise`<`boolean`\>

Whether the transaction was successful.

#### Inherited from

[Store](../wiki/_internal.classes.store._base.Store).[purchase](../wiki/_internal.classes.store._base.Store#purchase)

#### Defined in

[_internal/classes/store/_base.ts:86](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/_base.ts#L86)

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

[_internal/classes/store/hacknet.ts:156](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L156)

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

___

### upgradeAllNodesToBaseline

▸ **upgradeAllNodesToBaseline**(): `Promise`<`boolean`\>

Upgrade all nodes to base node stats, if needed.

**`async`**

#### Returns

`Promise`<`boolean`\>

#### Defined in

[_internal/classes/store/hacknet.ts:181](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/store/hacknet.ts#L181)

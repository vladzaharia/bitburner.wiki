# Class: TemplateFocusable

[_internal/classes/focus/_tmpl](../wiki/_internal.classes.focus._tmpl).TemplateFocusable

Focusable managing <>.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`TemplateFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#constructor)

### Properties

- [\_ns](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#_ns)
- [name](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#name)

### Methods

- [\_focus](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus._tmpl.TemplateFocusable#shouldruninbackground)

## Constructors

### constructor

• **new TemplateFocusable**(`ns`, `priority?`)

Creates a focuser that manages <>.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `Infinity` | Priority this focuser should run at, defaults to `<>`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/_tmpl.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L18)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L21)

___

### name

• **name**: `string`

The name of the focusable.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:18](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L18)

## Methods

### \_focus

▸ `Protected` **_focus**(): `boolean`

Execute focus using `ns.singularity`, must be implemented by subclass.

#### Returns

`boolean`

Whether the focus action was successful.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/_tmpl.ts:30](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L30)

___

### canFocus

▸ **canFocus**(): `boolean`

#### Returns

`boolean`

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/_tmpl.ts:26](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L26)

___

### focus

▸ **focus**(): `number`

Executes a focus action, returning a predefined sleep time.

#### Returns

`number`

`_sleepTime` if successful, -1 otherwise.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[focus](../wiki/_internal.classes.focus._base.BaseFocusable#focus)

#### Defined in

[_internal/classes/focus/_base.ts:76](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L76)

___

### getCheckInterval

▸ **getCheckInterval**(): `number`

Gets how often to check for task completion, defaults to `this._checkInterval`.

#### Returns

`number`

How often to check for task completion.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getCheckInterval](../wiki/_internal.classes.focus._base.BaseFocusable#getcheckinterval)

#### Defined in

[_internal/classes/focus/_base.ts:118](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L118)

___

### getDetailText

▸ **getDetailText**(): `string`

Returns value from preset field.

#### Returns

`string`

Value of `this._detailField` if set, "" otherwise

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getDetailText](../wiki/_internal.classes.focus._base.BaseFocusable#getdetailtext)

#### Defined in

[_internal/classes/focus/_base.ts:137](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L137)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Get time needed for task, defaults to `this._sleepTime`.

#### Returns

`number`

The time to sleep before running the manager again.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_tmpl.ts:38](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L38)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_tmpl.ts:22](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L22)

___

### shouldContinueRunning

▸ **shouldContinueRunning**(): `boolean`

Checks if the player is still working.

**`virtual`** Can be overridden, but run `super.shouldContinueRunning` if you do.

#### Returns

`boolean`

True if user is still working, false otherwise.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldContinueRunning](../wiki/_internal.classes.focus._base.BaseFocusable#shouldcontinuerunning)

#### Defined in

[_internal/classes/focus/_base.ts:128](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L128)

___

### shouldRunInBackground

▸ **shouldRunInBackground**(): `boolean`

Checks if the action should run in the background, defaults to if priority is > 50.

#### Returns

`boolean`

True if this can run in the background, False if it needs to be in the foreground.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_tmpl.ts:34](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_tmpl.ts#L34)

# Class: ProgramFocusable

[_internal/classes/focus/programs](../wiki/_internal.classes.focus.programs).ProgramFocusable

Focusable managing the creation of new programs.

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`ProgramFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.programs.ProgramFocusable#constructor)

### Properties

- [\_currentProgram](../wiki/_internal.classes.focus.programs.ProgramFocusable#_currentprogram)
- [\_focusTime](../wiki/_internal.classes.focus.programs.ProgramFocusable#_focustime)
- [\_ns](../wiki/_internal.classes.focus.programs.ProgramFocusable#_ns)
- [name](../wiki/_internal.classes.focus.programs.ProgramFocusable#name)

### Methods

- [\_canCreate](../wiki/_internal.classes.focus.programs.ProgramFocusable#_cancreate)
- [\_focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus.programs.ProgramFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#focus)
- [getCheckInterval](../wiki/_internal.classes.focus.programs.ProgramFocusable#getcheckinterval)
- [getDetailText](../wiki/_internal.classes.focus.programs.ProgramFocusable#getdetailtext)
- [getFocusTime](../wiki/_internal.classes.focus.programs.ProgramFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.programs.ProgramFocusable#getpriority)
- [shouldContinueRunning](../wiki/_internal.classes.focus.programs.ProgramFocusable#shouldcontinuerunning)
- [shouldRunInBackground](../wiki/_internal.classes.focus.programs.ProgramFocusable#shouldruninbackground)

## Constructors

### constructor

• **new ProgramFocusable**(`ns`, `priority?`)

Creates a focuser that manages program creation.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `priority` | `number` | `LOW_PRIORITY` | Priority this focuser should run at, defaults to `1`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/programs.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L33)

## Properties

### \_currentProgram

• `Private` **\_currentProgram**: `undefined` \| [`Programs`](../wiki/_internal.types.programs#programs)

Current program being worked on.

#### Defined in

[_internal/classes/focus/programs.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L24)

___

### \_focusTime

• `Private` **\_focusTime**: `undefined` \| `number`

Internal focus store.

#### Defined in

[_internal/classes/focus/programs.ts:21](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L21)

___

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

### \_canCreate

▸ `Private` **_canCreate**(`program`): `boolean`

Check if a program can be created. Returns `true` if:

- Program doesn't exist on disk
- Program's hacking level is below our current level
- If port opener, can't currently be bought on the darkweb

#### Parameters

| Name | Type |
| :------ | :------ |
| `program` | [`IProgram`](../wiki/_internal.interfaces.program.IProgram) |

#### Returns

`boolean`

Whether the program exists on disk.

#### Defined in

[_internal/classes/focus/programs.ts:113](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L113)

___

### \_focus

▸ `Protected` **_focus**(): `boolean`

Create first available program.

#### Returns

`boolean`

Time to sleep if a program was executed, false otherwise.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_focus](../wiki/_internal.classes.focus._base.BaseFocusable#_focus)

#### Defined in

[_internal/classes/focus/programs.ts:69](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L69)

___

### canFocus

▸ **canFocus**(): `boolean`

Checks whether any program is creatable.

#### Returns

`boolean`

Whether we can currently create any program.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[canFocus](../wiki/_internal.classes.focus._base.BaseFocusable#canfocus)

#### Defined in

[_internal/classes/focus/programs.ts:60](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L60)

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

Get time to focus, if set by program.

#### Returns

`number`

Time to focus, set by program or default.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/programs.ts:100](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L100)

___

### getPriority

▸ **getPriority**(): `number`

Returns default priority if openers can be created, `Infinity` otherwise.

#### Returns

`number`

The priority of the action.

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

#### Defined in

[_internal/classes/focus/programs.ts:49](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L49)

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

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[shouldRunInBackground](../wiki/_internal.classes.focus._base.BaseFocusable#shouldruninbackground)

#### Defined in

[_internal/classes/focus/_base.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L95)

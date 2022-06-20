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

- [\_focusTime](../wiki/_internal.classes.focus.programs.ProgramFocusable#_focustime)
- [\_ns](../wiki/_internal.classes.focus.programs.ProgramFocusable#_ns)
- [name](../wiki/_internal.classes.focus.programs.ProgramFocusable#name)

### Methods

- [\_canCreate](../wiki/_internal.classes.focus.programs.ProgramFocusable#_cancreate)
- [\_focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus.programs.ProgramFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#focus)
- [getFocusTime](../wiki/_internal.classes.focus.programs.ProgramFocusable#getfocustime)
- [getPriority](../wiki/_internal.classes.focus.programs.ProgramFocusable#getpriority)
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

[_internal/classes/focus/programs.ts:24](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L24)

## Properties

### \_focusTime

• `Private` **\_focusTime**: `undefined` \| `number`

Internal focus store.

#### Defined in

[_internal/classes/focus/programs.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L15)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:17](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L17)

___

### name

• **name**: `string`

The name of the focusable.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:14](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L14)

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

[_internal/classes/focus/programs.ts:95](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L95)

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

[_internal/classes/focus/programs.ts:53](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L53)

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

[_internal/classes/focus/programs.ts:44](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L44)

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

[_internal/classes/focus/_base.ts:62](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L62)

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

[_internal/classes/focus/programs.ts:82](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L82)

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

[_internal/classes/focus/programs.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L33)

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

[_internal/classes/focus/_base.ts:81](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L81)

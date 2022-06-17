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
| `priority` | `number` | `1` | Priority this focuser should run at, defaults to `1`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/programs.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L19)

## Properties

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:15](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L15)

___

### name

• **name**: `string`

The name of the focusable.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[name](../wiki/_internal.classes.focus._base.BaseFocusable#name)

#### Defined in

[_internal/classes/focus/_base.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L12)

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

[_internal/classes/focus/programs.ts:79](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L79)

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

[_internal/classes/focus/programs.ts:48](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L48)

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

[_internal/classes/focus/programs.ts:39](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L39)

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

[_internal/classes/focus/_base.ts:60](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L60)

___

### getFocusTime

▸ **getFocusTime**(): `number`

Get time needed for task, defaults to `this._sleepTime`.

#### Returns

`number`

The time to sleep before running the manager again.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getFocusTime](../wiki/_internal.classes.focus._base.BaseFocusable#getfocustime)

#### Defined in

[_internal/classes/focus/_base.ts:88](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L88)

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

[_internal/classes/focus/programs.ts:28](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L28)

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

[_internal/classes/focus/_base.ts:79](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L79)

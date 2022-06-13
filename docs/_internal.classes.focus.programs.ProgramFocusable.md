# Class: ProgramFocusable

[_internal/classes/focus/programs](../wiki/_internal.classes.focus.programs).ProgramFocusable

## Hierarchy

- [`BaseFocusable`](../wiki/_internal.classes.focus._base.BaseFocusable)

  ↳ **`ProgramFocusable`**

## Table of contents

### Constructors

- [constructor](../wiki/_internal.classes.focus.programs.ProgramFocusable#constructor)

### Properties

- [\_includeNonOpeners](../wiki/_internal.classes.focus.programs.ProgramFocusable#_includenonopeners)
- [\_ns](../wiki/_internal.classes.focus.programs.ProgramFocusable#_ns)

### Methods

- [\_canCreate](../wiki/_internal.classes.focus.programs.ProgramFocusable#_cancreate)
- [\_focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#_focus)
- [canFocus](../wiki/_internal.classes.focus.programs.ProgramFocusable#canfocus)
- [focus](../wiki/_internal.classes.focus.programs.ProgramFocusable#focus)
- [getPriority](../wiki/_internal.classes.focus.programs.ProgramFocusable#getpriority)

## Constructors

### constructor

• **new ProgramFocusable**(`ns`, `includeNonOpeners?`, `priority?`)

Creates a focuser that manages program creation.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ns` | `NS` | `undefined` | The Netscript object. |
| `includeNonOpeners` | `boolean` | `false` | Whether non-opener scripts should be created, defaults to `false`. |
| `priority` | `number` | `1` | Priority this focuser should run at, defaults to `1`. |

#### Overrides

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[constructor](../wiki/_internal.classes.focus._base.BaseFocusable#constructor)

#### Defined in

[_internal/classes/focus/programs.ts:23](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L23)

## Properties

### \_includeNonOpeners

• `Private` **\_includeNonOpeners**: `boolean`

Whether non-opener scripts should be created, defaults to `false`.

#### Defined in

[_internal/classes/focus/programs.ts:13](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L13)

___

### \_ns

• `Protected` **\_ns**: `NS`

The Netscript object.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[_ns](../wiki/_internal.classes.focus._base.BaseFocusable#_ns)

#### Defined in

[_internal/classes/focus/_base.ts:10](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L10)

## Methods

### \_canCreate

▸ `Private` **_canCreate**(`program`): `boolean`

Check if a program can be created. Returns `true` if:

- Program doesn't exist on disk
- Program is a port opener
- Program's hacking level is below our current level
- Program can't currently be bought on the darkweb

#### Parameters

| Name | Type |
| :------ | :------ |
| `program` | [`IProgram`](../wiki/_internal.interfaces.program.IProgram) |

#### Returns

`boolean`

Whether the program exists on disk.

#### Defined in

[_internal/classes/focus/programs.ts:62](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L62)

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

[_internal/classes/focus/programs.ts:42](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L42)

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

[_internal/classes/focus/programs.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/programs.ts#L33)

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

[_internal/classes/focus/_base.ts:47](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L47)

___

### getPriority

▸ **getPriority**(): `number`

Gets the current priority of the focusable action.

#### Returns

`number`

Current priority, with 0 being the highest.

#### Inherited from

[BaseFocusable](../wiki/_internal.classes.focus._base.BaseFocusable).[getPriority](../wiki/_internal.classes.focus._base.BaseFocusable#getpriority)

#### Defined in

[_internal/classes/focus/_base.ts:31](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/classes/focus/_base.ts#L31)

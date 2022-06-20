# Module: \_internal/constants/scripts

## Table of contents

### Variables

- [ADVANCED\_RUNNERS](../wiki/_internal.constants.scripts#advanced_runners)
- [DEFAULT\_WEIGHTS](../wiki/_internal.constants.scripts#default_weights)
- [GROW\_SCRIPT](../wiki/_internal.constants.scripts#grow_script)
- [HACK\_SCRIPT](../wiki/_internal.constants.scripts#hack_script)
- [RUNNERS](../wiki/_internal.constants.scripts#runners)
- [WEAKEN\_SCRIPT](../wiki/_internal.constants.scripts#weaken_script)
- [WORKER\_SCRIPTS](../wiki/_internal.constants.scripts#worker_scripts)

## Variables

### ADVANCED\_RUNNERS

• `Const` **ADVANCED\_RUNNERS**: [`RunnerScripts`](../wiki/_internal.types.scripts#runnerscripts)[]

Advanced runners to execute, if possible.

#### Defined in

[_internal/constants/scripts.ts:33](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L33)

___

### DEFAULT\_WEIGHTS

• `Const` **DEFAULT\_WEIGHTS**: `Object` = `{}`

Default worker script weights.

#### Index signature

▪ [key: `string`]: `number`

#### Defined in

[_internal/constants/scripts.ts:19](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L19)

___

### GROW\_SCRIPT

• `Const` **GROW\_SCRIPT**: [`WorkerScripts`](../wiki/_internal.types.scripts#workerscripts) = `"/_workers/grow.js"`

Path to grow script to execute on hosts.

#### Defined in

[_internal/constants/scripts.ts:9](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L9)

___

### HACK\_SCRIPT

• `Const` **HACK\_SCRIPT**: [`WorkerScripts`](../wiki/_internal.types.scripts#workerscripts) = `"/_workers/hack.js"`

#### Defined in

[_internal/constants/scripts.ts:3](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L3)

___

### RUNNERS

• `Const` **RUNNERS**: [`RunnerScripts`](../wiki/_internal.types.scripts#runnerscripts)[]

All runners to execute.

#### Defined in

[_internal/constants/scripts.ts:25](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L25)

___

### WEAKEN\_SCRIPT

• `Const` **WEAKEN\_SCRIPT**: [`WorkerScripts`](../wiki/_internal.types.scripts#workerscripts) = `"/_workers/weaken.js"`

Path to weaken script to execute on hosts.

#### Defined in

[_internal/constants/scripts.ts:6](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L6)

___

### WORKER\_SCRIPTS

• `Const` **WORKER\_SCRIPTS**: [`WorkerScripts`](../wiki/_internal.types.scripts#workerscripts)[]

All worker scripts.

#### Defined in

[_internal/constants/scripts.ts:12](https://github.com/vladzaharia/bitburner/blob/main/src/_internal/constants/scripts.ts#L12)

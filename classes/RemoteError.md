[node-simple-ipc](../README.md) / RemoteError

# Class: RemoteError

## Hierarchy

- `Error`

  ↳ **`RemoteError`**

## Table of contents

### Constructors

- [constructor](RemoteError.md#constructor)

### Properties

- [message](RemoteError.md#message)
- [name](RemoteError.md#name)
- [remoteError](RemoteError.md#remoteerror)
- [stack](RemoteError.md#stack)
- [prepareStackTrace](RemoteError.md#preparestacktrace)
- [stackTraceLimit](RemoteError.md#stacktracelimit)

### Methods

- [captureStackTrace](RemoteError.md#capturestacktrace)

## Constructors

### constructor

• **new RemoteError**(`message?`, `remoteError`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `message` | `string` | `'Remote error.'` |
| `remoteError` | [`SerializedError`](../interfaces/SerializedError.md) | `undefined` |

#### Overrides

Error.constructor

#### Defined in

[src/errors/remote-error.ts:6](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/errors/remote-error.ts#L6)

## Properties

### message

• **message**: `string`

#### Inherited from

Error.message

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1023

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1022

___

### remoteError

• **remoteError**: [`SerializedError`](../interfaces/SerializedError.md)

#### Defined in

[src/errors/remote-error.ts:4](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/errors/remote-error.ts#L4)

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1024

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

**`see`** https://v8.dev/docs/stack-trace-api#customizing-stack-traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/@types/node/globals.d.ts:13

## Methods

### captureStackTrace

▸ `Static` **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:4

# node-simple-ipc

## Table of contents

### References

- [default](../wiki/Home#default)

### Enumerations

- [IpcDataType](../wiki/IpcDataType)

### Classes

- [NodeSimpleIpc](../wiki/NodeSimpleIpc)
- [RemoteError](../wiki/RemoteError)
- [TimeoutError](../wiki/TimeoutError)

### Interfaces

- [IpcActOptions](../wiki/IpcActOptions)
- [IpcEvent](../wiki/IpcEvent)
- [IpcInput](../wiki/IpcInput)
- [IpcOutput](../wiki/IpcOutput)
- [IpcProcess](../wiki/IpcProcess)
- [NodeSimpleIpcOptions](../wiki/NodeSimpleIpcOptions)
- [SerializedError](../wiki/SerializedError)

### Type aliases

- [EventHandler](../wiki/Home#eventhandler)
- [IpcHandler](../wiki/Home#ipchandler)
- [RemoveHandler](../wiki/Home#removehandler)

### Functions

- [assertValidIpcHandler](../wiki/Home#assertvalidipchandler)
- [assertValidIpcName](../wiki/Home#assertvalidipcname)
- [isIpcEvent](../wiki/Home#isipcevent)
- [isIpcInput](../wiki/Home#isipcinput)
- [isIpcOutput](../wiki/Home#isipcoutput)
- [serializeError](../wiki/Home#serializeerror)
- [uniqueId](../wiki/Home#uniqueid)

## References

### default

Renames and re-exports [NodeSimpleIpc](../wiki/NodeSimpleIpc)

## Type aliases

### EventHandler

Ƭ **EventHandler**<`T`\>: (`data`: `T`) => `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Type declaration

▸ (`data`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `T` |

##### Returns

`void`

#### Defined in

[src/types/node-simple-ipc.ts:20](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/types/node-simple-ipc.ts#L20)

___

### IpcHandler

Ƭ **IpcHandler**<`I`, `O`\>: (`i`: `I`) => `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `unknown` |
| `O` | `unknown` |

#### Type declaration

▸ (`i`): `O`

##### Parameters

| Name | Type |
| :------ | :------ |
| `i` | `I` |

##### Returns

`O`

#### Defined in

[src/types/node-simple-ipc.ts:18](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/types/node-simple-ipc.ts#L18)

___

### RemoveHandler

Ƭ **RemoveHandler**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

[src/types/node-simple-ipc.ts:22](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/types/node-simple-ipc.ts#L22)

## Functions

### assertValidIpcHandler

▸ **assertValidIpcHandler**(`handlerFn`): handlerFn is IpcHandler<unknown, unknown\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `handlerFn` | `unknown` |

#### Returns

handlerFn is IpcHandler<unknown, unknown\>

#### Defined in

[src/utils/validation.ts:17](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/validation.ts#L17)

___

### assertValidIpcName

▸ **assertValidIpcName**(`name`): name is string

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `unknown` |

#### Returns

name is string

#### Defined in

[src/utils/validation.ts:9](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/validation.ts#L9)

___

### isIpcEvent

▸ **isIpcEvent**(`data`): data is IpcEvent<unknown\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |

#### Returns

data is IpcEvent<unknown\>

#### Defined in

[src/utils/validation.ts:57](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/validation.ts#L57)

___

### isIpcInput

▸ **isIpcInput**(`data`): data is IpcInput<unknown\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |

#### Returns

data is IpcInput<unknown\>

#### Defined in

[src/utils/validation.ts:27](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/validation.ts#L27)

___

### isIpcOutput

▸ **isIpcOutput**(`data`): data is IpcOutput<unknown\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |

#### Returns

data is IpcOutput<unknown\>

#### Defined in

[src/utils/validation.ts:42](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/validation.ts#L42)

___

### serializeError

▸ **serializeError**(`err`): [`SerializedError`](../wiki/SerializedError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `unknown` |

#### Returns

[`SerializedError`](../wiki/SerializedError)

#### Defined in

[src/utils/serialize-error.ts:3](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/serialize-error.ts#L3)

___

### uniqueId

▸ **uniqueId**(): `string`

Returns a unique id.

#### Returns

`string`

Next unique id.

#### Defined in

[src/utils/unique-id.ts:8](https://github.com/OsoianMarcel/node-simple-ipc/blob/b47b13c/src/utils/unique-id.ts#L8)

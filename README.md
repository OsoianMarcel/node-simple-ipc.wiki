node-simple-ipc

# node-simple-ipc

## Table of contents

### References

- [default](README.md#default)

### Enumerations

- [IpcDataType](enums/IpcDataType.md)

### Classes

- [NodeSimpleIpc](classes/NodeSimpleIpc.md)
- [NotFoundError](classes/NotFoundError.md)
- [RemoteError](classes/RemoteError.md)
- [TimeoutError](classes/TimeoutError.md)

### Interfaces

- [IpcActOptions](interfaces/IpcActOptions.md)
- [IpcEvent](interfaces/IpcEvent.md)
- [IpcInput](interfaces/IpcInput.md)
- [IpcOutput](interfaces/IpcOutput.md)
- [IpcProcess](interfaces/IpcProcess.md)
- [SerializedError](interfaces/SerializedError.md)

### Type aliases

- [EventHandler](README.md#eventhandler)
- [IpcHandler](README.md#ipchandler)

### Functions

- [assertValidIpcHandler](README.md#assertvalidipchandler)
- [assertValidIpcName](README.md#assertvalidipcname)
- [isIpcEvent](README.md#isipcevent)
- [isIpcInput](README.md#isipcinput)
- [isIpcOutput](README.md#isipcoutput)
- [serializeError](README.md#serializeerror)
- [uniqueId](README.md#uniqueid)

## References

### default

Renames and re-exports [NodeSimpleIpc](classes/NodeSimpleIpc.md)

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

[src/types/node-simple-ipc.ts:13](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/types/node-simple-ipc.ts#L13)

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

[src/types/node-simple-ipc.ts:11](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/types/node-simple-ipc.ts#L11)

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

[src/utils/validation.ts:17](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/validation.ts#L17)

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

[src/utils/validation.ts:9](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/validation.ts#L9)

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

[src/utils/validation.ts:57](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/validation.ts#L57)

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

[src/utils/validation.ts:27](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/validation.ts#L27)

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

[src/utils/validation.ts:42](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/validation.ts#L42)

___

### serializeError

▸ **serializeError**(`err`): [`SerializedError`](interfaces/SerializedError.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `unknown` |

#### Returns

[`SerializedError`](interfaces/SerializedError.md)

#### Defined in

[src/utils/serialize-error.ts:3](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/serialize-error.ts#L3)

___

### uniqueId

▸ **uniqueId**(): `number`

Returns a unique id.

#### Returns

`number`

Next unique id.

#### Defined in

[src/utils/unique-id.ts:8](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/utils/unique-id.ts#L8)

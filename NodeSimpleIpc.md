# Class: NodeSimpleIpc

## Table of contents

### Constructors

- [constructor](../wiki/NodeSimpleIpc#constructor)

### Methods

- [act](../wiki/NodeSimpleIpc#act)
- [add](../wiki/NodeSimpleIpc#add)
- [emit](../wiki/NodeSimpleIpc#emit)
- [off](../wiki/NodeSimpleIpc#off)
- [on](../wiki/NodeSimpleIpc#on)
- [once](../wiki/NodeSimpleIpc#once)

## Constructors

### constructor

• **new NodeSimpleIpc**(`ipcProcess?`, `options?`)

Constructor.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ipcProcess` | [`IpcProcess`](../wiki/IpcProcess) | `process` | IPC process (NodeJS.process or ChildProcess). By default "process" will be used. |
| `options?` | [`NodeSimpleIpcOptions`](../wiki/NodeSimpleIpcOptions) | `undefined` | NodeSimpleIpc options. |

#### Defined in

[src/node-simple-ipc.ts:47](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L47)

## Methods

### act

▸ **act**<`D`\>(`name`, `data?`, `options?`): `Promise`<`D`\>

Start a RPC request.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `D` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | RPC name. |
| `data?` | `unknown` | Request data (optional). |
| `options?` | [`IpcActOptions`](../wiki/IpcActOptions) | Request options. |

#### Returns

`Promise`<`D`\>

The response.

#### Defined in

[src/node-simple-ipc.ts:102](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L102)

___

### add

▸ **add**<`I`, `O`\>(`name`, `handlerFn`): [`RemoveHandler`](../wiki/Home#removehandler)

Add a RPC endpoint.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `unknown` |
| `O` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | RPC name. |
| `handlerFn` | [`IpcHandler`](../wiki/Home#ipchandler)<`I`, `O`\> | Handler function. |

#### Returns

[`RemoveHandler`](../wiki/Home#removehandler)

Function you can call to remove the RPC endpoint.

#### Defined in

[src/node-simple-ipc.ts:155](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L155)

___

### emit

▸ **emit**(`event`, `data?`): `boolean`

Send an event over IPC.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Event name. |
| `data?` | `unknown` | Event data (optional). |

#### Returns

`boolean`

The sending result.

#### Defined in

[src/node-simple-ipc.ts:256](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L256)

___

### off

▸ **off**<`T`\>(`event`, `handler`): `void`

Removes the specified listener from the listener array.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Event name. |
| `handler` | [`EventHandler`](../wiki/Home#eventhandler)<`T`\> | Listener function. |

#### Returns

`void`

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:245](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L245)

___

### on

▸ **on**<`T`\>(`event`, `handler`): [`RemoveHandler`](../wiki/Home#removehandler)

Adds the listener function to the end of the listeners.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Event name. |
| `handler` | [`EventHandler`](../wiki/Home#eventhandler)<`T`\> | Listener function. |

#### Returns

[`RemoveHandler`](../wiki/Home#removehandler)

Function you can call to remove the event handler.

#### Defined in

[src/node-simple-ipc.ts:209](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L209)

___

### once

▸ **once**<`T`\>(`event`, `handler`): [`RemoveHandler`](../wiki/Home#removehandler)

Adds a one-time listener function for the event. The next time event is triggered, this listener is removed and then invoked.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Event name. |
| `handler` | [`EventHandler`](../wiki/Home#eventhandler)<`T`\> | Listener function. |

#### Returns

[`RemoveHandler`](../wiki/Home#removehandler)

Function you can call to remove the event handler.

#### Defined in

[src/node-simple-ipc.ts:227](https://github.com/OsoianMarcel/node-simple-ipc/blob/93d0f0a/src/node-simple-ipc.ts#L227)

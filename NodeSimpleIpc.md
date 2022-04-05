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
- [startService](../wiki/NodeSimpleIpc#startservice)
- [stopService](../wiki/NodeSimpleIpc#stopservice)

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

[src/node-simple-ipc.ts:47](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L47)

## Methods

### act

▸ **act**<`D`\>(`name`, `data?`, `options?`): `Promise`<`D`\>

Start a request.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `D` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Endpoint name. |
| `data?` | `unknown` | Request data (optional). |
| `options?` | [`IpcActOptions`](../wiki/IpcActOptions) | Request options. |

#### Returns

`Promise`<`D`\>

The response.

#### Defined in

[src/node-simple-ipc.ts:133](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L133)

___

### add

▸ **add**<`I`, `O`\>(`name`, `handlerFn`): [`RemoveHandler`](../wiki/Home#removehandler)

Add a RPC.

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

Function you can call to remove the RPC.

#### Defined in

[src/node-simple-ipc.ts:186](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L186)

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

[src/node-simple-ipc.ts:286](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L286)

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

[src/node-simple-ipc.ts:275](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L275)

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

[src/node-simple-ipc.ts:239](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L239)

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

[src/node-simple-ipc.ts:257](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L257)

___

### startService

▸ **startService**(): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Starts the service.
By default the service is started on construction.

#### Returns

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:74](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L74)

___

### stopService

▸ **stopService**(): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Stops the service.

#### Returns

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:90](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/node-simple-ipc.ts#L90)

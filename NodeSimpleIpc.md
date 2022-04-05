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
| `options?` | [`NodeSimpleIpcOptions`](../wiki/NodeSimpleIpcOptions) | `undefined` |  |

#### Defined in

[src/node-simple-ipc.ts:46](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L46)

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

[src/node-simple-ipc.ts:132](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L132)

___

### add

▸ **add**<`I`, `O`\>(`name`, `handlerFn`): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Add an endpoint.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `unknown` |
| `O` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Endpoint name. |
| `handlerFn` | [`IpcHandler`](../wiki/Home#ipchandler)<`I`, `O`\> | Handler function. |

#### Returns

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:185](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L185)

___

### emit

▸ **emit**(`event`, `data?`): `boolean`

Emit an event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Event name. |
| `data?` | `unknown` | Event data. |

#### Returns

`boolean`

Returns true if the event has been sent.

#### Defined in

[src/node-simple-ipc.ts:234](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L234)

___

### off

▸ **off**<`T`\>(`event`, `handler`): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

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

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:279](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L279)

___

### on

▸ **on**<`T`\>(`event`, `handler`): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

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

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:253](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L253)

___

### once

▸ **once**<`T`\>(`event`, `handler`): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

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

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:266](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L266)

___

### startService

▸ **startService**(): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Starts the service.
By default the service is started on construction.

#### Returns

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:73](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L73)

___

### stopService

▸ **stopService**(): [`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Stops the service.

#### Returns

[`NodeSimpleIpc`](../wiki/NodeSimpleIpc)

Returns a reference to the NodeSimpleIpc.

#### Defined in

[src/node-simple-ipc.ts:89](https://github.com/OsoianMarcel/node-simple-ipc/blob/bcea6c3/src/node-simple-ipc.ts#L89)

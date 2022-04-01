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

• **new NodeSimpleIpc**(`ipcProc?`)

Constructor.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `ipcProc` | [`IpcProcess`](../wiki/IpcProcess) | `process` | IPC process (NodeJS.process or ChildProcess). By default "process" will be used. |

#### Defined in

[src/node-simple-ipc.ts:34](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L34)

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
| `options` | [`IpcActOptions`](../wiki/IpcActOptions) | Request options. |

#### Returns

`Promise`<`D`\>

The response.

#### Defined in

[src/node-simple-ipc.ts:50](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L50)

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

[src/node-simple-ipc.ts:99](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L99)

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

[src/node-simple-ipc.ts:152](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L152)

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

[src/node-simple-ipc.ts:197](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L197)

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

[src/node-simple-ipc.ts:171](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L171)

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

[src/node-simple-ipc.ts:184](https://github.com/OsoianMarcel/node-simple-ipc/blob/4604efe/src/node-simple-ipc.ts#L184)

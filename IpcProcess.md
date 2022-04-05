# Interface: IpcProcess

## Table of contents

### Methods

- [off](../wiki/IpcProcess#off)
- [on](../wiki/IpcProcess#on)
- [send](../wiki/IpcProcess#send)

## Methods

### off

▸ **off**(`eventName`, `listener`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `listener` | (`data`: `unknown`) => `void` |

#### Returns

`void`

#### Defined in

[src/types/node-simple-ipc.ts:15](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/types/node-simple-ipc.ts#L15)

___

### on

▸ **on**(`eventName`, `listener`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `listener` | (`data`: `unknown`) => `void` |

#### Returns

`void`

#### Defined in

[src/types/node-simple-ipc.ts:14](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/types/node-simple-ipc.ts#L14)

___

### send

▸ `Optional` **send**(`data`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `object` |

#### Returns

`boolean`

#### Defined in

[src/types/node-simple-ipc.ts:13](https://github.com/OsoianMarcel/node-simple-ipc/blob/c69968e/src/types/node-simple-ipc.ts#L13)

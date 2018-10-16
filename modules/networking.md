# Networking

VMF provides facilities for mods that need communicating over the network.
The basis for this system are [remote procedure calls](https://en.wikipedia.org/wiki/Remote_procedure_call), which are sent over unused game channels.

> **RPC names are namespaced.** This means you don't have to worry about name clashes: only your mod can execute the RPCs it registers.


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:network_register`
Register a new remote procedure call.

Other peers will be able to call the RPC through [`network_send`](#VMFModnetwork_send).

**Parameters**

+ `rpc_name` _[string]_ Name of the RPC.
+ `rpc_function` _[function]_ RPC handler.


<!--========================================================================-->
### `VMFMod:network_send`
Execute a remote procedure call on a peer.

The peer must have registered the RPC through [`network_register`](#VMFModnetwork_register).

**Parameters**

+ `rpc_name` _[string]_ Name of the RPC.
+ `recipient` _[string | peer_id]_ RPC recipient. Valid values:
  + `"all"`: Executed locally and on all remote peers.
  + `"local"`: Executed only locally.
  + `"others"`: Executed on all remote peers.
  + A valid `peer_id`: Executed only for that peer. Cannot be own id.
+ `...` _[any]_ Data to send. Must be CSON serializable.

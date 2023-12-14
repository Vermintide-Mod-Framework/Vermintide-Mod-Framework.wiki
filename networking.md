# Networking

VMF provides facilities for mods that need communicating over the network.
The basis for this system are [remote procedure calls](https://en.wikipedia.org/wiki/Remote_procedure_call), which are sent over unused game channels.

> **RPC names are namespaced.** This means you don't have to worry about name clashes: only your mod can execute the RPCs it registers.


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `VMFMod:network_register`
Register a handler for a remote procedure call (RPC).

**Parameters**

+ `rpc_name` _[string]_ Name of the RPC.
+ `rpc_function` _[function]_ RPC handler.
  + `sender` _[peer_id]_ RPC sender is always the first parameter in `rpc_function`.
  + `...` _[any]_ Other data received.

<!--========================================================================-->
### `VMFMod:network_send`
Execute a remote procedure call (RPC) on a set of peers.

**Parameters**

+ `rpc_name` _[string]_ Name of the RPC.
+ `recipient` _[string | peer_id]_ RPC recipient. Valid values:
  + `"all"`: Executed locally and on all remote peers.
  + `"local"`: Executed only locally.
  + `"others"`: Executed on all remote peers.
  + A valid `peer_id`: Executed only for that peer. Cannot be own id.
+ `...` _[any]_ Data to send. Must be CSON serializable.


<!--========================================================================-->
## Examples

### Changing an enemies scale

```lua
-- Register a handler. Clients must have the mod installed.
mod:network_register("rpc_scale_unit", function(sender, unit_id, scale)
	local unit = Managers.state.unit_storage:unit(unit_id)
	if ALIVE[unit] then
		Unit.set_local_scale(unit, 0, Vector3(scale, scale, scale))
	end
end)

-- Define a helper function that calls the RPC after processing arguments.
function mod.scale_unit_networked(unit, scale)
	local unit_id = Managers.state.unit_storage:go_id(unit)
	mod:network_send("rpc_scale_unit", "all", unit_id, scale)
end
```

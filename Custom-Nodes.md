# Custom Nodes

Back to [Home](README.md)

**New in 2.0.5 (Bedrock 1.0.5).** A custom node is a small graph you save once in your heropack and use in any power, like a built-in node. Make a "shock burst" or "dash and hit" once, then drop it into every hero of your pack.

## 1. Make the node file

Put a file in your pack's `nodes` folder. The file name is the node's id (a-z, 0-9 and _).

```
my_pack/
  pack.json
  heroes/...
  nodes/
    shock_burst.json
```

`nodes/shock_burst.json`:

```json
{
  "name": "my_pack.node.shock_burst",
  "description": "my_pack.node.shock_burst.description",
  "inputs": {
    "radius": 4,
    "damage": 6
  },
  "graph": {
    "nodes": [
      { "id": "n1", "type": "on_call", "x": 20, "y": 30, "params": {} },
      { "id": "n2", "type": "slam", "x": 140, "y": 30, "params": { "reach": 0, "radius": "=event.radius", "damage": "=event.damage" } },
      { "id": "n3", "type": "play_fx", "x": 260, "y": 30, "params": { "fx": "storm_ring", "at": "self" } }
    ],
    "links": [
      { "from": "n1", "port": "out", "to": "n2" },
      { "from": "n2", "port": "out", "to": "n3" }
    ]
  }
}
```

| Field | What it does |
|---|---|
| `name`, `description` | Optional lang keys for the Studio |
| `inputs` | The node's inputs and their default values, in order (at most 16). Names use a-z, 0-9 and _, and `target` is not allowed |
| `graph` | A normal graph. It must start with an `on_call` event |

Inside the graph:

- read an input with `=event.<input>` in any number field, or with the `event_value` node (key = the input name);
- `target` is the entity the node was used on;
- the `return` node sends a value back. It comes out of the custom node as `result`.

## 2. Use it in a power

Add a **Custom node** (`custom_node`, in the Flow group) to any graph and pick the node:

```json
{ "id": "n2", "type": "custom_node", "params": { "node": "shock_burst", "radius": 5, "damage": 8 } }
```

- Set an input by giving a parameter with the same name (`radius`, `damage` above). Inputs you leave out use their default.
- The `a`, `b`, `c` and `d` pins fill the first four inputs in order, so you can wire values into them from other nodes.
- `target` picks the entity the node works on.
- `result` is what the node's `return` gave back.

In the Studio, the node field lists every custom node you can use.

## 3. Which nodes a hero can use

- Every hero in the same pack can use the pack's nodes by id (`shock_burst`).
- Use `pack:id` (`other_pack:shock_burst`) to use another pack's node. That pack must be installed too.
- The `call` node also finds pack nodes. A hero function with the same id is used first.
- A custom node can use other custom nodes. Calls go at most 8 deep.

## 4. Checks

`/mvhc issues` (Java) and `/scriptevent mvhc:packs` (Bedrock) report a node file when:

- it has no graph, or the graph has no `on_call` event;
- `inputs` is not an object, has more than 16 inputs, or an input name is not valid.

A graph that uses a node id that does not exist gets the error "custom node '…' does not exist" in the Studio and in `/mvhc issues`.

After you edit a node file, run `/mvhc reload nodes` (or F8 → **Reload Resources**).

## 5. Example

The example pack (`mvhc_example`) has the `shock_burst` node above. Titan Vanguard's **Titan Shock** power uses it with `radius` 5 and `damage` 8.

## Graph profiling

Want to know which power is slow? Use the profiler (operators only):

| Command | What it does |
|---|---|
| `/mvhc profile start [seconds] [pack]` | Start recording (30 s by default, at most 600). Give a pack id to record only that pack |
| `/mvhc profile` or `/mvhc profile report` | Show the result |
| `/mvhc profile stop` | Stop early and show the result |

The result shows the server time per second for each pack, then the 10 slowest hero powers with their total and average time, how many times they ran, how many steps they took, and how often they hit the step budget.

On Bedrock: `/scriptevent mvhc:profile start 30 [pack]`, `/scriptevent mvhc:profile` and `/scriptevent mvhc:profile stop`.
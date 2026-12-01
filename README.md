> [!IMPORTANT]
> GraphTraffic has been rewritten from scratch in Julia to simplify the workflow and eliminate the need to serialize and deserialize simulation results between Rust and Julia (sorry rustaceans).
>
> The [new GraphTraffic repository](https://github.com/viniciusdutra314/GraphTraffic) brings together the Julia library, the research paper, and the code used to run the experiments and generate the figures.

# GraphTraffic-rs

Rust simulator for network traffic on connected undirected graphs. It loads graphs from an edge list, runs message-passing simulations with configurable routing, applies optional modifiers/observers, and persists results to a HDF5 file.

It's based on the Traffic Routing Model defined on Chen, Shengyong, Wei Huang, Carlo Cattani, and Giuseppe Altieri. “Traffic Dynamics on Complex Networks: A Survey.” Mathematical Problems in Engineering 2012, no. 1 (2012): 732698. https://doi.org/10.1155/2012/732698. One important diference is that the edges and not the vertices, are thought to transport the messages and have a capacity.

This project was derived from my [undergraduate thesis](https://github.com/viniciusdutra314/undergraduate-thesis)


## Highlights

- Multi-threaded simulations via `rayon`.
- JSON configuration validated against `schema.json`.
- Built-in routing strategies and pluggable observers/modifiers.
- HDF5 output with graph metadata and per-simulation results.
- Static edge lookup through `FrozenMap`, an immutable map of sorted neighbor keys and aligned original edge IDs, optimized for sparse graphs with small neighbor sets.

## Requirements

- Nix with flakes enabled (for the reproducible build), or Rust 1.98.1 and the native HDF5 build dependencies installed separately.

## Reproducible build with Nix

The flake pins Nixpkgs and the Rust overlay in `flake.lock`. It uses the exact Rust toolchain from `rust-toolchain.toml` and builds HDF5 from source through the crate's `static` feature. No root access or system HDF5 installation is needed.

```bash
nix --extra-experimental-features 'nix-command flakes' develop
cargo build --locked --release
cargo test --locked
```

To build and test in the Nix sandbox, or run the resulting program:

```bash
nix --extra-experimental-features 'nix-command flakes' build
./result/bin/graph_traffic --help
```

If flakes are already enabled in your Nix configuration, use `nix develop` and `nix build` directly.

## Build

```bash
cargo build --release
```

## Run

```bash
cargo run -- <path/to/config.json> [--output-file-hdf5 <path/to/output.hdf5>] [--threads <N>] [--force | --append]
```

- `--output-file-hdf5`: optional output file. Defaults to the JSON path with the `.hdf5` extension.
- `--threads`: number of threads (default: ~50% of logical cores).
- With neither flag, an existing output file causes an error.
- `--force` (also `--overwrite`): replace an existing output file.
- `--append`: add simulations to an existing HDF5 file. Simulation UUIDs must be new.
  This flag cannot be combined with `--force`.

### Example (`examples/config.json`)

This repo ships a JSON configuration, a tiny graph, and its initial capacities in `examples/`. Run it with:

```bash
cargo run -- examples/config.json
```
The graph and the dynamical parameters in the example are too small to produce meaningful results.
The example is only meant to illustrate multiple configurations that follow the JSON schema and how to store the graph.

## Input graph format (`.edgelist`)

The graph is read from a text file with the following layout:

```
<number_of_vertices>
<number_of_edges>
<source_0> <target_0>
<source_1> <target_1>
...
```

- Nodes are identified by integer indices (0-based and compact interval [0,N-1] is expected ).
- The graph is treated as **undirected**. Each listed edge is duplicated internally.
- Self-loops are rejected.
- Parallel edges, including reversed duplicates, are rejected.
- The graph must be connected; invalid input causes a panic with an explanatory message.

Each simulation item must also provide `initial_capacity`, the path to a text file with one positive integer per graph edge. The first capacity belongs to the first edge line after the two edgelist headers, and so on. Graph edge IDs and the simulation's edge vector follow this file order. The file must contain exactly the declared number of edges.

## Configuration (`config.json`)

The config file is a JSON **array** of simulation items. The schema is defined in `schema.json`.

### Example

```json
[
  {
    "uuid": "123e4567-e89b-12d3-a456-426614174000",
    "graph_file_name": "graphs/grid.edgelist",
    "initial_capacity": "graphs/grid.capacity",
    "message_generation": 0.2,
    "max_iterations": 1000,
    "warm_up_iterations": 100,
    "random_seed": 42,
    "routing_method": "minimal_paths",
    "metadata": { "experiment": "capacity-sweep", "graph": { "generator": "barabasi", "n":1000, "m":3 } },
    "modifiers": [
      {
        "type": "ModifierEdgeCapacity",
        "free_flow_rate": 0.8,
        "free_flow_sampling_time": 10
      }
    ],
    "observers": [
      { "type": "ObserverEdgeQueue" },
      { "type": "ObserverEdgeCapacity", "update_interval": 10 },
      { "type": "ObserverTotalMessages" }
    ]
  }
]
```

### Fields

- `uuid` (string, required): Unique simulation ID.
- `graph_file_name` (string, required): Path to a `.edgelist` file.
- `message_generation` (number, required): Probability in `(0, 1]` of generating a message at each vertex per time step.
- `max_iterations` (integer, required): Total simulation steps (exclusive minimum > 0).
- `warm_up_iterations` (integer, optional): Steps to skip before observers/modifiers activate.
- `random_seed` (integer, optional): Deterministic RNG seed.
- `routing_method` (required): One of
  - `"minimal_paths"`
  - `"random_walk"`
  - `{ "limited_visibility": <non-negative integer> }`
- `metadata` (object, optional): Free-form simulation annotations with string keys and arbitrary JSON values, including nested objects, arrays and null. The engine preserves this object in the output's `json_string` without using it to control the simulation.
- `modifiers` (array, optional):
  - `ModifierEdgeCapacity` with fields `free_flow_rate` (0,1] and `free_flow_sampling_time` (>= 0).
- `observers` (array, optional):
  - `ObserverEdgeQueue`
  - `ObserverEdgeReceivedMessages`
  - `ObserverEdgeCapacity` (requires `update_interval` >= 1)
  - `ObserverTotalMessages`

## Output HDF5 layout

The simulator writes a single HDF5 file with (at least) the following layout:

- `/graphs/<graph_uuid>/edgelist`: edge list with assigned edge IDs.
- `/simulations_results/<uuid>/json_string`: serialized config.
- `/simulations_results/<uuid>/vertices_attributes`: per-vertex counters (arrivals, travel time, etc.).
- `/simulations_results/<uuid>/edges_attributes`: per-edge capacity and total processed message counts.
- Observer datasets/groups under `/simulations_results/<uuid>/` (one per enabled observer).

## License

MIT (see `LICENSE`).

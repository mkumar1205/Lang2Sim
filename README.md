# Lang2Sim

Lang2Sim turns a description such as *“a warehouse with 3 racks and 2 crates”* into a Gazebo world, a 2D navigation map, and a mission for a TurtleBot3. It runs the mission with ROS 2 and Nav2, introduces obstacles or change the lighting, and compares the robot’s performance across runs.

## Steps to Reproduce the demo

### 1. Install from the pinned revision

Use Git, Python 3.10 or newer with `venv`, and a Bash shell. These commands were tested with Python 3.12 on Linux. The first two examples after installation run locally without Docker, ROS, or an API key.

```bash
git clone --branch Dev-1 https://github.com/mkumar1205/Lang2Sim.git
cd Lang2Sim
git checkout --detach 8804142130cefb303060c3007b2b500260205540
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[sim,dev]"
```

Run the remaining commands from this checkout with the virtual environment active. The `sim` extra installs the replay server and `dev` adds test dependencies.

### 2. Generate a warehouse from a prompt

Use the built-in parser to get a repeatable layout. This step validates the geometry and writes the files that Gazebo and Nav2 will load.

```bash
python - <<'PY'
from lang2sim.pipeline import build_run, rule_spec

spec = rule_spec("a warehouse with 3 racks and 2 crates")
run, steps = build_run(spec)
print(*steps, sep="\n")
print(sorted(p.name for p in run.iterdir()))
PY
```

Look for `layout valid: 5 objects, no overlaps, spawn/goal clear`. The printed directory under `~/.lang2sim/projects/prompt_demo/runs/` contains the world (`world.sdf`), occupancy map (`map.pgm` and `map.yaml`), mission and scene (`spec.json`), and launch inputs (`manifest.json`).

### 3. Reproduce the recorded benchmark

The repository includes two recorded **empty-room** trajectories. Score a copy so the original report stays intact.

```bash
mkdir -p test_output
cp -R catalog/demo_runs/empty_room_benchmark test_output/
python -m lang2sim.telemetry.benchmark test_output/empty_room_benchmark
```

Both runs reach the goal. The robot takes longer and passes closer to obstacles under stress. The Navigation Quality Index (NQI) combines path efficiency, smoothness, and clearance with a collision penalty.

| Recorded run | Duration | Minimum clearance | NQI out of 100 |
| --- | ---: | ---: | ---: |
| Nominal | 60.6 s | 0.93 m | 81.6 |
| Adversarial | 150.2 s | 0.06 m | 39.8 |

The full results are in `test_output/empty_room_benchmark/benchmark_report.json`. To watch both trajectories, start the replay server.

```bash
python -m lang2sim.telemetry.replay catalog/demo_runs/empty_room_benchmark --loop
```

Open [the dashboard](http://localhost:9090/dashboard). Press **Ctrl+C** to stop replay and free port 9090 before starting a live simulation.

### 4. Run a live mission with Docker (optional)

Start Docker with Linux containers. Plan for 4 CPUs, 8 GB of RAM, 10 GB of free disk space, and free ports 9090 and 8765. The runtime pulls `ghcr.io/duttaneel07/lang2sim-sim:staging` on first use. The image provides ROS 2 Jazzy, Gazebo Harmonic, Nav2, and TurtleBot3.

```bash
python -m lang2sim.runtime.doctor --display headless
python scripts/prompt_to_sim.py "a warehouse with 3 racks and 2 crates" \
  --no-llm --display headless --no-camera
```

The command rebuilds the warehouse, starts the simulator, and drives the mission. Watch [the live dashboard](http://localhost:9090/dashboard) after `READY`. Check the terminal for the mission status and report path. Press **Ctrl+C** to stop the container.

To compare a baseline mission with a stress run using a predefined warehouse, run this separately.

```bash
python scripts/run_sim.py --fixture small_warehouse --benchmark --light 0.1 \
  --display headless --no-camera --dev
```

Inspect `benchmark_report.json` and `logs/` in the printed run directory. Live scores depend on the scene, simulator timing, and runtime image. The table above applies only to the bundled recording.

For interactive use, run `lang2sim` in a terminal. To enable model-assisted prompts, set `NVIDIA_API_KEY` or `OPENAI_API_KEY` in your shell and omit `--no-llm` when using `prompt_to_sim.py`. Keep keys out of version control.

## Project structure

The [pinned implementation](https://github.com/mkumar1205/Lang2Sim/tree/8804142130cefb303060c3007b2b500260205540) has the following layout.

```text
Lang2Sim/
├── lang2sim/
│   ├── pipeline.py     # Prompt parsing, world generation, and mission execution
│   ├── agent/          # Model client, conversation context, and tools
│   ├── cli/            # Textual terminal interface
│   ├── core/           # Data models, configuration, and session state
│   ├── world_gen/      # Catalog lookup, object placement, and map generation
│   ├── compiler/       # Scene validation and Gazebo SDF templates
│   ├── runtime/        # Docker, ROS 2, Nav2, control API, and dashboard
│   ├── perturbation/   # Changes to a running world
│   └── telemetry/      # Trajectories, NQI scoring, and replay
├── catalog/            # Maps, scene fixtures, and recorded demo runs
├── docker/sim/         # Simulator image and entrypoint
├── scripts/            # Prompt, fixture, and demo launchers
├── tests/              # Unit tests and opt-in Docker integration tests
├── docs/               # Runtime, navigation, demo, and telemetry guides
└── pyproject.toml      # Python dependencies and lang2sim command
```

## Tests

Run `python -m pytest -q` for the default suite. Docker integration tests are skipped by default. To run them with an image built from the same checkout, stop any running simulator first.

```bash
docker buildx build -f docker/sim/Dockerfile --target sim -t lang2sim-sim:dev --load .
L2S_INTEGRATION=1 python -m pytest -q tests/integration
```

## License

[MIT](LICENSE)

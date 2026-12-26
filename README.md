# V2X cooperative perception

This research snapshot accompanies *When Autonomous Vehicle Meets V2X Cooperative Perception: How Far Are We?* It uses CARLA simulations to study how perception errors, communication delays and location noise affect driving violations.

[Setup and checkpoints](docs/guide.md) · [Upstream implementation](https://github.com/meng2180/V2X-Cooperative-Perception) · [Upstream-tracking fork](https://github.com/EthyleneC2H4/V2XCooperative-Perception)

## Choose an experiment

| Question | Script | Output directory |
| --- | --- | --- |
| RQ3 · How do perception errors relate to driving violations? | [One route](RQ3/rq3.sh) · [Batch](RQ3/rq3_integrated.sh) | `RQ3/results/` |
| RQ4 · What changes with latency? | [Delay experiment](RQ4/rq4_latency.sh) | `RQ4/results_latency/` |
| RQ4 · What changes with positioning error? | [Noise experiment](RQ4/rq4_noise.sh) | `RQ4/results_noise/` |

## Prepare the simulation

The reference environment used Ubuntu 20.04, Python 3.7, CUDA 11.3, PyTorch 1.10.1 and CARLA 0.9.10.1. Use an isolated environment and the instructions for this checkout. The related fork has different scripts.

1. Follow the [environment guide](docs/guide.md#installation). Check both the [root dependencies](requirements.txt) and [OpenCOOD dependencies](simulation/opencood/requirements.txt).
2. Prepare CARLA under `simulation/carla_root/` and the [external checkpoints](docs/guide.md#checkpoints). Verify the configured model and dataset paths.
3. Start [the simulator](scripts/running_carla.sh) in one terminal. Wait for port `40000` before starting the route script in another.

## Run one route

From the repository root, after completing the setup above, use the same server port for the simulation and the experiment.

```bash
# Terminal 1
bash scripts/running_carla.sh
```

```bash
# Terminal 2
bash RQ3/rq3.sh 0 40000 early_fusion early_5_10 1
```

The arguments select the route, CARLA port, perception model, agent configuration and scenario configuration. See [RQ4 examples](docs/guide.md#for-rq4) to vary delay and noise independently.

[Leaderboard](simulation/leaderboard/) · [Scenario Runner](simulation/scenario_runner/) · [OpenCOOD](simulation/opencood/) · [CoDriving](simulation/codriving/)

## Acknowledgements
This project makes use of the following open-source projects:

- [Carla leaderboard](https://github.com/carla-simulator/leaderboard)
- [Scenario runner](https://github.com/carla-simulator/scenario_runner)
- [Opencood](https://github.com/DerrickXuNu/OpenCOOD)
- [V2Xverse](https://github.com/CollaborativePerception/V2Xverse)

We sincerely thank the authors for their contributions to the community.

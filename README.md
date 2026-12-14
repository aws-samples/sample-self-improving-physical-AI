<!-- Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. -->
<!-- SPDX-License-Identifier: MIT-0 -->

# Robot Agent Platform with Iterative Learning

A **robotics platform** that bridges simulation and reality through iterative learning. AI agents orchestrate NVIDIA Isaac Sim for simulation, control physical robots (SO-ARM101, XGO2, Zumi) via AWS IoT, and use **agent memory** to learn from task execution — tracking success rates, grasp accuracy, and sim-to-real transfer fidelity across iterations.

## Architecture

![Architecture](./images/physical-ai-agent.drawio.png)

## Robots

| Robot | Type | Connectivity | Use Case |
|-------|------|-------------|----------|
| [SO-ARM101](models/so101/) | 6-DOF Arm | LeRobot (USB) | Pick-and-place in simulation + real |
| [XGO2](example/xgo2/) | Quadruped Dog | IoT Greengrass | Vision navigation, grip, walking |
| [Zumi](example/zumi/) | Wheeled Car | IoT Core (MQTT) | Perception, navigation, sensors |

## Agent Layer

Multiple agent backends — pick what fits your deployment:

| Agent | Interface | Best For |
|-------|-----------|----------|
| [Bedrock Converse](agent/bedrock-converse/) | Browser chat UI | IoT robot control (Zumi, XGO2) |
| [OpenClaw](agent/openclaw/) | Telegram | Isaac Sim orchestration, Sim2Real |
| [Hermes Agent](agent/hermes/) | CLI / Telegram / Discord | Self-improving skills, local models |

See [`agent/README.md`](agent/README.md) for details.

## Demo: Kitchen Orange Picking (Simulation)

SO-ARM101 picks oranges from a kitchen counter in Isaac Sim, using [LeIsaac](https://github.com/LightwheelAI/leisaac) assets.

```bash
# 1. Download scene assets
bash scripts/leisaac/download_assets.sh

# 2. Run interactive streaming
bash scripts/leisaac/run_streaming.sh

# 3. Connect: NVIDIA Streaming Client → localhost
```

See [scripts/leisaac/README.md](scripts/leisaac/README.md) for full details.

## USDCraft Asset Generation Skill

The installable [`usdcraft` skill](skill/usdcraft/SKILL.md) uses
[NVlabs/USDCraft](https://github.com/NVlabs/USDCraft) to generate objects from text
or an image, reconstruct a mesh with a reference photo, and inspect URDF/USD/USDZ
exports for simulation.

Install the `skill/usdcraft` folder with your agent's skill installer. In Codex,
ask: **"Use $usdcraft to generate the simulation asset I describe."** The skill
includes setup, Codex/API workflows, batch validation, physics evaluation, and
dependency-preserving USD handoff instructions.

USDCraft runs in its own checkout and Python 3.12 environment. Its v2 physics
tests require a separate NVIDIA environment with Isaac Sim 6.2.0 and Isaac Lab
44.0.1; compatibility with this sample's Isaac Sim 6.0 demo must be checked.
The skill generates simulation assets and does not command the physical arm.
See the [setup reference](skill/usdcraft/references/setup.md) for prerequisites.

## Demo: IoT Robot Control (Physical)

Control real robots via natural language through a browser chat UI:

```bash
# 1. Provision IoT device
bash iot/provisioning/01-provision-iot-thing.sh my-zumi

# 2. Deploy device code
bash iot/provisioning/02-deploy-to-zumi.sh my-zumi

# 3. Start agent
cd agent/bedrock-converse && pip install -r requirements.txt
uvicorn app:app --reload --port 8000

# 4. Open http://localhost:8000 and chat
# "Turn on headlights", "Take a photo", "Navigate to the orange"
```

## Project Structure

```
├── agent/                     # AI agent backends
│   ├── bedrock-converse/      # AWS Bedrock multi-agent (Act, Perception, Governance)
│   ├── openclaw/              # OpenClaw agent (Telegram + Isaac Sim)
│   ├── hermes/                # Hermes Agent (self-improving loop)
│   ├── aws-deployment/        # AWS deployment guide
│   └── mcp-articraft/         # Articraft MCP server (search + generate 3D assets)
├── scripts/
│   ├── leisaac/               # Kitchen orange picking (Isaac Sim demo)
│   ├── sim2real/              # Sim2Real memory pipeline
│   ├── telekinesis/           # Telekinesis perception-to-grasp
│   └── so101/                 # SO-101 digital twin
├── example/
│   ├── xgo2/                  # XGO2 robodog (Greengrass + vision nav)
│   └── zumi/                  # Zumi car (IoT Core + sensors)
├── iot/
│   ├── provisioning/          # IoT Thing setup scripts
│   └── greengrass/            # Greengrass deployment
├── infra/
│   ├── cloudformation.yaml    # AWS memory pipeline stack
│   └── cosmos-ec2.yaml        # Cosmos 3 NIM EC2 deployment
├── models/
│   └── so101/                 # SO-ARM101 URDF
├── skill/
│   ├── SKILL.md               # Isaac Sim skill
│   ├── COSMOS_EC2.md           # Cosmos 3 world model deployment
│   ├── LEISAAC_API.md         # Isaac Sim 6.0 API reference
│   ├── SIM2REAL_MCP.md        # MCP memory skill
│   ├── TELEKINESIS.md         # Telekinesis skill
│   ├── IOT_CONTROL.md         # IoT robot control skill
│   └── usdcraft/             # Installable USDCraft asset-generation skill
├── docs/
│   ├── architecture.md
│   ├── iot-architecture.md    # IoT connectivity design
│   └── THREAT_MODEL.md
└── configs/
    └── docker_run.env
```

## AWS Services Used
## Articraft MCP Server (3D Asset Generation & Search)

Generate and search articulated 3D assets via [Articraft-10K](https://huggingface.co/datasets/camvsl/Articraft-10K) through AWS Bedrock AgentCore Gateway (MCP protocol).

```
OpenClaw → AgentCore Gateway (MCP) → Lambda (dispatcher)
                                        ├── Bedrock KB (search 10K assets)
                                        └── ECS Fargate (generate new assets)
                                              → Bedrock (Claude Opus) → CadQuery → URDF + STL meshes → S3
```

### Tools

| Tool | Description |
|------|------------|
| `search_assets` | Semantic search across 10,000 articulated 3D objects |
| `get_asset_urdf` | Download URDF package for any asset |
| `get_asset_metadata` | Detailed metadata (joints, parts, files) |
| `generate_asset` | Generate new URDF from text description (async) |
| `get_generation_status` | Poll generation job progress |
| `fork_asset` | Modify existing asset (async) |
| `list_categories` | Browse 10 object categories |
| `list_dataset_stats` | Dataset overview |

#
## Cosmos 3 World Model (World Simulation)

[NVIDIA Cosmos 3](https://github.com/NVIDIA/Cosmos) is an omnimodal world model that generates video, sound, and action sequences — serving as the **world simulator** in the self-improving loop. Deploy on EC2 via NIM container for zero-config GPU inference.

| Model | Size | GPU | Use Case |
|-------|------|-----|----------|
| Cosmos3-Super | 64B | 4× H100 | Highest quality synthetic data, teacher distillation |
| Cosmos3-Nano | 16B | 1× H100 | Balanced speed/quality, production simulation |
| Cosmos3-Edge | 4B | 1× L4 | Real-time robotic policy, edge reasoning |

### Two Runtime Surfaces

- **Generator** — Text/Image/Action → Video/Sound/Action (world simulation, synthetic rollouts, forward dynamics)
- **Reasoner** — Text/Video → Text (physical reasoning, next-action prediction, plausibility analysis)

### Integration with Self-Improving Loop

```
Agent (Bedrock) → [Plan action] → Cosmos Generator → [Simulate rollout video]
                                                    ↓
Agent (Bedrock) ← [Evaluate outcome] ← Cosmos Reasoner ← [Physical reasoning on video]
                                                    ↓
                                        [Update policy / retry]
```

### Deploy on EC2 (NIM Container)

```bash
# Deploy CloudFormation stack
aws cloudformation deploy \
  --template-file infra/cosmos-ec2.yaml \
  --stack-name cosmos-nim \
  --parameter-overrides \
    NgcApiKey=<your-ngc-key> \
    InstanceType=g6.xlarge \
    CosmosModel=cosmos3-generator \
    ModelSize=nano \
    KeyPairName=<your-keypair> \
    VpcId=<vpc-id> \
    SubnetId=<subnet-id> \
  --capabilities CAPABILITY_NAMED_IAM

# Or run directly with Docker
export NGC_API_KEY="<your-key>"
echo "$NGC_API_KEY" | docker login nvcr.io --username '$oauthtoken' --password-stdin

docker run --rm --runtime=nvidia --gpus all \
  --shm-size=32GB -e NGC_API_KEY=$NGC_API_KEY \
  -p 8000:8000 nvcr.io/nim/nvidia/cosmos3-generator:1.0.0
```

### Test

```bash
# Health check
curl -s http://localhost:8000/v1/health/ready

# Generate robot simulation video
curl -X POST http://localhost:8000/v1/cosmos/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A robotic arm picks up an orange from a kitchen counter", "num_frames": 121, "resolution": "480p"}'
```

See [`skill/COSMOS_EC2.md`](skill/COSMOS_EC2.md) for full deployment guide and MCP tool registration.

## Quick Start

```bash
# Search for assets
mcporter call articraft.search_assets query="robot arm with gripper"

# Generate a new asset (~3 min)
mcporter call articraft.generate_asset description="desk lamp with two hinged arms"

# Check status
mcporter call articraft.get_generation_status job_id="<job-id>"
```

See [`agent/mcp-articraft/README.md`](agent/mcp-articraft/README.md) for deployment details.


| Service | Purpose |
|---------|---------|
| **Bedrock** | LLM reasoning + Converse API tool use + Knowledge Base (RAG) |
| **IoT Core** | MQTT device connectivity (Zumi) |
| **IoT Greengrass** | Edge ML + component deployment (XGO2) |
| **DynamoDB** | Simulation episode store |
| **OpenSearch Serverless** | Vector embeddings for RAG |
| **S3** | Knowledge docs + photo upload (presigned URLs) |
| **SageMaker Neo** | Model compilation for edge devices |
| **Bedrock AgentCore** | MCP Gateway for tool orchestration |
| **ECS Fargate** | Async 3D asset generation (CadQuery) |
| **ECR** | Container registry for generator image |
| **EC2 (GPU)** | NVIDIA Cosmos NIM — world model inference |

## Sim2Real Memory Pipeline

```
Isaac Sim (simulation) ──▶ DynamoDB (episodes) ──▶ Real Robot
         │                        │
         ▼                        ▼
    S3 (knowledge) ──────▶ Bedrock KB (RAG) ──────▶ MCP Server (tools)
```

**Record episodes:**
```python
from scripts.sim2real.episode_logger import EpisodeLogger
logger = EpisodeLogger()
eid = logger.start_episode(task="pick_orange_to_plate", robot_config={...})
logger.add_waypoint(1, "reach", {"shoulder_pan": -15, ...})
logger.end_episode(success=True, metrics={"time": 50.0})
```

**Transfer to real robot:**
```bash
python scripts/sim2real/bridge.py --task pick_orange_to_plate --execute
```

## Self-Improving Loop

1. **Simulate** — Run task in Isaac Sim (pick orange → place on plate)
2. **Evaluate** — Agent reviews success/failure, logs to episodic memory
3. **Adapt** — Modify strategy (grasp angle, approach vector, timing)
4. **Transfer** — Deploy refined policy to real robot via Sim2Real bridge
5. **Learn** — Real-world feedback updates agent's semantic memory

## Quick Start

### Simulation (GPU required)
```bash
# Prerequisites: Docker, NVIDIA GPU driver 550+, nvidia-container-toolkit
git clone https://github.com/aws-samples/sample-self-improving-physical-AI.git
cd sample-self-improving-physical-AI
bash scripts/leisaac/download_assets.sh
bash scripts/leisaac/run_streaming.sh
```

### Physical Robot (no GPU needed)
```bash
cd agent/bedrock-converse
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
# Open http://localhost:8000
```

### Deploy Memory Pipeline
```bash
aws cloudformation create-stack \
  --stack-name physical-ai-sim-memory \
  --template-body file://infra/cloudformation.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-west-2
```

## References

- [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/embodied-ai-blog-series-part-1/) — Embodied AI platform
- [LightwheelAI/leisaac](https://github.com/LightwheelAI/leisaac) — Isaac Lab + SO-101 teleoperation
- [AWS MCP Servers](https://github.com/awslabs/mcp) — Open source MCP servers for AWS
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — Self-improving AI agent
- [OpenClaw](https://github.com/openclaw/openclaw) — Personal AI agent framework
- [Telekinesis](https://docs.telekinesis.ai/) — Physical AI skill library
- [Articraft-10K](https://huggingface.co/datasets/camvsl/Articraft-10K) — 10,000 articulated 3D objects in URDF format
- [HuggingFace LeRobot](https://github.com/huggingface/lerobot) — Open-source robot learning
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim) — Robot simulation
- [NVIDIA Cosmos](https://github.com/NVIDIA/Cosmos) — Omnimodal world models for Physical AI
- [Cosmos NIM Quickstart](https://docs.nvidia.com/nim/cosmos/latest/quickstart-guide.html) — NIM deployment guide

## License

This project is licensed under the [MIT-0 (MIT No Attribution)](LICENSE) license.

The adapted USDCraft skill documentation in [`skill/usdcraft`](skill/usdcraft/)
is distributed under its accompanying [Apache 2.0 license](skill/usdcraft/LICENSE)
with upstream attribution in [NOTICE](skill/usdcraft/NOTICE).

Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.

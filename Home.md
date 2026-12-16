# boxfork

**A sandbox for each agent. Fork it like a file.**<br>
[A self-hosted alternative to E2B, Modal and Daytona.](https://github.com/mvplab-ai/boxfork#boxfork-and-the-other-choices)

The open-source AI sandbox for agents: CPU and GPU sandboxes that you can snapshot and fork, on your own machine.

An AI agent writes code, and then it must run that code.
boxfork gives the agent an isolated Linux sandbox for that code.
One binary changes a Linux machine into a sandbox service, with a whole GPU for each sandbox that needs one.
Your code and your data stay on your machine.

Watch [how boxfork works](https://boxfork.dev/) in 84 seconds, and read the documentation as a website at [boxfork.dev](https://boxfork.dev/).

**This wiki is a guide to the documentation.** The documentation itself is in the [`docs/`](https://github.com/mvplab-ai/boxfork/tree/main/docs) folder of the repository.
There, each page changes together with the code, and each pull request checks the pages.

## Where to start

| Your aim | Read |
|---|---|
| Learn boxfork step by step | [Tutorial](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md) |
| Host boxfork on your own machines | [Host boxfork yourself](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md) |
| Install it on a Linux machine | [Install](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md) |
| Install it on a cloud machine | [AWS](https://github.com/mvplab-ai/boxfork/blob/main/docs/aws.md) or [Google Cloud](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md) |
| Run it on Kubernetes | [Install, On Kubernetes](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#on-kubernetes), then [the Kubernetes internals](https://github.com/mvplab-ai/boxfork/blob/main/docs/internals/kubernetes.md) |
| Put many hosts behind one address | [Clusters](https://github.com/mvplab-ai/boxfork/blob/main/docs/clusters.md) |
| Use it from Python | `pip install boxfork`, then the [Python SDK reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/python-sdk.md) |
| Put a coding agent in a sandbox | [Guide, Run a coding agent in a sandbox](https://github.com/mvplab-ai/boxfork/blob/main/docs/guide.md#run-a-coding-agent-in-a-sandbox) |
| Open a terminal in a sandbox | [Guide, Open a terminal in a sandbox](https://github.com/mvplab-ai/boxfork/blob/main/docs/guide.md#open-a-terminal-in-a-sandbox) |
| Reach a port in a sandbox | [Guide, Reach a port in a sandbox](https://github.com/mvplab-ai/boxfork/blob/main/docs/guide.md#reach-a-port-in-a-sandbox) |
| Train with OpenEnv or TRL | [The provider of OpenEnv](https://github.com/mvplab-ai/boxfork/tree/main/integrations/openenv) |
| Let an agent find and use boxfork | [llms.txt](https://boxfork.dev/llms.txt), then the [skill for agents](https://boxfork.dev/skill.md). The source of the skill is [skills/boxfork/SKILL.md](https://github.com/mvplab-ai/boxfork/blob/main/skills/boxfork/SKILL.md). |
| Give a sandbox to a model or an agent | [Tutorial, part 5](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md#part-5-give-a-sandbox-to-an-llm), then [MCP and tools reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/mcp-and-tools.md) |
| Use it from a terminal | [CLI reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/cli.md) |
| Call it from a different language | [HTTP API reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/http-api.md) |
| Judge if it is safe for your use | [Security](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md) |
| Understand how it works | [Architecture](https://github.com/mvplab-ai/boxfork/blob/main/docs/architecture.md), then [Decisions](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md) |
| Contribute | [CONTRIBUTING.md](https://github.com/mvplab-ai/boxfork/blob/main/CONTRIBUTING.md), then [Development](https://github.com/mvplab-ai/boxfork/blob/main/docs/development.md) |
| See what comes next | [ROADMAP.md](https://github.com/mvplab-ai/boxfork/blob/main/ROADMAP.md) and the [project board](https://github.com/orgs/mvplab-ai/projects/1) |
| Run a task of hours, and continue it after a sandbox ended | [Guide, Long tasks](https://github.com/mvplab-ai/boxfork/blob/main/docs/guide.md#long-tasks-and-a-sandbox-that-ends-in-the-middle-of-one) |
| See the plan for security | [Security hardening](https://github.com/mvplab-ai/boxfork/issues/124) |
| See the plan for long-running sandboxes | [Long-running sandboxes](https://github.com/mvplab-ai/boxfork/issues/137) |
| Correct a problem | [Troubleshooting](https://github.com/mvplab-ai/boxfork/blob/main/docs/troubleshooting.md) |

## Self-hosting

You host boxfork on your own machines. There is no hosted boxfork service, no account and no telemetry.
One program, the daemon, runs as a systemd service on a Linux machine with Docker and gVisor.
The guide [Host boxfork yourself](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md) gives each way to host boxfork, what the machine needs, and how to operate the service and keep it safe.
The same guide is on the site at [boxfork.dev/self-hosting](https://boxfork.dev/self-hosting/).

| Way | Use it when |
|---|---|
| [One Linux machine](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md) | You want the simple start. |
| [AWS](https://github.com/mvplab-ai/boxfork/blob/main/docs/aws.md) or [Google Cloud](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md) | You want the machine in your own cloud account. |
| [A GPU machine](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md#a-gpu-machine) | Sandboxes need NVIDIA GPUs. |
| [The daemon as a container](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#as-a-container) | All software on the machine runs in containers. |
| [A few machines with k3s](https://github.com/mvplab-ai/boxfork/blob/main/docs/k3s.md) | You have a few Linux machines and no Kubernetes. |
| [A Kubernetes cluster](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#on-kubernetes) | You run Kubernetes already. |
| [Many machines behind one address](https://github.com/mvplab-ai/boxfork/blob/main/docs/clusters.md) | You have more than one daemon or cluster. |
| [A container that you rent](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#in-a-container-that-you-rent) | Docker and gVisor do not run there. Use `--isolation process`, and only for your own code. |

On one Linux machine, this command installs Docker if it is missing, gVisor and the service:

```sh
curl -fsSL https://github.com/mvplab-ai/boxfork/releases/latest/download/install.sh | sudo sh
```

Keep these three rules:

1. **The API key is full control.** One key opens all sandboxes, and it has no users and no scopes. Keep it secret.
2. **Keep the API on the machine, or behind HTTPS and a firewall.** Plain HTTP sends the key without encryption.
3. **Give no other person an account on the machine.** A person who can use Docker has the power of root and can read the key.

## Status

- **The latest release is 0.5.0.** The archives and the images are on [GitHub Releases](https://github.com/mvplab-ai/boxfork/releases), and the Python SDK is on [PyPI](https://pypi.org/project/boxfork/).
- **Version 1** runs on one machine: sandboxes, snapshot and fork, the Python SDK, the CLI, MCP, GPUs, volumes and an installer.
- It ran on Docker with gVisor on arm64 Linux, and on Podman on macOS. For each pull request, CI installs it with gVisor on an x86_64 machine and runs about 300 end-to-end checks.
- On a Google Cloud VM (x86_64) with an NVIDIA L4, a GPU sandbox ran `nvidia-smi` and a CUDA program under gVisor. Machines with more than one GPU are not proven yet.
- **Version 2** adds speed, a kit for reinforcement learning and product layers.
  - Release 0.2.0 has `boxfork run`, which puts a coding agent in a sandbox with a copy of your project, and `boxfork shell`, a terminal in a sandbox.
  - Release 0.5.0 has a terminal session and a port bridge on Kubernetes and through `boxfork-control`, the client for macOS, a plugin for Claude Code and HTTPS with one option of the installer. It also has the trusted level of one sandbox, environments with `reset()` and `step()` in the Python SDK, the calls of the Python SDK in the TypeScript SDK, and an OpenAPI file. See [the changelog](https://github.com/mvplab-ai/boxfork/blob/main/CHANGELOG.md).
  - Release 0.5.0 also corrects a security defect of the process isolation mode of 0.4.0 and 0.4.1: a removed sandbox left a process that ran. Use 0.5.0 or later for that mode.
  - Release 0.4.1 corrects two defects of the process isolation mode of 0.4.0. A GPU sandbox now uses its own GPU, and no sandbox gets the user of an account of the image ([#156](https://github.com/mvplab-ai/boxfork/issues/156)).
  - Release 0.4.0 has the process isolation mode, for a container that you rent. It is for your own code. See [The process isolation mode](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#the-process-isolation-mode).
  - Release 0.3.1 has `run_steps` in the Python SDK: a long task runs in steps and continues from the last snapshot when its sandbox ended.
  - Release 0.3.0 has a port bridge. A program reaches a port in a sandbox through the API, with `boxfork port-forward` or `forward()` in the Python SDK.
  - boxfork is a provider of [OpenEnv](https://github.com/huggingface/OpenEnv), for reinforcement learning. Each environment of a training run is a sandbox. Install it with `pip install boxfork-openenv`. [Its page](https://github.com/mvplab-ai/boxfork/tree/main/integrations/openenv) gives the options.
- **Version 3** adds clusters, and all five steps are built. The [k3s guide](https://boxfork.dev/k3s/) ran on three Google Cloud VMs. A drain of a node moves its sandboxes to another node, with their files and the same IDs. On Kubernetes, sandboxes, snapshots, forks and pools ran on a kind cluster with two worker nodes and gVisor. The control service `boxfork-control` joined two kind clusters and a test daemon on one computer, and put sandboxes on each by their labels.
- **Security hardening** is the next large work. The goal is that people try to break a sandbox and do not get through. [The plan](https://github.com/mvplab-ai/boxfork/issues/124) is more than one layer, a safe default, and proof by attack. The proof is an attack suite in CI, fuzz tests, an audit from outside and a public challenge. The first item is done: [the README](https://github.com/mvplab-ai/boxfork/blob/main/README.md#security-model) says what isolates a sandbox and what does not. The other items are not built yet.

The [FAQ](FAQ) gives answers to the usual questions.

## Help

- A question or a problem: open an [issue](https://github.com/mvplab-ai/boxfork/issues).
- A security problem: do not open a public issue. [SECURITY.md](https://github.com/mvplab-ai/boxfork/blob/main/SECURITY.md) tells you how to send a private report.

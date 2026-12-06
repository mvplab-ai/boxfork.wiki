# boxfork

**The open-source AI sandbox for agents: CPU and GPU sandboxes that you can snapshot and fork, on your own machine.**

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
| Install it on a Linux machine | [Install](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md) |
| Install it on a cloud machine | [AWS](https://github.com/mvplab-ai/boxfork/blob/main/docs/aws.md) or [Google Cloud](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md) |
| Run it on Kubernetes | [Install, On Kubernetes](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#on-kubernetes), then [the Kubernetes internals](https://github.com/mvplab-ai/boxfork/blob/main/docs/internals/kubernetes.md) |
| Put many hosts behind one address | [Clusters](https://github.com/mvplab-ai/boxfork/blob/main/docs/clusters.md) |
| Use it from Python | [Python SDK reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/python-sdk.md) |
| Give a sandbox to a model or an agent | [Tutorial, part 5](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md#part-5-give-a-sandbox-to-an-llm), then [MCP and tools reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/mcp-and-tools.md) |
| Use it from a terminal | [CLI reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/cli.md) |
| Call it from a different language | [HTTP API reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/http-api.md) |
| Judge if it is safe for your use | [Security](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md) |
| Understand how it works | [Architecture](https://github.com/mvplab-ai/boxfork/blob/main/docs/architecture.md), then [Decisions](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md) |
| Contribute | [CONTRIBUTING.md](https://github.com/mvplab-ai/boxfork/blob/main/CONTRIBUTING.md), then [Development](https://github.com/mvplab-ai/boxfork/blob/main/docs/development.md) |
| See what comes next | [ROADMAP.md](https://github.com/mvplab-ai/boxfork/blob/main/ROADMAP.md) and the [project board](https://github.com/orgs/mvplab-ai/projects/1) |
| Correct a problem | [Troubleshooting](https://github.com/mvplab-ai/boxfork/blob/main/docs/troubleshooting.md) |

## Status

- Version 1 runs on one machine: sandboxes, snapshot and fork, the Python SDK, the CLI, MCP, GPUs, volumes and an installer.
- It ran on Docker with gVisor on arm64 Linux, and on Podman on macOS.
- On a Google Cloud VM (x86_64) with an NVIDIA L4, a GPU sandbox ran `nvidia-smi` and a CUDA program under gVisor. Machines with more than one GPU are not proven yet.
- Version 2 adds speed, an RL kit and product layers.
- Version 3 adds clusters, and all five steps are built. The [k3s guide](https://boxfork.dev/k3s/) ran on three Google Cloud VMs. A drain of a node moves its sandboxes to another node, with their files and the same IDs. On Kubernetes, sandboxes, snapshots, forks and pools ran on a kind cluster with two worker nodes and gVisor. The control service `boxfork-control` joined two kind clusters and a test daemon on one computer, and put sandboxes on each by their labels.

The [FAQ](FAQ) gives answers to the usual questions.

## Help

- A question or a problem: open an [issue](https://github.com/mvplab-ai/boxfork/issues).
- A security problem: do not open a public issue. [SECURITY.md](https://github.com/mvplab-ai/boxfork/blob/main/SECURITY.md) tells you how to send a private report.

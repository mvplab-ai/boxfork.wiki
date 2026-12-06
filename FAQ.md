# Frequently asked questions

Each answer is short and links to the full page in the documentation.

## What is boxfork?

boxfork is an open-source sandbox service for AI agents.
One binary on a Linux machine creates isolated sandboxes, with a whole GPU for each sandbox that needs one.
An agent runs its code in a sandbox, so that the code cannot damage your machine or your data.

## How is it different from E2B, Modal or Daytona?

Those services run your code on the computers of a different company.
You run boxfork on your own machine, in your own network.
The SDK feels the same: create a sandbox, run commands, move files.
boxfork adds a whole GPU for each sandbox, and snapshot and fork.

## Do I need Kubernetes?

No. boxfork runs on one Linux machine with Docker. It needs no database and no cluster.
For more than one machine, use one of the two cluster modes:

- On Kubernetes, a Helm chart installs an operator. Each sandbox is a `Sandbox` resource and a gVisor pod. Snapshots go to a registry in the cluster, so a fork can start on another node. See [Install, On Kubernetes](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#on-kubernetes).
- Many boxfork daemons and Kubernetes clusters join one control service, `boxfork-control`. You use one address for all of them, and a label such as `region=eu` chooses where a sandbox runs. See [Clusters](https://github.com/mvplab-ai/boxfork/blob/main/docs/clusters.md).

[Decision 17](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md#17-clusters-run-on-kubernetes-with-boxfork-resources-of-their-own) gives that design.

## How is a sandbox isolated?

Each sandbox runs under [gVisor](https://gvisor.dev).
gVisor gives each sandbox a kernel of its own that runs as a program.
The system calls of the code in a sandbox go to that kernel, not to the kernel of your machine.
The page [security.md](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md) tells you what boxfork protects and what it does not protect.

## Why gVisor and not Firecracker?

Firecracker needs KVM, and many cloud machines do not give KVM. Firecracker also has no GPU support.
gVisor runs on a usual Linux machine and supports NVIDIA GPUs.
A microVM backend can come later behind the same API.
[Decision 2](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md#2-gvisor-on-a-container-engine-first-a-microvm-backend-later) gives the reason and the cost.

## Which models can use it?

All models. The daemon never calls a model.

- An agent app that speaks MCP starts `boxfork mcp`.
- A model API with tool calls gets the tools from the tool kit, in the formats of OpenAI-compatible APIs, Anthropic and Gemini.
- A model without tool calls writes code blocks, and the tool kit runs them.

[The tutorial](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md#part-5-give-a-sandbox-to-an-llm) has a recorded run with GLM 5.4.

## What do snapshot and fork do?

A snapshot saves the files of a sandbox. A fork makes new sandboxes from a snapshot.
Prepare an environment one time, then copy it, for example to try ten solutions from the same state.
A fork has the files of the original, but not its running processes.

## Does it run on my cloud?

It runs on each Linux machine that has Docker: AWS, Google Cloud, a GPU cloud or a server in your office.
There are guides for [AWS](https://github.com/mvplab-ai/boxfork/blob/main/docs/aws.md) and [Google Cloud](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md). Nobody did these guides on a real account yet.

## Is it ready for production?

Not yet. boxfork is new.
Tests show each part, but nothing ran on an NVIDIA GPU, on x86_64 or on a cloud account.
[ROADMAP.md](https://github.com/mvplab-ai/boxfork/blob/main/ROADMAP.md) gives each proof that remains.

## How can I help?

Read [CONTRIBUTING.md](https://github.com/mvplab-ai/boxfork/blob/main/CONTRIBUTING.md), then select an issue with the label [`good first issue`](https://github.com/mvplab-ai/boxfork/labels/good%20first%20issue).
A test on a real GPU machine or a real cloud account is also a large help.

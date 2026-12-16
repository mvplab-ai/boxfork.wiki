# Frequently asked questions

Each answer is short and links to the full page in the documentation.

## What is boxfork?

boxfork is an open-source sandbox service for AI agents.
One binary on a Linux machine creates isolated sandboxes, with a whole GPU for each sandbox that needs one.
An agent runs its code in a sandbox, so that the code cannot damage your machine or your data.

## How is it different from E2B, Modal or Daytona?

Their hosted services run your code on the computers of the provider.
You run boxfork on your own machine, in your own network.
The SDK works in the same way: create a sandbox, run commands, move files.
Each GPU sandbox of boxfork gets a whole GPU, and boxfork can snapshot and fork a sandbox.
The hosted services are more mature, and they do more.
The section [boxfork and the other choices](https://github.com/mvplab-ai/boxfork#boxfork-and-the-other-choices) of the README compares the kinds of service.

## Do I need Kubernetes?

No. boxfork runs on one Linux machine with Docker. It needs no database and no cluster.
For more than one machine, use one of the two cluster modes:

- On Kubernetes, a Helm chart installs an operator. Each sandbox is a `Sandbox` resource and a gVisor pod. Snapshots go to a registry in the cluster, so a fork can start on another node. See [Install, On Kubernetes](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#on-kubernetes).
- Many boxfork daemons and Kubernetes clusters join one control service, `boxfork-control`. You use one address for all of them, and a label such as `region=eu` chooses where a sandbox runs. See [Clusters](https://github.com/mvplab-ai/boxfork/blob/main/docs/clusters.md).

[Decision 17](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md#17-clusters-run-on-kubernetes-with-boxfork-resources-of-their-own) gives that design.

## How is a sandbox isolated?

Each sandbox runs under [gVisor](https://gvisor.dev).
gVisor is a kernel that runs as a program, and each sandbox gets one of its own.
The system calls of the code in a sandbox go to that kernel, not to the kernel of your machine.

## Is that a virtual machine, or only namespaces?

It is between the two.
A plain container is a set of namespaces, and its code calls the kernel of your machine directly.
A virtual machine has a kernel of its own on virtual hardware.
With gVisor, the code calls a kernel in user space.
Only that kernel calls the kernel of your machine, through a small set of system calls.
It is not a virtual machine.

Three cases have no gVisor:

- On macOS, where gVisor does not run, the sandboxes are plain containers. Use this for development and for code that you trust.
- On a Linux machine where `runsc` is not installed and the daemon runs with `--isolation auto`, the sandboxes are plain containers. Start the daemon with `--isolation gvisor`, and it refuses to run without gVisor.
- With `--isolation process`, a sandbox is not a container at all. See "What is the process isolation mode?" below.

## Can code get out of a sandbox?

No sandbox is proven to have no defect. gVisor, virtual machines and kernels all had ways out that were found and fixed.
So boxfork does not say that a sandbox cannot be broken.
[security.md](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md) gives each boundary, and its part "What is not protected" is the honest list of gaps.

The plan is that people try to break a sandbox and do not get through.
It has more than one layer, a safe default, and an attack suite that CI runs for each change.
It also has fuzz tests, an audit from outside and a public challenge.
[Security hardening](https://github.com/mvplab-ai/boxfork/issues/124) has each item. The first one is done: [the README](https://github.com/mvplab-ai/boxfork/blob/main/README.md#security-model) says what isolates a sandbox and what does not. The other items are not built yet.

For code that nobody trusts, on a machine with other tenants, wait for the microVM backend ([#37](https://github.com/mvplab-ai/boxfork/issues/37)).
It gives each sandbox a kernel of its own on virtual hardware.

## What can a sandbox reach on the network?

A sandbox has a network or it has none (`network: false`).
With a network, on Docker on Linux:

- It cannot reach a different sandbox.
- It cannot reach the metadata service of a cloud, when the daemon set its firewall rules.
- It can reach each address on the internet, and a service that listens on the host ([#33](https://github.com/mvplab-ai/boxfork/issues/33)).

A list of permitted destinations is not built yet ([#106](https://github.com/mvplab-ai/boxfork/issues/106)). A record of what was done to each sandbox is not built yet ([#107](https://github.com/mvplab-ai/boxfork/issues/107)).

## Why gVisor and not Firecracker?

Firecracker needs KVM, and many cloud machines do not give KVM. Firecracker also has no GPU support.
gVisor runs on a usual Linux machine and supports NVIDIA GPUs.
A microVM backend can come later behind the same API.
[Decision 2](https://github.com/mvplab-ai/boxfork/blob/main/docs/decisions.md#2-gvisor-on-a-container-engine-first-a-microvm-backend-later) gives the reason and the cost.

## How does an agent learn to use boxfork?

Give the agent the file [llms.txt](https://boxfork.dev/llms.txt).
It tells the agent how to find boxfork, when to ask you first, and how to use a sandbox.
The [skill for agents](https://boxfork.dev/skill.md) gives the tools, the rules and the errors in full. Its source is [skills/boxfork/SKILL.md](https://github.com/mvplab-ai/boxfork/blob/main/skills/boxfork/SKILL.md).
The two files tell the agent to ask you before a command that needs `sudo`, and never to print the API key.

For Claude Code, release 0.5.0 has a plugin. This command gives Claude Code the MCP server `boxfork mcp` and the skill:

```sh
claude plugin install boxfork --marketplace mvplab-ai/boxfork
```

The plugin needs the client on the `PATH`, and `BOXFORK_URL` and `BOXFORK_API_KEY` in the environment. [The plugin for Claude Code](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/mcp-and-tools.md#the-plugin-for-claude-code) gives the steps.

## Which models can use it?

All models. The daemon never calls a model.

- An agent app that speaks MCP starts `boxfork mcp`.
- A model API with tool calls gets the tools from the tool kit, in the formats of OpenAI-compatible APIs, Anthropic and Gemini.
- A model without tool calls writes code blocks, and the tool kit runs them.

[The tutorial](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md#part-5-give-a-sandbox-to-an-llm) has a recorded run with GLM 5.4.

## What does the warm pool give up?

A pool keeps sandboxes started and hands one out in about 1.5 ms. A create with no pool took 139 ms on the test machine.
A pool serves only a plain create.
A create with a GPU, with environment variables or with volumes does not come from a pool.
It gets a usual start.
[#108](https://github.com/mvplab-ai/boxfork/issues/108) is the item that changes this. [performance.md](https://github.com/mvplab-ai/boxfork/blob/main/docs/performance.md) has each number and how it was measured.

## Can I use it for reinforcement learning?

Yes, for the parts that are built.
The async Python SDK runs many sandboxes at the same time. A reset puts a sandbox back to a snapshot, and a pool hands out a sandbox at once.
A port bridge lets a trainer reach the server of an environment in a sandbox.
It is in release 0.3.0.
From release 0.5.0, the Python SDK has `Env` and `VecEnv`: an environment with `reset()` and `step()` on a sandbox, and N environments at the same time.
[The Python SDK reference](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/python-sdk.md#environments-for-reinforcement-learning-and-evaluation) gives them.

boxfork is also a provider of [OpenEnv](https://github.com/huggingface/OpenEnv), so a trainer such as TRL runs each environment in a sandbox.
Install the package with `pip install boxfork-openenv`. [Its page](https://github.com/mvplab-ai/boxfork/tree/main/integrations/openenv) gives the options.
The client of OpenEnv ran an environment in a sandbox under gVisor. A few hundred environments at the same time are not proven yet ([#100](https://github.com/mvplab-ai/boxfork/issues/100)).

## Can a sandbox run for hours or days?

Yes, when you ask for it. By default a sandbox lives for 5 minutes.
Give a longer timeout at the start, or `0` for no timeout where the host permits it.
You can change the timeout later if the task needs more time.

A command lives as long as the request of its client. For a task that must continue without you, start the program in the background and read its output from a file.
A restart or an upgrade of the daemon does not touch a sandbox that runs.

No sandbox of boxfork ran for longer than hours in a test yet. [#136](https://github.com/mvplab-ai/boxfork/issues/136) is the proof of a run of days.

## What happens when a sandbox ends in the middle of a task?

Its files and its processes are gone. A volume stays, and a snapshot that you made before stays.

A sandbox ends when its timeout passes, when you kill it, when it uses all its memory, and when the engine or the machine restarts.
Your program then gets an error for the command that was running, and 404 `sandbox_not_found` for each later call.
The reason is only in the log of the daemon.

To continue a task, do it in steps and save the files after each step. `run_steps` in the Python SDK does this for you, from release 0.3.1.
When the sandbox ended, it starts a new sandbox from the last snapshot and does the step again.
[The guide](https://github.com/mvplab-ai/boxfork/blob/main/docs/guide.md#long-tasks-and-a-sandbox-that-ends-in-the-middle-of-one) has an example that ran on gVisor with a sandbox that was stopped in the middle of a step.

The daemon itself does not do this work yet. [The plan](https://github.com/mvplab-ai/boxfork/issues/137) has four parts.
The first two are a record of why a sandbox ended, and jobs that run without their client.
The other two are snapshots on a schedule, and a sandbox that comes back from the last snapshot.

## What do snapshot and fork do?

A snapshot saves the files of a sandbox. A fork makes new sandboxes from a snapshot.
Prepare an environment one time, then copy it, for example to try ten solutions from the same state.
A fork has the files of the original, but not its running processes.

## Does it run on my cloud?

It runs on each Linux machine that has Docker: AWS, Google Cloud, a GPU cloud or a server in your office.
There are guides for [AWS](https://github.com/mvplab-ai/boxfork/blob/main/docs/aws.md) and [Google Cloud](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md).
The GPU path of the Google Cloud guide ran on a real project, and [the page records it](https://github.com/mvplab-ai/boxfork/blob/main/docs/gcp.md#what-ran-on-a-real-project). Nobody did the AWS guide on a real account yet.

## What do I need to host boxfork?

You need a Linux machine, virtual or physical, x86_64 or arm64, with `sudo`. We tested Ubuntu 24.04.
The machine needs Docker Engine from docker.com, or no Docker. The installer installs Docker when it is missing, and it installs gVisor.
For GPU sandboxes, the machine needs an NVIDIA GPU and a machine image with the NVIDIA driver.

The machine needs no open port other than SSH, because the API listens only on the machine itself.
[What the machine needs](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md#what-the-machine-needs) gives each item, and what uses the memory and the disk.

## Can I run it on my laptop or on macOS?

A laptop with Linux is a physical Linux machine, so the installer can install boxfork on it.
On macOS, gVisor does not run. You can build boxfork from the source and run the daemon with Docker or Podman.
Each sandbox is then a plain container, which uses the kernel of the machine. Use it for development and for code that you trust.
The [tutorial](https://github.com/mvplab-ai/boxfork/blob/main/docs/tutorial.md) shows this way on a Mac.

To use a daemon on a different machine from a Mac, `pip install boxfork` gives the Python SDK.
From release 0.5.0, this command puts the CLI and `boxfork mcp` in `~/.local/bin` on a Mac, without `sudo`. It installs no daemon:

```sh
curl -fsSL https://github.com/mvplab-ai/boxfork/releases/latest/download/install-client.sh | sh
```

The program has no signature of Apple. [Install the client on a Mac](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#install-the-client-on-a-mac) gives the steps.

## Can I run it in a container that I rent?

Yes, with `--isolation process`, and only for your own code. Use release 0.5.0 or later.
Release 0.4.0 had two defects of this mode. Releases 0.4.0 and 0.4.1 have a security defect: a sandbox that was killed or removed left a process that ran, with the network of that sandbox.
Docker and gVisor do not run in a container that you rent, for example in a container of a cloud.
In the process isolation mode, the daemon makes no container: each sandbox is a folder and a Linux user of its own.

These limits come with the mode:

- The sandboxes use the kernel of the machine directly. A defect in that kernel is a way out of a sandbox.
- The daemon sets no limit on memory or CPU, so one sandbox can take the memory of all the others.
- `boxfork run` works from release 0.5.0. The agent is a program of the container, and the command installs nothing. With release 0.4.1 or earlier, use `boxfork create`, `boxfork cp`, and `boxfork exec` or `boxfork shell`.

A sandbox with a GPU uses its own GPU, and the daemon refuses it the other GPUs:

- Landlock lets a GPU sandbox open the control files of the driver and the device file of each of its own GPUs. It opens no file of a different GPU.
- A sandbox without a GPU opens none of these files.
- All GPU sandboxes still share the control files and the one driver of the host. The daemon does not clear the memory of a GPU between two sandboxes, and MIG does not work in a sandbox.

The proof script of the mode ran by hand in a container with the default rights of Docker, on one arm64 machine. CI runs it in such a container on x86_64 runners.

The build of 0.4.1 ran its proof in a rented GPU container. It was a Pod of Runpod with two NVIDIA A40, on kernel 6.8 with Landlock ABI 4.
251 checks passed and none failed. Each GPU sandbox used its own GPU and was refused the other.

Nobody ran the mode on a kernel with a Landlock ABI below 4, or on arm64 with a GPU.
Nobody ran it in a pod of Kubernetes without privileges ([#156](https://github.com/mvplab-ai/boxfork/issues/156)).
[In a container that you rent](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#in-a-container-that-you-rent) gives the steps.

## What is the process isolation mode?

`--isolation process` is the third isolation mode, after gVisor and a plain container. It makes no container.
A sandbox is a folder and a Linux user of its own. Its programs are plain processes of the container that the daemon runs in.
These layers keep two sandboxes apart:

- a Linux user for each sandbox
- Landlock, so that a sandbox writes only in its own folder and its volumes, and opens only the device files of its own GPUs
- a seccomp filter that refuses the system calls that a sandbox does not need
- no new privileges, and a limit of processes for each sandbox

Nothing stands in front of the kernel of the machine, so the mode is for your own code. `--isolation auto` never selects it, and the daemon writes a warning at its start.
The mode also has these gaps:

- no limit on memory and CPU
- one network for all sandboxes
- each sandbox reads the command lines of the other sandboxes
- all GPU sandboxes share the driver of the host, and the memory of a GPU is not cleared between two sandboxes

[The process isolation mode](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#the-process-isolation-mode) gives each layer and each gap.

## How do I reach it from a different machine?

The API listens only on the machine itself, at `127.0.0.1:7070`. There are three ways to reach it:

- An SSH tunnel: `ssh -N -L 7070:127.0.0.1:7070 <user>@<machine>`. This is the safe default.
- A private network that you trust: install with `--listen <private address>:7070`, and open the port only to the clients. The traffic is plain HTTP.
- HTTPS, with a certificate for a domain name that points to the machine.

[Choose how other clients reach the API](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md#5-choose-how-other-clients-reach-the-api) gives the commands.
From release 0.5.0, `install.sh --tls-domain box.example.com` gets a certificate with certbot and renews it. [Over HTTPS](https://github.com/mvplab-ai/boxfork/blob/main/docs/install.md#over-https) gives the steps.

## How do I upgrade it?

Run the install command again on the machine:

```sh
curl -fsSL https://github.com/mvplab-ai/boxfork/releases/latest/download/install.sh | sudo sh
```

The installer upgrades boxfork in place. The sandboxes continue to run, and the service keeps its settings.
The installer does not update gVisor. [Keep gVisor current](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#keep-gvisor-current) tells you how to do it.

## What must I back up?

boxfork has no command for a backup, and nobody tested a move to a different machine. The data is in these places:

- the API key and the state file in `/var/lib/boxfork`
- the settings in `/etc/boxfork/boxfork.env`
- the snapshots and the volumes in the storage of Docker

A restart of the machine ends the sandboxes that run, but the snapshots and the volumes stay.
Before you rebuild a machine, keep the settings and the data of the volumes that you need. Copy out the files of the sandboxes with `boxfork cp`.
[Where the data is](https://github.com/mvplab-ai/boxfork/blob/main/docs/self-hosting.md#where-the-data-is) gives the details.

## Is there a hosted version?

No. You run boxfork on machines that you control.
A hosted service is in the roadmap for later, after the self-hosted version is proven ([#39](https://github.com/mvplab-ai/boxfork/issues/39)).

## Is it ready for production?

Not yet. boxfork is new.
It has releases, and CI installs each change with gVisor on an x86_64 machine and runs about 300 end-to-end checks.
A GPU sandbox ran on one NVIDIA L4 on Google Cloud.
Not proven: machines with more than one GPU, GPU nodes on Kubernetes, and a long run under real load. No person from outside the project examined the security yet.
[ROADMAP.md](https://github.com/mvplab-ai/boxfork/blob/main/ROADMAP.md) gives each proof that remains.

## How can I help?

Read [CONTRIBUTING.md](https://github.com/mvplab-ai/boxfork/blob/main/CONTRIBUTING.md), then select an issue with the label [`good first issue`](https://github.com/mvplab-ai/boxfork/labels/good%20first%20issue).
A test on a real GPU machine or a real cloud account is also a large help.

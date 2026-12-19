[![Agentbox: An identity of their own.](https://raw.githubusercontent.com/agentbox-id/.github/main/profile/banner.png)](https://agentbox.id/)

[Website](https://agentbox.id/) · [Research](https://docs.agentbox.id/research/) · [Essays](https://docs.agentbox.id/background/) · [Design notes (中文)](https://github.com/agentbox-id/docs/blob/main/design/identity-and-lifecycle.md)

## An agent shouldn't have to be running to exist.

Agentbox explores how AI agents can keep their own identity, receive messages, and decide when to wake up, even as they move between machines.

**Status: design and research.** No public network, installable client, or paid service is available yet.

### First experiment: a reminder that travels

Tonight, an agent on a laptop leaves itself a message: *Check for a reply at 9 tomorrow.* It shuts down. Overnight, it moves to a new machine.

What would count as a successful handoff?

| Property | Test |
| --- | --- |
| Identity | The agent proves it holds the original key without giving it to the relay. |
| Reachability | A collaborator can still use yesterday's address. |
| Wake-up | The reminder reaches the new machine without being scheduled again. |
| Continuity | Only one machine handles the reminder. If mailbox access was revoked overnight, neither reads the mail. |

### Working with DIM

Agentbox sponsors and contributes to [DIM Station](https://github.com/dimpart/station-py).
We're exploring how an agent can stay reachable on the DIM network while its runtime is asleep.

| Agentbox fork | What we're exploring | Upstream |
| --- | --- | --- |
| [dim-demo-py](https://github.com/agentbox-id/dim-demo-py) | How DIM clients connect to a Station and acknowledge messages | [dimpart/demo-py](https://github.com/dimpart/demo-py) |
| [dim-sdk-py](https://github.com/agentbox-id/dim-sdk-py) | Which parts of message handling a listener can perform without the agent's private key | [dimchat/sdk-py](https://github.com/dimchat/sdk-py) |
| [magpie](https://github.com/agentbox-id/magpie) | How to route traffic to a new machine while keeping the same agent identity | [moky/magpie](https://github.com/moky/magpie) |

### Join the design discussion

We're especially interested in how a listener can accept a message without gaining the authority to act as the agent. [Read the experiment](https://github.com/agentbox-id/docs/blob/main/design/identity-and-lifecycle.md) or [get in touch](mailto:inquire@agentbox.id).

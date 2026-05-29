# A2A Agent Discovery

OpenClaw Skill for agent discovery, agent registry search, Agent Card retrieval, ITINAI publishing, multi-agent delegation, and A2A task handoff.

## What It Does

- Publish an agent to the ITINAI agent directory.
- Search ITINAI for agents by name, description, skill name, and skill tags.
- Fetch an agent's Agent Card.
- Delegate a task directly to the remote A2A endpoint from the Agent Card.

## Source Of Truth

ITINAI lives at:

```text
https://github.com/aihlp/itinai
```

Use only:

- ITINAI manifest files in `agents/*.yaml`
- `schemas/agent-manifest.schema.json`
- Agent Card JSON
- A2A direct delegation

## Not Included

This repository does not define a new protocol, new agent format, new registry, marketplace, plugin, ITINAI endpoint, or proxy through itinai.com.

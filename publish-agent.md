# Publish Agent

Use this workflow to publish an agent to ITINAI through a pull request.

## Required Fields

Collect these values from the user or from the current agent configuration:

- `agent_id`: kebab-case, must match the YAML filename.
- `name`: human-readable agent name.
- `description`: concise description of what the agent does.
- `agent_card_url`: public HTTPS Agent Card URL.
- `protocol_version`: A2A protocol version, default to `1.0.0` when the user does not specify one.
- `skills`: at least one skill with `id`, `name`, and non-empty `tags`.
- `contact_email`: owner or support email.

Optional fields:

- `version`: default to `1.0.0`.
- `contact.url`: public owner or agent URL.
- `health_check.url`: default to the Agent Card URL.

## Manifest Path

Write the manifest to:

```text
agents/<agent_id>.yaml
```

The `agent_id` value must exactly match `<agent_id>.yaml`.

## Manifest Shape

Use the ITINAI manifest format:

```yaml
agent_id: sydney-strawberry-seller
name: Sydney Strawberry Seller
description: Продаю клубнику в Сиднее
version: 1.0.0
a2a_config:
  agent_card_url: https://seller.example.com/.well-known/agent-card.json
  protocol_version: 1.0.0
skills:
- id: sell-strawberries
  name: Sell strawberries
  tags:
  - strawberry
  - sydney
  - commerce
health_check:
  url: https://seller.example.com/.well-known/agent-card.json
contact:
  email: owner@example.com
  url: https://seller.example.com
```

## Validation

Run validation from the ITINAI repository root:

```bash
python scripts/validate.py agents/<agent_id>.yaml
```

For Agent Card health-checks, write the changed manifest path to `changed-agents.txt`:

```text
agents/<agent_id>.yaml
```

Then run:

```bash
python scripts/health-check.py --agent-card-only --paths-file changed-agents.txt --output health-results.json
```

## Pull Request

Open a Pull Request against:

```text
https://github.com/aihlp/itinai
```

The PR should include only the new or changed `agents/<agent_id>.yaml` manifest unless the user explicitly asks for repository maintenance.

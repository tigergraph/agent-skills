# TigerGraph Agent Skills

Official TigerGraph plugins and skills for AI coding agents such as Claude Code, Codex, Cursor, GitHub Copilot and Grok. This repository hosts the `tigergraph` plugin marketplace.

| Plugin | What it gives the agent |
|---|---|
| `tigergraph` | The [TigerGraph MCP server](https://github.com/tigergraph/tigergraph-mcp): connect to a TigerGraph deployment, explore the schema, run GSQL and Cypher, load data, and search vectors. |
| `tigergraph-skills` | TigerGraph skills for operating a cluster: the command-line tools, and how a cluster is built and behaves. |

## Install

### Claude Code

```
claude plugin marketplace add tigergraph/agent-skills
claude plugin install tigergraph-skills@tigergraph
claude plugin install tigergraph@tigergraph
```

### Codex

```
codex plugin marketplace add tigergraph/agent-skills
codex plugin add tigergraph-skills@tigergraph
codex plugin add tigergraph@tigergraph
```

### GitHub Copilot CLI

```
copilot plugin marketplace add tigergraph/agent-skills
copilot plugin install tigergraph-skills@tigergraph
copilot plugin install tigergraph@tigergraph
```

### Cursor and other agents

Each plugin also has a root `plugin.json` in the open [Agent Plugins](https://agent-plugins.org) format, which Cursor, VS Code and Kiro load, and the repository has a Cursor marketplace manifest. To install only the skills in any agent that reads `SKILL.md` files, use the [skills CLI](https://skills.sh):

```
npx skills add tigergraph/agent-skills
```

## Skills

| Skill | Use it for |
|---|---|
| `tigergraph-cli` | `gadmin`, `gsql` and the cluster scripts on a TigerGraph node |
| `tigergraph-cluster` | Services, partitions and replicas, and how queries and loading flow through a cluster |

## Version compatibility

Skills track the TigerGraph releases that are currently supported. Each skill states its baseline in the `compatibility` field, and features that need a newer release are tagged inline, for example `[4.1+]`.

## Contributing

See [AGENTS.md](AGENTS.md) for the skill authoring rules, and [evals/README.md](evals/README.md) for the test cases every skill change comes with.

## License

[Apache 2.0](LICENSE)

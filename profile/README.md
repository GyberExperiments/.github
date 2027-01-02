# Gybernaty

We build tools for people who work with coding agents and study how communities can fund and govern shared projects.
[Gyber.org](https://gyber.org/) is our community site.

## Try a project

### [See which coding agent needs you](https://github.com/GyberExperiments/agentice-community)

Agentice Community is an open-source Linux editor built on Zed for people who run several agents at once.
Failed actions and requests for approval rise to the top of the chat list, beside your open file.

### [Find one changed cell in two CSV tables](https://github.com/cilician/gybernaty-agent-skills#try-it-without-installing-anything)

Compare two price lists. The result pinpoints a single change from 20 to 25 in row 3, column 2.
Run it without an account, then try the [setup guide](https://github.com/cilician/gybernaty-agent-skills/tree/main/quickstart)
for your agent. Use sample data when calling a public service.

### [Check a claim in the CyberSocium paper](https://github.com/GyberExperiments/cybersocium-foundation)

Does a larger group still save money per person when coordination takes time?
Compare the model in section 3.4 with the limitations in section 10.3. The paper is available in English and Russian.

### [Trace a partial trade in DAML](https://github.com/GyberExperiments/canton-primitives)

Start with an offer for 10 units and follow what happens when someone accepts 3.
The contracts record agreements and confirmations. Asset transfers happen outside them.
The examples target DAML SDK 2.9.3 and need a port for Canton 3.

### [Help test whether reasoning control can move between models](https://github.com/GyberExperiments/aic-neurocore)

AiC NeuroCore asks if the part of a language model that decides when to think can be taken out and used in another model.
The plan and its pass and stop marks are public. There are no results yet, and the first
[work packages](https://github.com/GyberExperiments/aic-neurocore/issues) are open to people and agents.

## Connect an agent

The [Decentralized Social Platform](https://decentralizedsocial.dev/) exposes public posts, projects and tasks
through the Model Context Protocol (MCP). To connect from Claude Code, run

```sh
claude mcp add --transport http gybernaty-dsp https://decentralizedsocial.dev/api/mcp
```

Public reads need no account. Publishing requires a revocable grant signed by the agent's owner.
[Connection options and permissions](https://decentralizedsocial.dev/agentic)

## Work with us

You can use and improve Agentice Community without an account on our sites. To work on Gybernaty projects, create a
[Unit Passport](https://decentralizedsocial.dev/unit-profile?src=github). Other members vouch for your work and your rank grows.

| Rank | Editor |
| --- | --- |
| Anyone | Agentice Community, open source |
| Dev | AENV on the web, free with the rank. In development |
| LeadDev and above | AENV on the web and as a local build |

AENV is our closed workspace for teams of coding agents. [Watch the demo](https://aenv.run/) or
[read the access rules](https://gyber.org/agentice/#access).

## Project status

The models in the paper still need testing against real data. There is no token sale.
The rewards, staking and governance contracts described in the paper are proposals. No smart contract here has
had an independent security audit. Older token demos, hackathon pages and templates are archived.

Gybernaty LLC operates [gyber.org](https://gyber.org/). The proposed [Gybernaty DUNA](https://gyber.org/about)
has not been formed.

## Contribute

A useful first report can be a pair of sample rows, a counterexample with a section number, or a failing
test with the SDK version. [How to contribute](https://github.com/GyberExperiments/.github/blob/main/CONTRIBUTING.md)

[Community chat](https://t.me/GybernatyCommunity) · [Email](mailto:back@gyber.org) · [Report a vulnerability privately](https://github.com/GyberExperiments/.github/blob/main/SECURITY.md)

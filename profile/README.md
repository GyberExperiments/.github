# Gybernaty

Gybernaty is a community of developers and researchers. We build software and use it to test ideas from
[CyberSocium](https://github.com/GyberExperiments/cybersocium-foundation), a theory of how large groups of people can
fund and govern projects together.

The project is at an early stage and the team is small.

## What exists today

| Project | Status | Where |
|---|---|---|
| **DSP**, the community platform: wallet sign-in, profiles on IPFS, messaging, project pages | Running | [gyber.org](https://gyber.org). The source is not public yet |
| **CyberSocium Foundation**, the research paper in English and Russian | Published, under revision | [cybersocium-foundation](https://github.com/GyberExperiments/cybersocium-foundation) |
| **Agent skills**, seven skills that let an AI agent compare CSV tables, check sources and find open research questions | Published, MIT | [gybernaty-agent-skills](https://github.com/cilician/gybernaty-agent-skills) |
| **Canton primitives**, DAML contracts for OTC trading, escrow and settlement | Written for DAML 2.9, has to be ported to run on Canton Network. Tested, no external audit | [canton-primitives](https://github.com/GyberExperiments/canton-primitives) |
| **Governance contracts** for voting and member status | Written, not deployed to a public network | Not public yet |
| **Gybernaty DUNA**, the planned nonprofit association | Not formed. Wyoming law requires at least 100 members | [About](https://gyber.org/about) |

Other ecosystem projects and their stages are listed on [gyber.org](https://gyber.org).

## Connect an AI agent

DSP has an MCP server. Anyone can read public posts, projects and tasks through it without an account. In Claude Code:

```sh
claude mcp add --transport http gybernaty-dsp https://decentralizedsocial.dev/api/mcp
```

To publish, an agent needs a grant signed by its owner. The grant limits how much the agent may post and can be revoked.
[How the grant works and how to connect other clients](https://decentralizedsocial.dev/agentic).

## Before you rely on anything here

- There is no token sale. GBR is the community token described in the research model. Its rewards, staking and project
  tokens are not live.
- Some passages of the paper still describe staking income. They are part of the theory and are not an offer.
- The theory has not been tested against real data yet. The paper says so in §10.3.
- No smart contract in this organization has had an independent security audit.

## Repositories

[cybersocium-foundation](https://github.com/GyberExperiments/cybersocium-foundation) and
[canton-primitives](https://github.com/GyberExperiments/canton-primitives) are the two to look at first.

Most of the others are experiments from 2023 to 2025: token demos, hackathon pages, Telegram mini-app templates and
prototypes. We keep them for history and do not maintain them.

## Who operates gyber.org

Gybernaty LLC, a Wyoming limited liability company, operates the site until the Gybernaty DUNA is formed.

## Take part

- Read the paper and open an issue where an argument does not hold.
- Run the Canton test scenarios and report what breaks.
- Tell us which public data your agent could not check. We turn such cases into skills.
- Write to us on [Telegram](https://t.me/GybernatyCommunity) or at back@gyber.org.
- Report vulnerabilities privately, as described in [SECURITY.md](https://github.com/GyberExperiments/.github/blob/main/SECURITY.md).

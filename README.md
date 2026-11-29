# Ranjib Dey

**Systems in practice.** I'm a production engineer at Uber working on reliability, incident management and ML-assisted capacity safety. Outside work I build agentic software-development systems, maintain the open-source [reef-pi](https://reef-pi.github.io) controller, and run my garden like a production service.

The thread through all of it is the same question: what makes a complex system trustworthy? My answer is verification, feedback loops, and clear limits on who (or what) can change what. That applies whether the system is a microservice fleet, a coding agent or a reef tank.

## Now

- **Agentic software development.** I delegate whole implementations to coding agents (Claude Code, Codex, OpenCode) and keep them behind specs, deterministic gates and challenger-model reviews. I benchmark local and frontier models on real repository history, and I measure *verified* completions rather than plausible-looking code.
- **A personal LLM wiki.** This is a knowledge base where every entry tracks its source and carries a privacy label. A small Go CLI (`kg`) lints it and compiles task-specific context packs for agents.
- **reef-pi.** Recently modernized (new design system, Vite, Playwright smoke tests on every frontend PR), mostly through agent-delegated PRs.
- **Overlanding.** I take backcountry trips across California, often around Eastern Sierra geology, and plan them like reliability reviews. That means known vehicle constraints, checked loadouts, live verification of conditions and a fallback for every leg. [Field notes →](https://ranjib.github.io/lanes/field-notes/)

## Writing · [ranjib.github.io](https://ranjib.github.io)

<!-- BLOG-POST-LIST:START -->
- [My First Year of Agentic Software Development](https://ranjib.github.io/posts/one-year-of-agentic-software-development/)
- [From Natural-Language Plans to Executable Work Contracts](https://ranjib.github.io/posts/from-natural-language-plans-to-executable-work-contracts/)
- [Model Routing Is an Engineering Decision](https://ranjib.github.io/posts/model-routing-is-an-engineering-decision/)
- [Context Engineering Evals Remind Me of Infrastructure Testing](https://ranjib.github.io/posts/context-engineering-evaluation-and-infrastructure-testing-lessons/)
- [Gardening With an Operations Mindset](https://ranjib.github.io/posts/gardening-with-an-operations-mindset/)
<!-- BLOG-POST-LIST:END -->

[All posts](https://ranjib.github.io/posts/) · [RSS](https://ranjib.github.io/index.xml)

## Earlier work

- **Chef:** former maintainer, Awesome Community Member / [MVP](https://github.com/chef/chef/blob/main/CHEF_MVPS.md), author of chef-lxc. I worked on infrastructure as code and test-driven operations.
- **PagerDuty:** [go-pagerduty](https://github.com/PagerDuty/go-pagerduty), [blender](https://github.com/PagerDuty/blender), and Consul-based service discovery.
- **Uber:** [Using ML for microservice capacity safety](https://www.uber.com/blog/machine-learning-capacity-safety/), and [a taxonomy of incidents](https://www.infoq.com/presentations/uber-outages/) (ChaosConf). <!-- TODO: add USENIX NSDI 2026 paper link -->
- **reef-pi:** a Raspberry Pi reef-tank controller. It won a Maker Faire Editor's Choice award and has been covered by Make:, Adafruit and the Raspberry Pi Foundation.
- **Talks:** ChefConf, LinuxCon, Agile 2015, ChaosConf, HashiCorp User Group SF and others. Slides are on [Speaker Deck](https://speakerdeck.com/ranjibd).

## Open to

I'd like to collaborate on evals and verification for coding agents, physical computing and IoT, and reliability engineering.

📫 ranjib@linux.com · he/him · Views are my own.

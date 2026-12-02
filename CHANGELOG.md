# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow semantic versioning. Why the
design changed is in [`design/changes/`](design/changes/).

## [Unreleased]

## [0.1.0] - 2026-12-02

### Fixed

- `k8s.alert_rules` on a cluster without the PrometheusRule CRD states `cannot_answer`, as design §5.1
  says, instead of being refused by the gate: connecting leaves a kind the cluster does not serve out of
  the permission matrix (D-022).
- The model capability tests give a reasoning model (qwen3, deepseek-r1, gpt-oss) 1024 tokens to answer,
  so its thinking no longer reads as an empty reply and a false `failed` (D-023; found with qwen3:8b).
- A result too large for a model message keeps its shape: the largest value is cut (the head of a long
  list stays readable) instead of being replaced whole, and cutting always ends; before, a dict of many
  medium values could loop forever, and a Deployment mid-rollout on a real cluster reached the model
  with its pods list omitted. Found by the first run of the cluster suite.

### Removed

- The error `InvalidCase` of the unreleased skeleton (there are no case files in the accepted design).

### Added

- **Playbooks** ([0002](design/changes/0002-small-model-tool-calling.md), piece C). For "is anything
  unused?", "why does it restart?", "what is exposed?" and "what changed?" the model names a playbook while
  framing and K8sHolmes runs its checks itself, through the same gate, before the model gathers; the calls
  carry the playbook's name and what the cluster cannot answer is stated as a limitation.
- **The structured tool mode** ([0002](design/changes/0002-small-model-tool-calling.md), piece B). An
  endpoint's tool mode can be `structured`: each gathering step is two small JSON answers (which
  capability, then its inputs) under the server's schema, repaired once when they are not JSON, so small
  local models no longer send malformed tool calls; `auto` (the default) picks it once the
  structured-replies test passed. The framing's intended capabilities come first. An endpoint can set a
  temperature and a context limit; older results are then shown by their summary and evidence id.
- **Inputs a model can get right** ([0002](design/changes/0002-small-model-tool-calling.md), piece A).
  An invalid capability call is answered in plain text with the field, the accepted fields and the closest
  field or value; `label_selector`, `ns` and kubectl's kind names are accepted, and the call keeps what the
  model sent; the kinds the cluster serves and the inventory's namespaces are offered to the model as
  allowed values and checked; three invalid calls in a row stop gathering with a notice on the page, in
  reports, on the command line and in the event stream; an investigation can be resumed with another
  model. Found when `gpt-oss:20b` spent 12 of 19 calls on refused inputs on a real cluster.
- **Milestone 4: real clusters and documentation** ([0001](design/changes/0001-initial-design.md)). The
  cluster suite reproduces the demo shop on a throwaway kind or minikube cluster and runs the five
  scenarios against it (`uv run pytest -m cluster`); the hosted test runs one real OpenAI-compatible
  endpoint through the capability tests (`-m hosted`); both skip with a reason when their prerequisites
  are missing. User documentation for the command line, setup, capabilities, extensions, records and
  exports, privacy and the demo; four runnable examples under `examples/`, executed by the tests, the
  quickstart against the built wheel alone.
- **Milestone 3: reports and follow-through** ([0001](design/changes/0001-initial-design.md)). Reports are
  built by code from stored records: the live summary, the investigation report, the incident review, the
  reliability and monitoring review and the comparison of two runs; every number is a count of the records
  it names, a regeneration is a new revision, a person's edits keep their byline apart from the generated
  text, downloads are Markdown and JSON, and a view-only share link opens one report without signing in
  until it expires or is revoked. Proposals are made from findings, moved through their states by people
  (K8sHolmes never applies one) and verified by rerunning their capabilities: `verified` only when the
  condition is observed absent, with the evidence before and after side by side. Saved investigations run by
  hand or on a schedule from the server, each run compared with the one before by finding key (new, resolved,
  changed evidence, unchanged counted), a one-line result when nothing changed, and a webhook notification
  carrying the summary and a link. The retention purge runs nightly and removes only what the policy says,
  never anything pinned or referenced, writing what it removed to the audit log. A fixed-evidence model
  comparison concludes with other endpoints on an investigation's stored evidence.
- **Milestone 2: the web interface** ([0001](design/changes/0001-initial-design.md)). `k8sholmes serve`
  runs the interface on the loopback interface: ask a question, watch the steps and calls arrive, read the
  answer first and the findings with their evidence in an inspector, accept a finding as intentional,
  follow up, cancel and resume; browse, scope and test capabilities and read their history; review, edit
  and revoke exceptions and knowledge notes; administer environments, model endpoints (with the capability
  tests), users and grants, retention and the audit log. Every API route checks the session, the role and
  the environment; the first administrator is created from the one-time setup link the server prints.
- **Milestone 1: the engine on records** ([0001](design/changes/0001-initial-design.md)). Investigations
  run from the command line against a Kubernetes environment (through `kubectl`, read-only) or the recorded
  demo: a model you bring (any OpenAI-compatible endpoint, tested for tool calling, streaming and structured
  replies) frames the question, chooses from sixteen built-in capabilities behind a code gate, gathers
  evidence with coverage, and concludes with findings that must cite evidence; accepted exceptions and
  knowledge notes are applied and shown; every step is persisted, and an investigation can be cancelled,
  resumed and followed up. `k8sholmes demo` sets up the demo environment and its offline investigator;
  `investigate`, `capabilities`, `environments` and `export` work; `serve` arrives with milestone 2.
- The design of K8sHolmes, an infrastructure investigation platform, accepted from the owner's brief
  ([0001](design/changes/0001-initial-design.md)); the repository in the shape of the owner's other
  projects: the contributor rules, the Claude Code workflow (skills, hooks, reviewer agents), the GitHub
  workflows, `scripts/check.sh`, and the package skeleton with its typed errors. Nothing of the design is
  implemented yet.

[Unreleased]: https://github.com/bshadmehr98/k8s-holmes/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/bshadmehr98/k8s-holmes/releases/tag/v0.1.0

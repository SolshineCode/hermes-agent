# Send-ready writeup for Tristan Guyot (Nous Research)

Paste-ready for LinkedIn messaging: plain text, no links, no markdown
syntax. Repo and PR are referenced by name only (SolshineCode/hermes-sae,
PR #68543) so nothing renders as a link card.

Length note: the full text below is ~10,400 characters and LinkedIn caps
a message at ~8,000, so send it as two messages. Message 1: everything
through the paragraph ending "...a documented sidecar schema." (~6,900
chars). Message 2: from "HOW THIS RELATES TO NOUS'S OWN INTERPRETABILITY
WORK" to the end (~3,500 chars).

---

Hey Tristan! Here's the writeup as promised — written so you can pass it straight along to the team. Everything referenced (code, captures, reports, and a PDF of this memo) lives in the hermes-sae repo on my GitHub (SolshineCode/hermes-sae), and the plugin it describes is submitted to the Hermes Agent GitHub as PR #68543. Happy to walk through any of it live.

WATCHING A LOCAL MODEL THINK WHILE IT RUNS HERMES AGENT
Caleb DeLeeuw (SolshineCode on GitHub)

WHAT THIS IS

While Hermes Agent runs on a local model, I attach sparse autoencoder (SAE) probes to the model's residual stream and log which learned features fire, per token, as the agent works. An SAE is a learned dictionary that unmixes the model's dense internal activity into individual, human-inspectable features — the approach behind Anthropic's "Towards Monosemanticity" and "Scaling Monosemanticity" work. The transcript tells you what the agent said. The feature trace tells you what the model was doing internally while it said it: what lit up during planning, and what was active in the exact forward pass where a tool call went sideways.

The property that makes this trustworthy is what I call the same-inference invariant: the feature activations come from the same model.generate() call that produced the agent's output. No replay, no second hooked model whose activations might diverge from the ones that actually drove the behavior. One forward pass, two outputs: the tokens, and a readout of the internals that produced them.

This only works because the weights are local. You can't hook the residual stream of an API: a closed model is a black box by construction, and local weights are a glass house the moment you bring instruments. The interpretability story and the local-model story are the same story, which is why I'm bringing it to Nous: an agent stack where "what is my model actually doing" is a first-class, inspectable question feels like a natural extension of what Hermes already is. Goodfire built roughly this as a hosted product (Ember) and then closed it to partners-only earlier this year. Nobody currently offers it in the form your users would actually want: self-hosted and open, wired into the agent loop. My mission with this work is to democratize access to mechanistic interpretability. The pieces are already open — local weights, good pretrained SAE dictionaries on HuggingFace, and Hermes built to run local models — and wiring them together means anyone with their own hardware can see what their model was doing on every agent turn, and debug looping and drift from internal state instead of transcript guesswork.

WHAT RUNS TODAY

Three tiers of evidence; all code, captures, and reports are in the repo.

1. A local model serving as the Hermes Agent model, with live capture. I ran Gemma-4-E2B (4-bit, on a 4 GB laptop GPU) as the acting model for a real Hermes Agent install, through an OpenAI-compatible server that hooks the residual stream inside its own generate() call. Hermes points at it with a stock custom-provider profile — no fork, no patch to Hermes. The SAE is one I trained and published on Hugging Face this spring. Every agent turn produces both the reply Hermes sees and a capture of that exact inference's internals. This run also produced the first concrete diagnostic finding, and it cut in a direction I didn't expect: on a turn where the text looped outright (the same token 96 times), the layer-23 residual stream did NOT reach a fixed point, while across all fifteen captured turns the trajectory sat in a soft low-diversity attractor that the transcript cannot see at all. A transcript monitor and an activation monitor disagree in both directions — which is exactly the argument for capturing both.

2. SAE feature separability at 27B scale. On a bigger rig (Qwen3.5-27B in fp16 across two used Tesla M40s — under $200 of GPU), I ran multi-step agentic labeling workloads through the same hooked-serving path, with SAE probes at five layers (dictionary width 81,920 per layer). On a 181-turn trace split between two scenario pools, 37-44% of features that fire in at least 20 turns survive Benjamini-Hochberg FDR at alpha 0.05 as discriminators between the pools, at every probed layer. The strongest signatures are presence-only: features that fire on every turn of one condition and on zero turns of the other.

3. Anyone can replicate the pipeline on a CPU in one command. The hardware above is what I happened to have, not what's required. The same capture path runs on gpt2-small and Qwen2.5-0.5B with publicly released SAEs, no GPU, and the same-inference invariant is verified end to end on both the 27B GPU path and the CPU path, including byte-identical generation between engine-direct and HTTP-server modes.

One note on rigor: an earlier version of my statistics pipeline had real flaws, and I had it adversarially audited before trusting it. The audit is public in the repo, and the current analyzers are the post-audit redesign.

THE HERMES AGENT PLUGIN AND ITS DASHBOARD (PR #68543)

The PR adds sae_trace, an opt-in observability plugin that follows the same read-only observer contract as the bundled Langfuse plugin. It correlates each Hermes agent turn with the feature-trace records the SAE-hooked server emits (three explicit confidence tiers: request id, then session id, then time window) and writes a per-session interpretability sidecar in JSONL. Stdlib-only, zero new dependencies, fail-open everywhere, 35-test suite, and the sidecar schema is documented as a vendor-neutral interface contract, so any OpenAI-compatible server that emits it works, not just mine. It runs either bundled under plugins/observability/ or standalone from ~/.hermes/plugins/, whichever adoption path the team prefers.

The PR also ships the part users will actually look at: a zero-install session dashboard. It's a single self-contained dashboard.html you open straight from disk — no server, no build step, no network access. It renders the session's agent turns with their per-turn match confidence, a detail panel of the top SAE features per layer with activation bars and same-inference provenance, and a session-level table of the strongest features across the whole run. Click "Follow live" and pick the trace file once, and the page re-reads it every two seconds as the plugin appends turns — you can watch your model's internals while the agent is still working. Typing /sae dashboard inside any Hermes session prints where everything is. (For research-grade full-dictionary captures, the hermes-sae repo carries a second static dashboard that renders top features per layer and a token-by-feature activation heatmap across all 81,920 entries.)

The design principle throughout: Hermes stays untouched. The model side is a serving wrapper, the agent side is a read-only observer plugin, and the contract between them is a documented sidecar schema.

HOW THIS RELATES TO NOUS'S OWN INTERPRETABILITY WORK

I've read Nightwing's neuron-steering post carefully and want to engage its argument directly. Contrastive Neuron Attribution deliberately avoids SAEs because training them is expensive and noisy, and for intervention at high steering strengths that tradeoff makes sense. This project sits on the other side of the same coin and dodges the training-cost objection: it consumes pretrained open SAEs rather than requiring anyone to train new ones. Goodfire's open-sourced SAEs for Llama-3.1-8B-Instruct and Llama-3.3-70B-Instruct are directly loadable by this probe, and since the Hermes model line shares the Llama base family, an obvious experiment is whether those dictionaries transfer usefully to Hermes checkpoints under fine-tuning. If they do, Hermes users get named-feature internals for their own models at zero training cost. If they don't, that's a publishable negative result about SAE transfer, found on consumer hardware.

The two approaches also compose in the direction I care about most. My roadmap ends at steering: catch a bad internal state live — looping, off-task drift — and nudge the model back on task mid-run. CNA is a credible steering backend for exactly that closed loop, with the SAE trace as the trigger and CNA neuron sets as the actuator. Read with one method, act with the other. I'd genuinely like to explore that with whoever did the neural-steering work.

WHAT'S ESTABLISHED AND WHAT ISN'T

Established: same-inference capture at 27B scale and on CPU; a local model serving a real Hermes Agent install with per-turn capture; SAE features separating scenario conditions at FDR 0.05 across all probed layers; a model-, SAE-format-, and hardware-agnostic pipeline.

Not established, stated plainly: whether the separability signal reflects the specific behavior under study or broader contextual differences between the scenario pools (the matched-pair test that disentangles this is pre-registered and next in queue); probe overhead in tokens per second (measurement scheduled); any steering result at all, at any scale; SAE dictionary transfer to Hermes checkpoints. A feature trace is evidence about what a model is doing, not proof, and I won't present it as a safety guarantee.

WHAT I'M OFFERING

1. The repo, MIT-licensed: serving layer, probe, analyzers, reports, and a one-command CPU replication.

2. The sae_trace plugin, submitted as PR #68543 and equally workable as a standalone community plugin — whichever fits the team's preference.

3. A demo on a Hermes model: Hermes 4 plus an open Llama SAE under Hermes Agent is the experiment I most want to run next, shaped around whatever the team would find most useful.

4. Collaboration on failure modes: the Nous team knows better than anyone what actually goes wrong in long Hermes runs. A shortlist of "behaviors you wish you could see coming" would directly pick which features I label and track first, and would define the acceptance tests for the eventual steering loop.

Powerful AI in the hands of the many should include the ability to see inside it. Hermes already gives people sovereignty over their weights and their agent. This adds the missing layer: knowing what those weights are doing while the agent runs, on your own machine, answerable to no one. That capability shouldn't live behind an enterprise contract, and after this week it doesn't have to. I'd love the team's read on where it would be most useful.

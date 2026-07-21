# LinkedIn message for Tristan Guyot (Nous Research)

Short cover message with links; attach `nous/Hermes-SAE-Writeup.pdf` from
the hermes-sae repo (regenerated after the light dashboard edit to
`nous/WRITEUP.md`).

---

Hey Tristan! Here's the writeup as promised — PDF attached so it's easy to forward. The one-paragraph version: while Hermes Agent runs on a local model, I hook SAE probes into the model's residual stream and log which features fire on every agent turn, from the same forward pass that produced the agent's output — a faithful live readout of what the model is doing internally while it works.

The concrete piece for the team is a PR to Hermes Agent: an opt-in, read-only observability plugin (same observer contract as the bundled Langfuse plugin, stdlib-only, 35 tests) that writes a per-session trace of which SAE features fired on each agent turn, plus a zero-install session dashboard — a single self-contained HTML page that shows each turn's top features per layer and follows the trace live while the agent runs:
https://github.com/NousResearch/hermes-agent/pull/68543

Everything else — the serving layer, the captures and stats reports, a one-command CPU replication, and this same writeup with clickable links — lives here:
https://github.com/SolshineCode/hermes-sae
Writeup: https://github.com/SolshineCode/hermes-sae/blob/main/nous/WRITEUP.md

Would love the team's read on where this would be most useful, and I'm happy to walk through any of it live. Thanks for passing it along!

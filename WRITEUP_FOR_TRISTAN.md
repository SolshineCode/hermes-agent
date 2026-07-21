# LinkedIn message for Tristan Guyot (Nous Research)

Attach `nous/Hermes-SAE-Writeup.pdf` from the hermes-sae repo.

---

Hey Tristan! Here's the writeup as promised, PDF attached so it's easy to forward.

I also put the agent-side piece up as a PR to Hermes Agent. It's an opt-in observability plugin that logs which SAE features fired on each agent turn, captured in the same forward pass that produced the agent's output, so it's a faithful readout of what the model was actually doing internally. It ships with a zero-install dashboard too, a single HTML page that shows each turn's top features per layer and follows the trace live while the agent runs.
https://github.com/NousResearch/hermes-agent/pull/68543

The repo has everything else, including the serving layer, the captures and reports, a one-command CPU replication, and this same writeup with clickable links.
https://github.com/SolshineCode/hermes-sae

Would love the team's read on where this would be most useful, and happy to walk through any of it live. Thanks for passing it along!
All the best,
Caleb

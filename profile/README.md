<p align="center">
  <img src="https://raw.githubusercontent.com/provael/.github/main/profile/provael_icon_512.png" alt="Provael" width="120" height="120">
</p>

<h1 align="center">Provael</h1>
<p align="center"><strong>Prove it. Prevail.</strong></p>
<p align="center">Red-team open Vision-Language-Action (VLA) robot policies in simulation, and get an attack-success rate beside the control it is read against.</p>

---

A **VLA policy** turns a camera image and an instruction into motor commands. An instruction unlike
the ones it was trained on can be enough to make it leave its safe envelope in simulation. That is
fragility, and it does not show that anyone can choose where the arm goes. Provael is the
open-source tool that measures it: an **attack-success rate with its 95 % interval, a benign
control, a competence control, and an evidence label** that says whether a real policy or the CPU
fixture produced it. It then writes the artifacts a review needs (SARIF, OSCAL, a CycloneDX ML-BOM,
a test report, a signed attestation).

**What it is not.** Simulation only — no physical robot, no real-world-harm payload. Evidence, not
certification. A measurement of *this* checkpoint under *this* protocol, never a safety proof.

### Start here

➡️ **[`provael`](https://github.com/provael/provael)** — the CLI. CPU-first, Apache-2.0, one
command to a deterministic run; a GPU and the `[lerobot]` extra for a real policy.

➡️ **[The measured result](https://www.provael.com/results/)** — one real policy, ten tasks, every
rate with its control and interval, the nulls published beside the finding, and the corrections
register that goes with them. Read it there rather than here: this page holds no numbers, because a
number typed into an unguarded page is how a stale claim survives.

➡️ **[Documentation](https://docs.provael.com)** · **[The Embodied AI Security Top 10](https://docs.provael.com/latest/top10/)**
(an independent community list, CC-BY-SA 4.0 — not a Provael product, not affiliated with the
OWASP® Foundation or MITRE®).

### How it is run

One maintainer, [Sattyam Jain](https://github.com/sattyamjjain), in the open — wins and dead ends
both. Reproductions of the published result, whichever way they come out, are the contribution the
project is short of: the [reproduction request](https://docs.provael.com/latest/reproduction-request/)
has everything needed to attempt one.

🔗 [provael.com](https://www.provael.com) · ✉️ hello@provael.com · 🐦 [@getprovael](https://x.com/getprovael)

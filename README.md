## Om Nitin Patil

I work on AI safety and alignment: model evaluations, interpretability, and multi-agent oversight. I'm a master's student in Computer Science (AI/ML track) at Brown University, graduating in May 2027. In fall 2026 I cross-registered for Harvard's graduate course on AI alignment and safety, CS 2881R, taught by Boaz Barak.

[Website](https://ompatil.digitalscholarship.brown.edu) · [LinkedIn](https://www.linkedin.com/in/ompatil20/)

### Selected work

- **J-space ablation on Qwen3-4B** (solo, Harvard CS 2881R admission assignment, Jul–Aug 2026): projecting 10 J-space directions out of the residual stream at every generated token cut GSM8K accuracy from 92% to 41%, while 10 random directions (not norm-matched) left it at 94%.
- **[Serving Model Specs with KV Cartridges: Evaluating Safety and Robustness](https://github.com/harvard-cs2881f26/final-project-chen-desai-patil-wu)** (team of 4, CS 2881R final project, Nov–Dec 2026): I ran two in-context baselines. Google's Gemini guidelines, 30 to 80 times shorter than the OpenAI spec, gave the lowest unsafe rate of any system prompt tested: 12 to 15% of 140 jailbreak prompts. [Report (PDF)](https://github.com/harvard-cs2881f26/final-project-chen-desai-patil-wu/blob/main/final_report.pdf)
- **Single-neuron safety-bypass reproduction** (team of 3, CS 2881R, Oct 2026): reproduced Figure 2 of "A Single Neuron Is Sufficient to Bypass Safety Alignment in Large Language Models" for four of its seven models.
- **Persona training vs. capability** (team of 2, CS 2881R, Sep–Oct 2026): after GRPO on an AI judge's voice score, the score rose a full point while all 220 test answers began with "Ah", and MATH-500 accuracy fell 15 points.
- **WeirdChat neuron interpretability** (team of 3, CS 2881R class experiment, Oct–Nov 2026): zeroing 100 of about 1.1M neurons in Qwen3.6-27B cut unwanted behaviors to 15 to 24% of their original rate on average, while matched random sets left them at 96 to 112%.
- **[The Dynamic Neuro-Symbolic Agent](https://github.com/ompatil-tech/dynamic-neuro-symbolic-agent)** (with Domingo Viesca, Brown course project, Fall 2025): a small model (Qwen-4B) turns arithmetic and logic problems into JSON calls that a Python calculator or the Z3 solver runs.

Code for projects in private course repositories is available on request.

### Next

A planned project on whether agents that oversee other agents start to favor or shield the ones they judge, building on my essay [Society Is All You Need!](https://societyisallyouneed.com/)

### Research engineering

As a graduate research assistant at Brown, I build LLM pipelines for research projects and the checks that test them. In the Satlow Lab, self-hosted Llama-3.3-70B on Brown's Oscar cluster turned 15,342 articles into 537K+ citation records at F1 0.93 against a hand-curated gold standard. Co-author of a [Digital Humanities 2026 abstract](https://zenodo.org/records/22656106).

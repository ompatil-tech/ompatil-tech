## Om Nitin Patil

I work on AI safety and alignment: model evaluations, interpretability, and multi-agent oversight. I'm a master's student in Computer Science (AI/ML track) at Brown University, graduating in May 2027. In fall 2026 I cross-registered for Harvard's graduate course on AI alignment and safety, CS 2881R, taught by Boaz Barak. Before Brown, I spent two years at NICE Actimize diagnosing failures in the financial crime prevention and fraud detection platforms that Fortune 500 banks use.

[Website](https://ompatil.digitalscholarship.brown.edu) · [LinkedIn](https://www.linkedin.com/in/ompatil20/)

### Selected work

- **[J-space ablation on Qwen3-4B](https://github.com/ompatil-tech/cs2881-hw0)** (solo, Harvard CS 2881R admission assignment, Jul–Aug 2026): projecting 10 J-space directions out of the residual stream at every generated token cut GSM8K accuracy from 92% to 41%, mostly through repetition loops. Ten random directions left it at 94%, and a norm-matched control is next. [Report (PDF)](https://github.com/ompatil-tech/cs2881-hw0/blob/main/report.pdf)
- **[Serving Model Specs with KV Cartridges: Evaluating Safety and Robustness](https://github.com/harvard-cs2881f26/final-project-chen-desai-patil-wu)** (team of 4, CS 2881R final project, Nov–Dec 2026): I ran the Gemini-guidelines baseline. Google's Gemini guidelines, 30 to 80 times shorter than the OpenAI spec, gave the lowest unsafe rate of five prompt setups: 12 to 15% of 140 jailbreak prompts. [Report (PDF)](https://github.com/harvard-cs2881f26/final-project-chen-desai-patil-wu/blob/main/final_report.pdf)
- **Evaluation awareness in Qwen3.8-27B** (team of 3, CS 2881R, Nov 2026): an AI judge marked 15 of 290 answers as aware of a test, 12 of them only in the model's reasoning. I labeled 75 answers by hand and flagged a weak spot in our rubric: it counted "this might be a test" as aware.
- **Single-neuron safety-bypass reproduction** (team of 3, CS 2881R, Oct 2026): reproduced Figure 2 of "A Single Neuron Is Sufficient to Bypass Safety Alignment in Large Language Models" on four models. 15 of our 16 attack success rates came within 5 points of the paper's.
- **Persona training vs. capability** (team of 2, CS 2881R, Sep–Oct 2026): after GRPO on an AI judge's voice score, a second judge's score rose a full point while all 220 test answers began with "Ah", and MATH-500 accuracy fell 15 points.
- **WeirdChat neuron interpretability** (team of 3, CS 2881R class experiment, Oct–Nov 2026): I compared four ways to pick which neurons to zero in Qwen3.6-27B. Zeroing 100 of about 1.1M cut unwanted behaviors to 15 to 24% of their original rate on average, while matched random sets left them at 96 to 112%.
- **[The Dynamic Neuro-Symbolic Agent](https://github.com/ompatil-tech/dynamic-neuro-symbolic-agent)** (with Domingo Viesca, Brown course project, Fall 2025): a small model (Qwen-4B) turns arithmetic and logic problems into JSON calls that a Python calculator or the Z3 solver runs.

Code for projects in private course repositories is available on request.

### Next

A planned project on whether agents that oversee other agents start to favor or shield the ones they judge, building on my essay [Society Is All You Need!](https://societyisallyouneed.com/)

### Research engineering

As a graduate research assistant at Brown, I build LLM pipelines for research projects and the checks that test them. In the Satlow Lab, self-hosted Llama-3.3-70B on Brown's Oscar cluster turned 15,342 articles into 537K+ citation records. For its gold set, I provided the articles and the task list, a subject expert on the team labeled 660 citations by hand, and I measured the pipeline against them (F1 0.93 on author and title, with an AI judge settling disagreements). Second author of a [Digital Humanities 2026 abstract](https://zenodo.org/records/22656106) ("Mapping a Discipline: Building a Citation Network for Jewish Studies through AI-Assisted Extraction", pp. 346-347)

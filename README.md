# Embodied AI Daily Papers

Website: [Embodied AI Daily Papers](https://ipplab.github.io/embodied-ai-daily-papers/)

Daily embodied AI papers from Hugging Face, with paper summaries and reading slides.

- **Daily papers:** Browse weekly on the website or by month below; expand a summary to read more.
- **Popular papers:** Papers featured in the last 7 or 30 days, ranked by cumulative Hugging Face upvotes, with up to 12 papers per period.
- **Paper links:** English and Chinese slides, the arXiv paper, author code when available, and the Hugging Face discussion.

## Daily Papers — November 2026


Dates refer to the first Hugging Face daily listing. Each paper appears once in the monthly archive.


### November 30, 2026

**ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37854_slides.en.pdf?v=4cfe8ace057d1244>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37854_slides.pdf?v=4bf375317a1954b6>) · [arXiv](<https://arxiv.org/abs/2611.37854>) · [Code](<https://github.com/GalaxyGeneralRobotics/ALV>) · [HF](<https://huggingface.co/papers/2611.37854>)

<details>
<summary>Summary</summary>

\*\*ALV reverses the conventional VLA route: it first learns a four-stream residual VQ action space using only action data that has been verified by whole-body trackers as genuinely executable; it then trains a language-conditioned flow-matching DiT on this space, which can replan while executing; finally, it connects this backbone to vision and post-trains it with a small amount of teleoperation data. The resulting humanoid policy almost never falls across various trackers, under pushes, and over long horizons, follows instructions better when they are switched mid-execution, and, as a VLA initialization, is clearly stronger than random initialization.\*\*

</details>

**LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.en.pdf?v=4cb710b2e259f495>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.pdf?v=c541fc233e680422>) · [arXiv](<https://arxiv.org/abs/2611.37375>) · [Code](<https://github.com/LightDecision/lightdecision-1>) · [HF](<https://huggingface.co/papers/2611.37375>)

<details>
<summary>Summary</summary>

\*\*LightDecision-1 adds a "decision head" on top of a Qwen3.5 multimodal backbone: the image and question are encoded only once, each natural-language option follows its own parallel branch after the shared prefix, and the options are then compared against each other through two layers of set attention without positional encoding, so a single forward pass outputs a probability distribution over all options, and changing the order of the options does not change the result. Training has two steps: first SFT, then RLCD, the latter being a binary-feedback reinforcement learning method based on strictly proper scoring rules with unbiased gradient estimates, used to calibrate the probabilities. The 27B version surpasses existing decision models and GPT-5.5 (with reasoning turned off) on interactive tasks such as GameWorld and EmbodiedBench, with sub-second latency.\*\*

</details>

**LEAP: Lean as Policy for Verifiable Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36564_slides.en.pdf?v=ac3bdf8e828a136a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36564_slides.pdf?v=e4fe3b0efc4048c3>) · [arXiv](<https://arxiv.org/abs/2611.36564>) · [Code](<https://github.com/WeichenFan/LEAP>) · [HF](<https://huggingface.co/papers/2611.36564>)

<details>
<summary>Summary</summary>

Instead of having the model directly output a single action, LEAP has a language-model agent use Lean 4 to write out the task's \*\*feasible action set\*\* on top of a library of physical laws (three types of constraints: goal, physics, and embodiment; perceptual uncertainties are represented as intervals, and user preferences are placed separately into the objective function). A model-free solver then selects one action from the set, which is verified before execution using exact interval arithmetic (optionally with Lean kernel theorems). Following this "first define the valid actions, then pick one" approach, the same Claude Opus 5.5 raises its success rate on LIBERO-PRO from 48.0% to 95.0%, reaches 73.8% on RoboDojo, and reaches 90.1% on RoboCasa365.

</details>

**SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36361_slides.en.pdf?v=e7ecb22419ecd28d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36361_slides.pdf?v=2ee15d7c0046f613>) · [arXiv](<https://arxiv.org/abs/2611.36361>) · Code · [HF](<https://huggingface.co/papers/2611.36361>)

<details>
<summary>Summary</summary>

SAVE-WAM borrows the idea of "speculative decoding" from large models, treating the action chunks generated in advance by asynchronous inference as drafts. During execution, after a new observation is obtained, a single flow vector field evaluation suffices to check whether the subsequent action segment is still usable; if it fails, the remaining actions are discarded and replanning occurs. In this way, without training, open-loop asynchronous execution is turned into closed-loop execution: while staying close to the success rate of synchronous execution, the number of actions executable per inference is increased by up to 1.97x, and real-robot end-to-end speedup reaches up to 1.55x.

</details>

**StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36203_slides.en.pdf?v=03e6e2531593a550>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36203_slides.pdf?v=096915335265b92d>) · [arXiv](<https://arxiv.org/abs/2611.36203>) · [Code](<https://github.com/stereohand/StereoHand>) · [HF](<https://huggingface.co/papers/2611.36203>)

<details>
<summary>Summary</summary>

\*\*StereoHand has a frozen geometric foundation model (Pi3) serve two purposes at once: first, fusing stereo matching features to regress metric-scale MANO hands in the camera coordinate frame; second, outputting dense matching descriptors to drive stereo SLAM with a fixed-baseline constraint (local rig BA + global BA + loop closure). Combined, the two recover metric, globally consistent world-frame hand motion from egocentric stereo video. On EgoSuite, camera ATE drops from DROID-SLAM's 11.08 cm to 1.07 cm, and on GenHumanEgo, absolute joint error drops from the strongest monocular baseline's 45.83 mm to 16.24 mm.\*\*

</details>

**Endogenous and Exogenous Memory for World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35690_slides.en.pdf?v=dd5769ac55a88b12>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35690_slides.pdf?v=6254588ca0359ec9>) · [arXiv](<https://arxiv.org/abs/2611.35690>) · [Code](<https://github.com/PAWTeam-EAI/em-wam>) · [HF](<https://huggingface.co/papers/2611.35690>)

<details>
<summary>Summary</summary>

EM-WAM requires no additional supervision: it uses a gated decay signal to select keyframes to retain, and uses prediction error to store unexpected events in an event bank and modulate actions. It reaches 58.8% on RMBench-Dynamic and 81.7% on RMBench, and succeeds in 57 of 60 real-robot trials.

</details>

**VideoCoS: When Do Executable World States Help Video Reasoning and Generation?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35375_slides.en.pdf?v=5ede8e867039a730>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35375_slides.pdf?v=937048e56c195435>) · [arXiv](<https://arxiv.org/abs/2611.35375>) · [Code](<https://github.com/Yui010206/VideoCoS-code>) · [HF](<https://huggingface.co/papers/2611.35375>)

<details>
<summary>Summary</summary>

The paper first reconstructs a video, combined with perceptual priors, into a reusable Blender scene program (an "executable world state"), and then has an agent that cannot see the original video complete 7 categories of video reasoning and generation tasks by querying (reading) or editing and simulating (writing) this program. The conclusion is: for tasks involving explicit 3D geometric operations (hypothetical viewpoints, novel-view rendering, rigid-body placement and planning), this code state is clearly helpful; for tasks that require combining multiple noisy estimates (such as object appearance order and counting), or that depend on physical and appearance realism (hands, fluids, photorealistic quality), it is actually worse than looking at the video directly. The authors therefore advocate building hybrid "code + diffusion" world models.

</details>

**EponaX: Recipes for Training and Deploying World-Action Models in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.en.pdf?v=d49e2991645935be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.pdf?v=dc71625835c8cd3f>) · [arXiv](<https://arxiv.org/abs/2611.35081>) · [Code](<https://github.com/GarlicBa/EponaX>) · [HF](<https://huggingface.co/papers/2611.35081>)

<details>
<summary>Summary</summary>

EponaX takes high-definition front-view, compressed surround-view, and language-aligned navigation as inputs; during training it supervises the backbone with long-horizon future prediction, and during deployment TrajLoop reads features layer by layer to generate trajectories. It leads on NAVSIM single-sample results and completed about 240 km at 10Hz on a real vehicle in Shanghai.

</details>

**WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34043_slides.en.pdf?v=2e8284c8ca6a3c13>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34043_slides.pdf?v=3e35435ae2aee725>) · [arXiv](<https://arxiv.org/abs/2611.34043>) · Code · [HF](<https://huggingface.co/papers/2611.34043>)

<details>
<summary>Summary</summary>

\*\*With only 1 human demonstration, WISER-RL lets a frozen large model (GPT-6-Astra) take over operation whenever the diffusion policy is "unsure," helping it collect successful experience (wake); it then uses imitation learning with "conflict-aware reweighting" plus offline RL to distill this experience back into a small DiT diffusion policy (sleep). After several alternating wake-sleep rounds, online PPO is performed, and in the end, on 6 LIBERO tasks and 2 real-robot tasks, the policy achieves 100% success on all of them when executing independently without relying on GPT.\*\*

</details>

**Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33560_slides.en.pdf?v=238984c206d0bf8a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33560_slides.pdf?v=f2187dd91b8a5a3d>) · [arXiv](<https://arxiv.org/abs/2611.33560>) · [Code](<https://github.com/lmsdss/Skeptic>) · [HF](<https://huggingface.co/papers/2611.33560>)

<details>
<summary>Summary</summary>

When small models perform robot skill discovery, they often misjudge "I failed to do it" as "this is physically impossible." Skeptic does not train the model and changes only two things: first, it organizes depth maps and proprioception into an event log with source labels, telling the agent what effect each action actually produced; second, a skill is admitted into the shared library only if its source program has actually succeeded on development seeds. With frozen weights and an unchanged program revision budget, Qwen3.8-27B's success rate on 80 LIBERO-Pro tasks rises from 63.4% to 78.3% (+14.9 percentage points), and on 7 Robosuite tasks from 35.3% to 47.0% (+11.7). The number of tasks per campaign with "false impossibility" judgments drops from 19.5 to 8.5.

</details>

**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32016_slides.en.pdf?v=fcf76ebae0ae7b38>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32016_slides.pdf?v=bd2610c92c96efa6>) · [arXiv](<https://arxiv.org/abs/2611.32016>) · [Code](<https://github.com/aim-uofa/RoboHarness-RL>) · [HF](<https://huggingface.co/papers/2611.32016>)

<details>
<summary>Summary</summary>

\*\*First SFT is performed on successful demonstrations from GPT-6 Astra, then training continues with multi-turn GRPO that looks only at task success or failure. This pipeline tunes only the 9B Qwen3.5 VLM, using neither a VLA nor a world-action model, and lets it manipulate the robot directly through perception, planning, and action tool calls. Combined with a lightweight harness (LiteHarness) that uses hierarchical memory to compress the context to about half, the success rate rises from 31.2% to 44.0% on RoboTwin 2.0 and from 57.8% to 73.3% on LIBERO-Pro. Untrained randomized scenes also rise from 26.4% to 38.0%. RL mainly reduces the model's "spinning in place" style of repeated calls and makes it better at switching approaches when it encounters failure feedback.\*\*

</details>

**LeanWAM: Learning Latent World Action Models from Frozen Video Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31740_slides.en.pdf?v=ddfc7674d956ec74>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31740_slides.pdf?v=55dd434415f9f887>) · [arXiv](<https://arxiv.org/abs/2611.31740>) · [Code](<https://github.com/shaolonl-16/LeanWAM-code>) · [HF](<https://huggingface.co/papers/2611.31740>)

<details>
<summary>Summary</summary>

\*\*LeanWAM first uses a 32-token "predictive code" to drive a frozen video generation model (Cosmos-Predict2.5-2B), compressing the video prior into this compact representation with the help of four kinds of supervision: action, RGB, semantics, and geometry; it then distills the predictive code, together with "world tokens" read out from the video model's hidden states, into a 1.4B lightweight policy. At deployment the video model is no longer needed; it surpasses VLA and WAM baselines on LIBERO / LIBERO-Plus / RoboTwin 2.0, and each action chunk takes only 25.1 ms (A100).\*\*

</details>

**SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29912_slides.en.pdf?v=6f6902c15a1d7d75>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29912_slides.pdf?v=b1074c0bf15e8d76>) · [arXiv](<https://arxiv.org/abs/2611.29912>) · [Code](<https://github.com/zju3dv/SuperNav>) · [HF](<https://huggingface.co/papers/2611.29912>)

<details>
<summary>Summary</summary>

SuperNav-1.5 lets a large-model agent choose for itself where to place "memory pins" (name, description, fact records, plus SLAM pose) on a 2D SLAM occupancy grid map, complemented by automatically generated "unvisited region descriptions," relocalization in which the agent first points out the rough region and then geometric matching is performed, and an A\* geometric navigation tool. In this way, semantic memory can be turned directly into executable routes, markedly shortening paths in multi-goal, demand-driven, and cross-session navigation (with the largest gains in SPL): multi-goal SPL rises from 0.139 to 0.249, and demand-driven navigation SPL rises from 0.180 to 0.387.

</details>

**RoboScope Kit: Unified Interfaces for Fast and Scalable Embodied-AI Evaluation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.03850_slides.en.pdf?v=1983c18be9111aa9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.03850_slides.pdf?v=68ce1c0aae61852a>) · [arXiv](<https://arxiv.org/abs/2611.03850>) · [Code](<https://github.com/MINT-SJTU/RoboScope-Kit>) · [HF](<https://huggingface.co/papers/2611.03850>)

<details>
<summary>Summary</summary>

RoboScope Kit lets models and benchmarks each be integrated just once, separates simulation from inference and tunes parameters automatically, skips rendering that chunked policies do not read, and preserves native evaluation and scoring; LIBERO-Long is sped up 6.2x and RoboTwin 13.2–15.8x, with results consistent with the official ones.

</details>

### November 27, 2026

**Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32238_slides.en.pdf?v=e2427bb36fc55005>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32238_slides.pdf?v=797554232e84c916>) · [arXiv](<https://arxiv.org/abs/2611.32238>) · Code · [HF](<https://huggingface.co/papers/2611.32238>)

<details>
<summary>Summary</summary>

This paper shapes wide and explicit handoff boundaries for the policy through contact-segment training and retraining on its own successful trajectories, and progressively extends them toward earlier stages of the task. On RoboTwin 2.0 randomized scenes, the success rate is 98.4%, 26.4 percentage points higher than the strongest baseline; API cost is reduced by 41.3%, and time consumption is reduced by 37.5%.

</details>

### November 26, 2026

**Real2SimLab: A Unified Platform for Real-to-Simulation Transfer**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34849_slides.en.pdf?v=26371d7217298b74>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34849_slides.pdf?v=f418b7c3246c3f34>) · [arXiv](<https://arxiv.org/abs/2611.34849>) · [Code](<https://github.com/Real2SimHub/Real2SimLab>) · [HF](<https://huggingface.co/papers/2611.34849>)

<details>
<summary>Summary</summary>

\*\*Real2SimLab makes "the runnable simulation program a method hands over" the sole interface between methods and benchmarks: the program is frozen first, then re-run offline, and then scored with each benchmark's own official scorer. This way, evaluating N methods on M benchmarks requires only N+M integrations rather than N×M. The platform also comes with a contamination-proof, reward-annotated training data pipeline, as well as Awesome-Real2Sim, a research map covering about 300 papers. However, this is purely a platform/infrastructure paper: it does not compare methods against one another, and no model has yet been trained using this pipeline.\*\*

</details>

**HOG-WAM: Improving Visual Robustness through Future Gradient Prediction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34811_slides.en.pdf?v=4995c844b69ea333>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34811_slides.pdf?v=1fc76ce37e39e5e0>) · [arXiv](<https://arxiv.org/abs/2611.34811>) · [Code](<https://github.com/iPPLab/HOG-WAM>) · [HF](<https://huggingface.co/papers/2611.34811>)

<details>
<summary>Summary</summary>

HOG-WAM builds on "world-action models" such as FastWAM by adding, during training, an extra HOG DiT branch used only in training, which reads RGB features via asymmetric attention to predict the \*\*histogram of oriented gradients (HOG) of future frames\*\*. This deterministic structural supervision in turn shapes the RGB representation used for control; at inference the entire branch is removed outright, leaving the architecture and parameter count unchanged. In terms of results, the improvement is most pronounced in noise robustness: 78.86%-&gt;82.86% under RoboTwin mixed noise, and 74.14%-&gt;78.89% under LIBERO Plus sensor noise. The gains are larger on a real Franka robot, where average success rate rises from 40%-&gt;59% without noise and from 17%-&gt;24% with noise.

</details>

**SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34750_slides.en.pdf?v=b145fa3cbb514391>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34750_slides.pdf?v=e3bb6645f81c2331>) · [arXiv](<https://arxiv.org/abs/2611.34750>) · Code · [HF](<https://huggingface.co/papers/2611.34750>)

<details>
<summary>Summary</summary>

\*\*The authors first find that most human teleoperation data can be compressed into a small number of end-effector keyposes connected by straight lines, and based on this propose SOLVE, a training-free agentic policy: in each call, a multimodal LLM writes out a sequence of (no more than 5) absolute 6-DoF end-effector keyposes, which are handed to a motion planner for execution; it then uses "sparse pixel 3D queries" to ground these poses, and "merged-then-frozen experience rules" for self-improvement. As a result, it surpasses all leaderboard methods on RoboDojo (74.5%), RoboLab (84.5%), and RoboTwin 2.0 (94.8%); on a real robot, its zero-shot success rate across 16 tasks is 88%, and each episode costs only $1.7 on average, 12 times cheaper than step-by-step-control LLM agents.\*\*

</details>

**RoboEvo^2: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34675_slides.en.pdf?v=e4fe4557b1ab2302>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34675_slides.pdf?v=d010e892d3b9f505>) · [arXiv](<https://arxiv.org/abs/2611.34675>) · [Code](<https://github.com/kaiknower/RoboEvo2>) · [HF](<https://huggingface.co/papers/2611.34675>)

<details>
<summary>Summary</summary>

\*\*RoboEvo² builds a loop driven by the failures of the current VLA policy. On one side is a "coding-agent harness": it repairs each failure along three parallel routes (pure code / code + demonstrations / code + policy calls), then distills the repairs into skills, memory, and routing. On the other side is the neural policy: through SFT and counterfactual preference distillation (CPD) based on "same-start success/failure contrasts," it internalizes these repairs as its own capabilities. The two evolve in alternation. Without adding human demonstrations, the standalone policy success rate on LIBERO-PRO rises from 11.0% to 84.1% (hybrid execution 30.4%-&gt;90.5%), while the API cost per round drops from $430 to $99.\*\*

</details>

**DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34671_slides.en.pdf?v=86d139f29afebfde>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34671_slides.pdf?v=47e204076a43eab3>) · [arXiv](<https://arxiv.org/abs/2611.34671>) · [Code](<https://github.com/RobbinW/DemoFoundry>) · [HF](<https://huggingface.co/papers/2611.34671>)

<details>
<summary>Summary</summary>

\*\*DemoFoundry generates "motion" and "appearance" separately: a coding agent (GPT-6 Astra) reconstructs geometry from a single scene reference image and writes a control program, running it in physics simulation to produce "proxy videos" with precise action labels; then a video model fine-tuned on 1,884 pairs of "real-simulation aligned videos" renders the proxy videos into photorealistic observations. This makes it possible to create training data without human demonstrations for the target task: a policy trained on only 50 synthetic demonstrations approaches the performance of one trained on 50 real-robot demonstrations (π0.5 mean success rate 60.0% vs 62.2%), and mixing them with real-robot data raises it to 82.2%.\*\*

</details>

**AIRIS: Benchmarking Social Embodied Intelligence in Egocentric Streaming Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34347_slides.en.pdf?v=be42e9081d5f007c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34347_slides.pdf?v=c9fb151e046a575c>) · [arXiv](<https://arxiv.org/abs/2611.34347>) · [Code](<https://github.com/AIRIS-bench/AIRIS>) · [HF](<https://huggingface.co/papers/2611.34347>)

<details>
<summary>Summary</summary>

AIRIS is an egocentric, causal, streaming video benchmark. It breaks "social embodied intelligence" down into a time-anchored chain: Attention -&gt; Intention -&gt; Reaction -&gt; Interaction evaluation, with 8,000 questions in total. Tests on 45 models show that existing VLMs are good at "understanding" social cues but do not "wait until there is enough evidence before making a judgment": when the conditions for a judgment are not yet met, 26%-51% of queries preemptively guess an intention. They also cannot jointly get right "whether to intervene, in what manner, and how exactly to do it," with joint accuracy no higher than 14.7%.

</details>

**Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33925_slides.en.pdf?v=e6739c933fdeda0c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33925_slides.pdf?v=298b5f4f0d1df0f4>) · [arXiv](<https://arxiv.org/abs/2611.33925>) · [Code](<https://github.com/aim-uofa/WorldReforge>) · [HF](<https://huggingface.co/papers/2611.33925>)

<details>
<summary>Summary</summary>

When grasps fail (objects get pushed, tipped over, or slip), existing action-conditioned robot world models predict object motion barely better than a static baseline that "copies the first frame." The authors perturb grasps in simulation to generate 62k failure and success trajectories with physical ground truth (the Reforge dataset), and add two auxiliary losses with zero inference overhead during training: interaction-area reconstruction (IA) and cross-frame surface-point correspondence (SC). On Cosmos3 Nano, object trajectory error is reduced by 28.2%, by 35.0% on unseen objects, and the outcome-difference error for paired actions is reduced by 43.3%; there is also a small transfer benefit on real videos.

</details>

**iMFPO: Improving Mean Flow Policy Optimization with Drift-Aware Velocity Alignment for Embodied Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33922_slides.en.pdf?v=7ff822ae169b64be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33922_slides.pdf?v=c6f2c43feb815594>) · [arXiv](<https://arxiv.org/abs/2611.33922>) · [Code](<https://github.com/AIGeeksGroup/iMFPO>) · [HF](<https://huggingface.co/papers/2611.33922>)

<details>
<summary>Summary</summary>

iMFPO uses an interval-conditioned shared actor to unify instantaneous velocity regression and one-step generation, combined with online RL based on the iMF residual ratio and PPO teacher distillation. On four robots, 1 step matches 64-step RFPO, and Go2 latency drops from 15.57 to 0.41 ms, but the gain over one-step baselines is small.

</details>

**SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33915_slides.en.pdf?v=dbbe9508369b8577>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33915_slides.pdf?v=d18c9a3ff1e3b615>) · [arXiv](<https://arxiv.org/abs/2611.33915>) · [Code](<https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation>) · [HF](<https://huggingface.co/papers/2611.33915>)

<details>
<summary>Summary</summary>

SEEK lets a robot agent based on a general-purpose multimodal large model accumulate "execution knowledge" across attempts while keeping the model parameters unchanged: a persistent "action-effect evidence base" (PAEB) records what effect each action produced under what conditions, including failed ones; a self-revisable programmatic policy (SEPP) writes the manipulation as executable code that decides actions based on the current observation. For scenarios the code can cover, the model is not called; when the code cannot cover them, the model revises the code based on the evidence. On 42 RoboDojo tasks, the average score rises from 27.0 to 54.4; after switching to GPT-6.2 Astra, it rises from 49.6 to 80.1 on 34 tasks, with 77.6% fewer model requests.

</details>

**DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33579_slides.en.pdf?v=a866554db7f9cb5d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33579_slides.pdf?v=f7d8c84487b3ff12>) · [arXiv](<https://arxiv.org/abs/2611.33579>) · [Code](<https://github.com/wongyun-yu/DexEngine>) · [HF](<https://huggingface.co/papers/2611.33579>)

<details>
<summary>Summary</summary>

DexEngine's approach is: before physics simulation, find for each human hand-object demonstration segment a "scene placement reachable by the arm" and a continuous arm IK trajectory, then use a residual reinforcement learning policy, which outputs residuals in wrist space and resets the arm back to this reference trajectory at random starting points, to perform physical correction in batches. From 9 human datasets, it generates physically executable data for 4 dexterous hands x the dual-arm RB-Y1, totaling 65,000 trajectories (116 h) and 325,000 episodes (578 h). Policies trained on this data are far better than those trained on purely kinematic replay data, and using it for mid-training further improves performance both in simulation and on real robots.

</details>

**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.en.pdf?v=4793ba93c90afa7a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.pdf?v=41cbb2e2d6fd70aa>) · [arXiv](<https://arxiv.org/abs/2611.33144>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.33144>)

<details>
<summary>Summary</summary>

PyRUA-Dex uses no demonstration data at all. A coding agent driven by GPT-6 Astra works in simulation: first, 8 agents explore in parallel and distill a staged Python program; then, using "per-stage success rate," it locates the weakest stage and repairs the stages one by one over a large number of randomized layouts. The final result is a frozen programmatic policy that does not call a large model at test time. It scores 72.9 on Bench2Dex, a new SOTA, and reaches an 81.0% success rate under the fully randomized setting of DexJoCo, outperforming all demonstration-trained policies on both benchmarks. On a real robot with two 22-degree-of-freedom dexterous hands, it can play the piano and write calligraphy with a brush, and it can learn a new piece of music in as little as about 30 minutes.

</details>

**ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33143_slides.en.pdf?v=f7c7d1f489994b8b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33143_slides.pdf?v=27750e53f3dfd044>) · [arXiv](<https://arxiv.org/abs/2611.33143>) · [Code](<https://github.com/rxjfighting/ROAM-Bench>) · [HF](<https://huggingface.co/papers/2611.33143>)

<details>
<summary>Summary</summary>

ROAM-Bench builds 27 indoor scenes and 250 manually verified active-exploration tasks in Isaac Sim, and uses simulator ground truth to \*\*judge two things separately\*\*: whether the answer (or final scene state) is correct (A), and whether the things that should have been seen were seen and the interactions that should have been performed were performed (N). Only when both are satisfied does it count as strict success (T = A AND N). The result is that the strongest VLM (GPT-6-astra) achieves a T of 69.2%, versus 84% for humans. The paper also finds two complementary types of failure: one is "answering correctly but without completing the required exploration," and the other is "seeing all the evidence yet still judging incorrectly."

</details>

**Simulator-as-Proxy World Model for Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32786_slides.en.pdf?v=0500630a83f10a9e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32786_slides.pdf?v=96c72e568929bfca>) · [arXiv](<https://arxiv.org/abs/2611.32786>) · [Code](<https://github.com/TingtingLiao/SimPWM>) · [HF](<https://huggingface.co/papers/2611.32786>)

<details>
<summary>Summary</summary>

Using only the first frame and the action sequence, SimPWM first "computes" how the robot arm and the grasped object move in a rule-based point-cloud simulator with no trainable parameters, then has a video model render this simulated imagery into a realistic video, while also outputting the simulated states. This allows the authors, for the first time, to use perturbations such as freezing the object or keeping the gripper from closing to test "whether the video actually follows what the proxy depicts." The conclusion is: all three video backbones follow the rendered robot arm; but object states are followed only by backbones such as MiniMax-H3 whose priors lean toward the reference video, while LTX-2.3 mainly relies on the arm motion to "imagine" the grasp on its own.

</details>

**OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32473_slides.en.pdf?v=355df349dba6246b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32473_slides.pdf?v=122afd08810a072a>) · [arXiv](<https://arxiv.org/abs/2611.32473>) · [Code](<https://github.com/cszhilu1998/OmniPersist>) · [HF](<https://huggingface.co/papers/2611.32473>)

<details>
<summary>Summary</summary>

\*\*OmniPersist generates both an ordinary perspective video and a low-frame-rate 360° panoramic video within the same video diffusion model, linking the two streams with GeoAnch (exchanging features at the same moment according to geometric correspondence) and TemComp (aggregating features across adjacent moments). When the camera turns away, off-screen pedestrians and vehicles keep moving on the panoramic canvas, so when the camera turns back they do not "change appearance" or disappear. Based on Wan2.2-5B, under both camera-control approaches, CameraCtrl and UCPE, this design comprehensively outperforms the respective baselines across 14 metrics.\*\*

</details>

**GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32335_slides.en.pdf?v=15b30b64c0ee4be4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32335_slides.pdf?v=aff1bf86ade6d434>) · [arXiv](<https://arxiv.org/abs/2611.32335>) · [Code](<https://github.com/InSAI-Lab/GOLD-SLAM>) · [HF](<https://huggingface.co/papers/2611.32335>)

<details>
<summary>Summary</summary>

\*\*Building on a FAST-LIVO2-style error-state filtering front end and a Gaussian-LIC2-style Gaussian back end, GOLD-SLAM unifies the entire tracking and mapping pipeline under spherical (ERP) projection. It does three things: in the "blind zones" of the panorama without LiDAR coverage, it uses visual bearing constraints to supplement pose estimation; it initializes Gaussians using LiDAR-measured depth plus panoramic monocular depth (DAP); and it uses depth-aware insertion/pruning (DAEP) to fix the problems of newly appearing surfaces being occluded and floaters appearing during incremental mapping. Ultimately, on 4 public datasets and the self-collected drone dataset WHOLE, its depth error is the lowest across the board and its rendering quality leads in most cases; its localization accuracy is roughly on par with FAST-LIVO2, with smaller drift in corridor, weak-geometry, and highly dynamic scenes.\*\*

</details>

**CARE-3D: Reinforcement Learning for Evidence Grounded Agentic Reasoning in Situated 3D Scenes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29969_slides.en.pdf?v=97a6bb8f5430b10c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29969_slides.pdf?v=da64233ad66f8a7f>) · [arXiv](<https://arxiv.org/abs/2611.29969>) · [Code](<https://github.com/xiaoqian-UQ/CARE-3D>) · [HF](<https://huggingface.co/papers/2611.29969>)

<details>
<summary>Summary</summary>

CARE-3D uses GRPO after SFT to train a question-answering agent that calls 3D grounding tools. It adds two modifications: first, \*\*CARE\*\*, which masks out the returned evidence and measures how much the likelihood of the ground-truth answer drops, using this as the evidence reward; second, \*\*GCS\*\*, which supplements each group of rollouts with two additional rollouts using the least-used tools, ensuring that all tools get explored. As a result, the model becomes better at "picking the right evidence and answering based on the evidence." With Qwen3-VL-4B as the backbone, MSQA Overall rises from 58.1 under SFT to 65.7, and Beacon3D Case/Obj. rises from 59.6/21.2 to 64.5/25.7.

</details>

**Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.en.pdf?v=c7986c53b8125259>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.pdf?v=ad2611ab24ac4c41>) · [arXiv](<https://arxiv.org/abs/2611.28732>) · Code · [HF](<https://huggingface.co/papers/2611.28732>)

<details>
<summary>Summary</summary>

\*\*Entangle uses "video-to-video" generation to convert existing robot recordings into human-hand versions in bulk, producing human-robot paired data aligned frame by frame in time. On this basis, it trains a world-action model (WAM) that concatenates human demonstration videos and robot observations along the time axis, and adds an "intra-task contrastive" InfoNCE loss. As a result, without any parameter updates, the robot can execute tasks never seen during training just by watching a single human video: on 7 unseen RoboTwin tasks it achieves a 69.5% success rate, 22.6 points higher than Zero-WAM; on 6 unseen tasks on the real Astribot S1 robot it averages 83.5/100. The model also shows a certain degree of transfer ability to changed layouts and changed tools (for example, using a banana as a broom).\*\*

</details>

### November 25, 2026

**Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33010_slides.en.pdf?v=df0c4a38b763fac2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33010_slides.pdf?v=7334424657218e76>) · [arXiv](<https://arxiv.org/abs/2611.33010>) · [Code](<https://github.com/iPPLab/robodojo-mirror>) · [HF](<https://huggingface.co/papers/2611.33010>)

<details>
<summary>Summary</summary>

RoboDojo-Mirror only adds a mirror to the scene, yet the success rates of all 5 robot manipulation policies drop, with average decreases of 10.8-56.7 percentage points; a matte-panel control shows that most failures are unrelated to collisions and instead come from treating the reflection as the target or mislocalizing the real object, and the same holds on real robots.

</details>

**ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32649_slides.en.pdf?v=d58ecfa4d7436a74>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32649_slides.pdf?v=464d244502ac1e46>) · [arXiv](<https://arxiv.org/abs/2611.32649>) · [Code](<https://github.com/ICLWorld/ICLWorld>) · [HF](<https://huggingface.co/papers/2611.32649>)

<details>
<summary>Summary</summary>

ICLWorld uses 30 self-built environments, 630 self-recorded demonstrations, and 160 "counterintuitive rule" tasks (each task has 3 rule versions) to examine, under a unified GUI interface called UIverse, the in-context learning abilities of the same set of frontier agents on computers and on robots. The results show that the strongest model achieves about 80% success on computer tasks but only about 27% on robot tasks. The models can almost always correctly state what the rule is, yet often fail to carry it out, so the bottleneck lies in execution, not in understanding.

</details>

**ReFocus: Progress-Guided Adaptive Practice for Long-Horizon Robotic Manipulation Reinforcement Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32639_slides.en.pdf?v=25648abe7f0d76f0>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32639_slides.pdf?v=d694d6cf6e89aa2e>) · [arXiv](<https://arxiv.org/abs/2611.32639>) · [Code](<https://github.com/ReFocus-Robotics/ReFocus>) · [HF](<https://huggingface.co/papers/2611.32639>)

<details>
<summary>Summary</summary>

ReFocus decomposes long-horizon manipulation tasks into a DAG of subtasks and assigns progress rewards under the rule that "each stage receives an equal share of the reward"; it then has an LLM scheduler use the progress records to identify the stages where the policy repeatedly gets stuck, restores from simulation snapshots to near those stages for focused practice (Local RL), and alternates this with full-task training (Global RL). In this way, on π0.5, the LIBERO-Long success rate rises from 90.6% to 97.8% and RoboCasa365 rises from 39.3% to 51.3%; on a real robot, the BreadBaker task rises from 30% to 95%.

</details>

**LookAnything: A Foundation Model for Holistic Gaze Following**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32351_slides.en.pdf?v=a34ef66a42a4ee2d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32351_slides.pdf?v=ffafd40dca74b248>) · [arXiv](<https://arxiv.org/abs/2611.32351>) · [Code](<https://github.com/Look-Anything/LookAnything>) · [HF](<https://huggingface.co/papers/2611.32351>)

<details>
<summary>Summary</summary>

\*\*The authors first unify 8 scattered gaze datasets into 311,000 question-answer pairs, forming the HoliGaze corpus and evaluation set covering 9 types of gaze tasks; they then add three groups of learnable "gaze prior queries" to Qwen3-VL-2B, which during training are given auxiliary supervision from scene depth, head masks, and target heatmaps, respectively. As a result, a 2B model no longer needs external inputs such as head crops or depth maps, and can answer "who is looking at what" questions with points, boxes, heatmaps, or text: on the self-built evaluation it leads 33 zero-shot VLMs by a large margin, and on 5 traditional gaze-following benchmarks its average L2 is also better than that of specialized models.\*\*

</details>

**Clinical3D-Bench: Evaluating and Improving Spatial Intelligence of Multimodal LLMs in Hospital Environments**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32094_slides.en.pdf?v=375d3d9af23ae9fd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.32094_slides.pdf?v=221f2b3b23cf6338>) · [arXiv](<https://arxiv.org/abs/2611.32094>) · Code · [HF](<https://huggingface.co/papers/2611.32094>)

<details>
<summary>Summary</summary>

The authors generate hospital wards in simulation according to hospital design guidelines, compute the answers directly from the 3D scenes, and build Clinical3D-Bench (3,368 questions) and a training set, Clinical3D-45K. Evaluating 35 MLLMs on it, they find that zero-shot models are only slightly better than a baseline that "memorizes the answer distribution," and on questions such as "the patient's left and right" they commonly mirror-reverse left and right. They also find that when 3D is fed to the model as input, the model basically does not use it. The authors therefore propose GeoJeV: the MLLM uses its own hidden states to select 3D computation primitives, and the computed evidence is added directly to each option's score, achieving the highest accuracy (75.7%, versus 79.0% for physicians).

</details>

**ACAP: Asynchronous Coding Agents for Efficient Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.en.pdf?v=8a3797f81bdef988>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.pdf?v=654b1e2520c5b424>) · [arXiv](<https://arxiv.org/abs/2611.31205>) · Code · [HF](<https://huggingface.co/papers/2611.31205>)

<details>
<summary>Summary</summary>

\*\*ACAP has a single robot controlled jointly by multiple persistent coding agents: each "member" agent is responsible for one control group (such as one arm plus its gripper, or the torso plus the base), and each one asynchronously observes, reasons, writes code, and executes it; a "hyper-agent" (also the lead) assigns tasks, arranges dependencies, and, when tight coordination is needed, takes back control and operates multiple arms simultaneously itself. Across 72 real-robot rollouts covering 25 task/platform settings, ACAP reduces average task completion time by 28.2% compared with the single-agent Direct baseline. On collaborative tasks, it is also clearly better than Fixed Delegation, in which control is permanently handed over to the members.\*\*

</details>

**Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30963_slides.en.pdf?v=e0e7984b40447650>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30963_slides.pdf?v=d1ca7b63122644ce>) · [arXiv](<https://arxiv.org/abs/2611.30963>) · [Code](<https://github.com/anson2333/ForesightForcing>) · [HF](<https://huggingface.co/papers/2611.30963>)

<details>
<summary>Summary</summary>

F² adds to a World Action Model (ImageWAM) a set of "spatial change queries" Z\_Δ that correspond one-to-one with image patches. During training, a frozen VGGT extracts 3D features from the current frame and a future frame, and their per-patch difference after optical-flow alignment serves as the supervision target; during inference, Z\_Δ is predicted from only the current observation, the instruction, and the proprioceptive state, and is then passed to the action expert to generate actions. This costs about 4% more inference time and in return yields an average of 95.01% on RoboTwin 2.0 Full (SOTA), 84.5% on LIBERO-Plus, and an average of 85.8% across six real-robot tasks.

</details>

**LeadVLA: Learning Follower-Aware Route Execution for Robot Leading**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30149_slides.en.pdf?v=9b1748b11297db50>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30149_slides.pdf?v=12b4a02954956588>) · [arXiv](<https://arxiv.org/abs/2611.30149>) · [Code](<https://github.com/louiszengCN/LeadVLA_CODE>) · [HF](<https://huggingface.co/papers/2611.30149>)

<details>
<summary>Summary</summary>

\*\*Rather than having a VLA directly output an entire trajectory, LeadVLA takes the given route as a fixed, non-learnable Path reference and learns only two things: a scalar Pace (how fast to move along the route and whether to stop) and a set of local Residuals (formation corrections and avoidance); it also adds roughly 4 million samples of synthetic data based on Unreal Engine (LeadInfra) and a closed-loop benchmark of 108 episodes (LeadBench). Among robot policies, it achieves the highest overall task success rate (39.6%) and can also transfer zero-shot, without fine-tuning, to a real Unitree G1 robot, but it still falls far short of human-level performance (about 86%).\*\*

</details>

**S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28649_slides.en.pdf?v=aa74ce23b14ab342>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28649_slides.pdf?v=fac99a7df5a82691>) · [arXiv](<https://arxiv.org/abs/2611.28649>) · [Code](<https://github.com/KANABOON1/S-Mind>) · [HF](<https://huggingface.co/papers/2611.28649>)

<details>
<summary>Summary</summary>

S-Mind inserts a small set of "spatial tokens" into the sequence of a multimodal large model. During training, these tokens are supervised with 3D geometry so that they first fuse multiple views into a 3D scene in a single shared coordinate frame; during inference, each time a new viewpoint is declared, the model re-outputs this set of tokens, which is supervised to represent "what the same scene looks like from that viewpoint." In this way, the two capabilities of multi-view fusion and viewpoint transformation are internalized into the Qwen3.5 backbone, and the 4B/9B models reach averages of 72.83%/74.03% across four spatial benchmarks, comparable to frontier general-purpose models such as GPT-6-Astra and Claude-Opus-5.5. No external tools are called during inference, making it about 100 times faster than tool-based agents.

</details>

**Point Dynamics as Proxy for Robotic World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25946_slides.en.pdf?v=bb7d85ea909d314c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25946_slides.pdf?v=6b9bc04bad66483f>) · [arXiv](<https://arxiv.org/abs/2611.25946>) · Code · [HF](<https://huggingface.co/papers/2611.25946>)

<details>
<summary>Summary</summary>

This paper splits a robot world model into two steps: first, a learned 3D point dynamics model (PointWorld) computes how scene points move under robot actions ("simulation"); then these points are rendered into pixel-aligned proxy videos and handed to a video diffusion model to generate realistic frames ("rendering"). On DROID, compared with conditioning that only renders the robot into the frame, object motion error is reduced by 8.6% (Wan2.2) and 6.2% (Ctrl-World), and by 8.1% on a real dual-arm robot, with image quality unaffected; moreover, the generated videos follow the simulation results, so the more accurate the simulation, the more accurate the video, and editing point trajectories can change the video content.

</details>

**LoopedWAM: Looped World Action Models for Elastic Inference**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25595_slides.en.pdf?v=7ec2e3232b12fd8d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25595_slides.pdf?v=48ba58ee4fb4d9b6>) · [arXiv](<https://arxiv.org/abs/2611.25595>) · [Code](<https://github.com/anhdao69/LoopedWAM>) · [HF](<https://huggingface.co/papers/2611.25595>)

<details>
<summary>Summary</summary>

LoopedWAM has both the video expert and the action expert of a world action model (WAM) "store 12 blocks and loop them to run 30 layers," compressing the policy parameters to 0.58B (peak GPU memory is 1/7.4 that of Fast-WAM) while matching the accuracy of the roughly 6B Fast-WAM; it then uses "elastic self-distillation" to train a single checkpoint that, at deployment, allows freely choosing the number of action loops K\_a and the number of sampling steps N, trading off speed between 24.7 and 86.2 ms, while the LIBERO success rate varies only between 95.2% and 96.2%.

</details>

### November 24, 2026

**Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.en.pdf?v=e4c12c69ecca8775>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.pdf?v=30409e46b4ab120d>) · [arXiv](<https://arxiv.org/abs/2611.31201>) · [Code](<https://github.com/DravenALG/Embo-Harness>) · [HF](<https://huggingface.co/papers/2611.31201>)

<details>
<summary>Summary</summary>

The authors have frontier multimodal large models such as GPT-6-Astra act directly as robot policies, and run controlled, factor-by-factor ablations of the harness (prompting, planning, action execution, tool use). From this they distill a recipe: xhigh reasoning, 640x360 dual-view images, absolute EEF coordinates, fixed 8-step chunks, a short multi-action-sequence tool, plus having the large model correct the actions proposed by a VLA. This recipe reaches an 83.3% success rate on RoboLab-120, 26.2 percentage points higher than the strongest baseline. The authors further argue that the large model's manipulation ability comes mainly from \*\*spatial target estimation\*\*, rather than from the ability to generate low-level joint or trajectory actions.

</details>

**WeaveVLA: 3D Relational Grounding for Vision-Language-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31126_slides.en.pdf?v=17fcfa10ed65dbef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31126_slides.pdf?v=86bab43658a1bcc6>) · [arXiv](<https://arxiv.org/abs/2611.31126>) · [Code](<https://github.com/Kingzein/WeaveVLA>) · [HF](<https://huggingface.co/papers/2611.31126>)

<details>
<summary>Summary</summary>

WeaveVLA is a plug-in module that can be attached to existing VLAs. It builds a \*\*sparse 3D relational graph\*\* around task-relevant objects, the gripper TCP, and nearby reference objects, assigns a \*\*GRU memory\*\* to each "entity-pair" edge that is continuously updated with observations, and then uses a Q-Former to compress the entire graph into 16 relation tokens passed to the action expert. It yields improvements on both the StarVLA-GR00T and π0.5 backbones: the average LIBERO success rate exceeds 98%, the LIBERO-Plus zero-shot robustness test rises from 74.9% to 82.0% (StarVLA-GR00T backbone), and the real-robot OOD average success rate rises from 33.3% to 53.3%.

</details>

**RUIBench: What Makes a Good Robot-Use Interface?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31115_slides.en.pdf?v=82a3c860f0784a1d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31115_slides.pdf?v=43aeb049be0e1ee2>) · [arXiv](<https://arxiv.org/abs/2611.31115>) · [Code](<https://github.com/showlab/RUIBench>) · [HF](<https://huggingface.co/papers/2611.31115>)

<details>
<summary>Summary</summary>

\*\*With the same model and the same task, merely swapping the "robot-use interface" (RUI, i.e., what actions the agent can issue and how those actions are organized and executed) makes Claude Code's success rate vary between 45% and 81%, a range far larger than the gap between two frontier models. Based on this, the paper proposes that a good RUI should "eliminate unnecessary decisions while preserving necessary feedback"; it also points out that agents commonly exhibit a "verification gap": declaring completion even when they have clearly failed.\*\*

</details>

**ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31053_slides.en.pdf?v=ebd6c7f5ac1240fe>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31053_slides.pdf?v=848c4e0f63fe1342>) · [arXiv](<https://arxiv.org/abs/2611.31053>) · [Code](<https://github.com/xuyicheng-zju/ReWeave>) · [HF](<https://huggingface.co/papers/2611.31053>)

<details>
<summary>Summary</summary>

ReWeave does not update any policy weights. It has an outer LLM agent induce from interaction a \*\*revisable physical task topology\*\* (milestones, preconditions, evidence, code); after each revision, all historical trials are re-scored under the new topology, and the results guide the search over the harness (context C / workflow W / control loop L); the "causal units" verified in each expert task are retrieved according to unmet preconditions and merged into a compact shared harness. Ultimately, the LIBERO-PRO success rate rises from 89.00% to 98.75%, RoboDojo from 25.50% to 58.25%, and transfer to unseen tasks from 41.3% to 51.3%, reaching 75.0% after continual learning.

</details>

**WorldLeague: Benchmarking Physical Agency**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.en.pdf?v=818c3ccc9ded286c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.pdf?v=2b5726befa6c8747>) · [arXiv](<https://arxiv.org/abs/2611.30989>) · [Code](<https://github.com/xyangzhou/WorldLeague>) · [HF](<https://huggingface.co/papers/2611.30989>)

<details>
<summary>Summary</summary>

WorldLeague uses 60 simulated robot tasks to score three classes of systems, VLMs, VLAs, and WAMs, uniformly along 6 capability dimensions: the score only considers whether the robot's trajectory actually achieves the physical goal. Even the strongest system, Claude Fable 5.2, obtains only 28.58/100 on the Interactive Score, completing 13/60 tasks; among episodes in which a VLM answered all the final-state questions correctly, 71.8% received a physical manipulation score of 0. In other words, there is a wide gap between "understanding and answering correctly" and "actually getting it done".

</details>

**GlanceNav: Efficient Vision-and-Language Navigation with Streaming Memory and Counterfactual Rewind**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30900_slides.en.pdf?v=ebfdc5cf5b4a2f02>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30900_slides.pdf?v=42e684937916b6c3>) · [arXiv](<https://arxiv.org/abs/2611.30900>) · [Code](<https://github.com/GlanceNav/GlanceNav>) · [HF](<https://huggingface.co/papers/2611.30900>)

<details>
<summary>Summary</summary>

GlanceNav uses a constant-size streaming memory in a hybrid MLLM so that each frame is encoded only once, at 104 milliseconds per step, and leverages memory snapshots for counterfactual-rewind reinforcement learning; its 4B model, trained without external data, achieves success rates of 71.9%/73.6% on R2R-CE/RxR-CE.

</details>

**World Models as Native Latent Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30898_slides.en.pdf?v=a6c7281c99ceba2d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30898_slides.pdf?v=654962fedcec5aff>) · [arXiv](<https://arxiv.org/abs/2611.30898>) · [Code](<https://github.com/PAWTeam-EAI/native-lam>) · [HF](<https://huggingface.co/papers/2611.30898>)

<details>
<summary>Summary</summary>

The paper uses a pretrained video diffusion world model (Kairos 3.1, 4B) \*\*simultaneously\*\* as an inverse dynamics model (IDM) and a forward dynamics model (FDM), adding only learnable "dynamics registers", and trains with counterfactual temporal pairs that "share the same first frame and differ only in motion" to distill compact \*\*native latent actions\*\* (32 tokens of 128 dimensions) from video. Building on this, it proposes \*\*PAWlicy\*\*: using the frozen Native LAM as a dynamics teacher, it pretrains a VLA on large-scale human/robot/simulation videos, without generating video during either training or inference. It ultimately surpasses all existing LAMs on LARY; on RoboTwin 2.0 it averages 93.6%, the highest in the table; and on two real-robot tasks it also outperforms π0.5.

</details>

**HIVE-Bench: Evaluating Patch-Level Visual Representations for Egocentric Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30813_slides.en.pdf?v=ef28d2f49b8ee714>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30813_slides.pdf?v=5e44b535659a6f13>) · [arXiv](<https://arxiv.org/abs/2611.30813>) · [Code](<https://github.com/KolaKivy/HIVE-Bench>) · [HF](<https://huggingface.co/papers/2611.30813>)

<details>
<summary>Summary</summary>

HIVE-Bench fixes a GR00T-style flow-matching DiT action head and has it directly read \*\*all patch tokens\*\* from 20 pretrained visual encoders (7 families) under the robot's own cameras, performing closed-loop evaluation on 24 egocentric bimanual tasks. There are three conclusions: retaining patch tokens, fine-tuning the encoder, and adding more demonstration data all consistently improve success rates; general vision scores such as ImageNet, segmentation, depth, and correspondence largely fail to predict control performance; the inverse dynamics (IDM) probe is one of the most useful cheap indicators before training a policy, but it is also not stable enough to replace real-robot or simulation rollouts.

</details>

**SWEEP-Bench: Do Embodied Policies Act on the Speed They See?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30637_slides.en.pdf?v=29bbeb905e8e65a2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30637_slides.pdf?v=070d6eac24659663>) · [arXiv](<https://arxiv.org/abs/2611.30637>) · [Code](<https://github.com/Damin3927/SWEEP-Bench>) · [HF](<https://huggingface.co/papers/2611.30637>)

<details>
<summary>Summary</summary>

SWEEP-Bench tests each of 80 conveyor-belt manipulation tasks at 13 belt-speed levels. The findings: most mainstream VLAs do not look at the actual speed and only learn the "average-speed timing" of the demonstration data, so their success rate peaks at medium speed and drops at both ends (an inverted U shape); adding past frames helps only a few models that were pretrained on multiple frames and from which speed can be read out internally (Fast-WAM, Cosmos Policy, DynamicVLA); directly giving the policy a belt speed estimated from optical flow recovers most of the gain obtained from the ground-truth speed.

</details>

**ViDiHand2: Unifying Video Diffusion Priors and Hand Geometry for 3D Hand Motion Reconstruction in the Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30597_slides.en.pdf?v=a3ee405d81a1fa51>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30597_slides.pdf?v=3e484cbbd770a8ea>) · [arXiv](<https://arxiv.org/abs/2611.30597>) · [Code](<https://github.com/NTUYWANG103/ViDiHand>) · [HF](<https://huggingface.co/papers/2611.30597>)

<details>
<summary>Summary</summary>

\*\*ViDiHand2 no longer has the video diffusion model directly regress hand depth; instead, it has it predict pixel-aligned 2D joints and the MANO hand shape, and then solves for depth via a whole-video geometric optimization along the test camera's rays using MANO's metric bone lengths. This preserves accuracy when switching to unseen cameras: in-the-wild absolute joint error is 42% lower than the strongest baseline (56.55 -&gt; 32.59 mm), at 57 FPS.\*\*

</details>

**Write, Evolve, Read: Streaming Cameras into a Persistent World State for 4D Occupancy Forecasting**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30573_slides.en.pdf?v=464bab8099564894>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30573_slides.pdf?v=3c5acf893828ffaf>) · [arXiv](<https://arxiv.org/abs/2611.30573>) · [Code](<https://github.com/wangzian828/PersistWorld>) · [HF](<https://huggingface.co/papers/2611.30573>)

<details>
<summary>Summary</summary>

The authors first split the future scene into three types of space, "unchanged / changed / unseen", and find that camera-only occupancy world models lose mainly on the first type: they fail to remember things that have already been seen and have not changed, rather than failing to predict the changes. Based on this, they propose PersistWorld: camera frames are streamed and \*\*written\*\* into a persistent 3D world state anchored in the scene coordinate frame, an Evolver \*\*evolves\*\* the state to any query time according to the ego-vehicle trajectory, and a Reader \*\*reads\*\* out occupancy. On Occ3D-nuScenes, it is 19 IoU points higher than the strongest camera-based method, SparseWorld-TC, at 1-3 s and 18-24 points higher at 1-8 s, while also being more than twice as fast (23.15 FPS).

</details>

**DexDuet: Learning Contact-Preserving Bimanual Dexterity from Human Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30495_slides.en.pdf?v=506c3fc127c2f075>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30495_slides.pdf?v=a3bc0c8517a7ae76>) · [arXiv](<https://arxiv.org/abs/2611.30495>) · [Code](<https://github.com/HaoranZhangumich/DexDuet>) · [HF](<https://huggingface.co/papers/2611.30495>)

<details>
<summary>Summary</summary>

Starting from a \*\*single\*\* human bimanual demonstration, DexDuet trains two dexterous robot hands with reinforcement learning in simulation. It uses three components: "one policy per hand" with shared weights that can observe the other hand, two interaction rewards aligned with the human hands, and A-RSI, a segment-wise adaptive auxiliary curriculum. The goal is not only to make the object follow the demonstrated trajectory, but also to have the robot \*\*grasp where the human hand grasped, without the fingers slipping on the object\*\*. Across 4 benchmarks, 3 simulators, and 5 robot embodiments, object-tracking ADD-AUC is 11-41 points higher than the corresponding baselines, and contact preservation leads across the board.

</details>

**Innata-0: A Native Embodied World System with Model-Agent Co-Design**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30254_slides.en.pdf?v=92653cef01ca135d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30254_slides.pdf?v=243864cfb78a10a5>) · [arXiv](<https://arxiv.org/abs/2611.30254>) · [Code](<https://github.com/baai-eai/innata-framework-inference>) · [HF](<https://huggingface.co/papers/2611.30254>)

<details>
<summary>Summary</summary>

Innata-0 co-designs a three-tower world-action model with an agent responsible for planning, verification, recovery, and skill evolution, connected through a unified task interface; it significantly improves on composite and unseen tasks, but the model alone does not top the manipulation leaderboards, and real-robot experiments are lacking.

</details>

**Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.en.pdf?v=4a00de0ee349d7ef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.pdf?v=78c2fa9663041e57>) · [arXiv](<https://arxiv.org/abs/2611.29897>) · [Code](<https://github.com/AIGeeksGroup/MotionMamba2.0>) · [HF](<https://huggingface.co/papers/2611.29897>)

<details>
<summary>Summary</summary>

\*\*Motion Mamba 2.0 turns the ARDY-style two-stage "root trajectory, then body" autoregressive diffusion denoiser into a hybrid architecture of "local attention + resumable Mamba-3 recurrent state + Persistent Content Memory (PCM)". Historical state is committed only after a clean window has been accepted. On the inference side, CUDA Graphs and operator fusion bring the per-window latency down to 276 ms (6.1x faster than the authors' own eager implementation). As a result, on the G1 humanoid robot, it achieves the lowest endpoint spatial-constraint error in streaming motion generation of up to 39.5 s, and in 100 real-robot trials it achieves 94 complete successes and 0 falls.\*\*

</details>

**A Glimpse of Training VLMs as Foundation Models for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29338_slides.en.pdf?v=737c799d1c6b024a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29338_slides.pdf?v=ab45459d6adc271a>) · [arXiv](<https://arxiv.org/abs/2611.29338>) · [Code](<https://github.com/Hugo-AGI/nanoAstra>) · [HF](<https://huggingface.co/papers/2611.29338>)

<details>
<summary>Summary</summary>

A Tsinghua team proposes nanoAstra, which organizes 5,300 hours of heterogeneous real-robot/UMI demonstrations into semantic steps consisting of a "progress description + parameterized action primitives (e.g., \`move x +5.0\`, \`gripper open\`)", and trains jointly with capability-preserving fine-tuning (CP-SFT) using a robot system prompt together with general VQA data. Using only the text-generation interface, this enables Qwen3.5-9B to reach a 17.8% zero-shot success rate under the RoboTwin 2.0 randomized setting. This result exceeds the tested VLAs, WAMs, and larger VLMs; on a single H20, inference is faster than action execution, so it can execute in a streaming manner. It is an open, reproducible early attempt at replicating the GPT-6 Astra-style ability of a "VLM directly controlling a robot".

</details>

**Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27689_slides.en.pdf?v=76500bae6bb64dc8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27689_slides.pdf?v=35c8213bedfb96dc>) · [arXiv](<https://arxiv.org/abs/2611.27689>) · Code · [HF](<https://huggingface.co/papers/2611.27689>)

<details>
<summary>Summary</summary>

\*\*The model parameters stay fixed; only the "execution framework (harness)" is changed\*\*: Embodied-Harness has a frozen VLM act as the Actor, manipulating the robot arm through five control instructions; another VLM acts as the Reflector, identifying the causes of failure from execution trajectories, writing them up as reusable operational guidance, and updating the harness round by round. Using GPT-6 Astra as the backbone and no demonstrations at all, it achieves success rates of 82.4%, 76.7%, and 94.4% on RoboTwin 2.0 C2R, RoboSPA, and RMBench respectively, and 96.7% on a real robot, surpassing VLAs and WAMs that require training on full demonstrations.

</details>

**MomentMem: Memorizing Key Moments for Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26745_slides.en.pdf?v=6a603effb5ed3d05>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26745_slides.pdf?v=d1a5c600f2b03891>) · [arXiv](<https://arxiv.org/abs/2611.26745>) · [Code](<https://github.com/PKU-VaLuE-Lab/MomentMem>) · [HF](<https://huggingface.co/papers/2611.26745>)

<details>
<summary>Summary</summary>

\*\*MomentMem uses a trained VLM "memorizer" to select online a small number of raw image frames containing key visual evidence, stores them in a memory stack, and then passes them to a π0.5 executor to produce actions; on VMBench, newly built by the authors (9 tasks that require remembering "fleeting positions/appearances/position-appearance correspondences"), it reaches an average success rate of 49.9%, 31.7 percentage points higher than the strongest baseline. The memorizer remains usable after appearance changes without new annotations, and learning a new task requires only 5 memory annotations.\*\*

</details>

**Plan4D: Generative Plannable 4D Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26516_slides.en.pdf?v=79150586a869e5dd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26516_slides.pdf?v=731f05f5f1976876>) · [arXiv](<https://arxiv.org/abs/2611.26516>) · [Code](<https://github.com/AMAP-ML/plan4d>) · [HF](<https://huggingface.co/papers/2611.26516>)

<details>
<summary>Summary</summary>

\*\*Plan4D "stitches" the video generation model LongCat-Video and the 3D reconstruction model Depth Anything 3 (DA3) together at the latent level: it adds a scene-flow head to DA3, trains a linear 3D convolutional interface that feeds Wan VAE latents directly into DA3's 1st block, and then uses this frozen geometry decoder as a differentiable "geometry critic" to constrain the video diffusion model. In this way, given an initial frame and an action text, a single generated latent can be decoded simultaneously into future RGB video, depth, camera rays, point clouds, and scene flow. The action videos themselves require no 4D annotations.\*\*

</details>

**ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26389_slides.en.pdf?v=edd72c1ed22abde8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26389_slides.pdf?v=7d3444a1645c25e8>) · [arXiv](<https://arxiv.org/abs/2611.26389>) · [Code](<https://github.com/Kevin-thu/ViDecide>) · [HF](<https://huggingface.co/papers/2611.26389>)

<details>
<summary>Summary</summary>

ViDecide treats video reasoning as "a sequence of decisions" rather than "a fixed-length video". It has the video diffusion model generate state transitions segment by segment in a causal manner, and uses a visual EOS frame to decide on its own when to stop; training noise is concentrated in the high-noise region that determines "what to do next"; it then uses Corrective Fine-tuning (CFT) to map "the noise that led to failure" onto successful continuations resampled by the model itself. On game, planning, and bimanual robot block tasks, the strict success rate rises from 23.3% with standard fine-tuning to 83.8% (the previous strongest method achieved 67.8%).

</details>

**UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26103_slides.en.pdf?v=821511f3891c7309>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26103_slides.pdf?v=c5a1e17c6f10bc2a>) · [arXiv](<https://arxiv.org/abs/2611.26103>) · Code · [HF](<https://huggingface.co/papers/2611.26103>)

<details>
<summary>Summary</summary>

Should the network of a flow-matching robot policy predict the "velocity" or the "clean action endpoint"? After a systematic comparison, the authors find that endpoint prediction suits the high-noise stage, while velocity prediction suits the low-noise stage. They therefore propose UniVEP: a single DiT is jointly trained on both predictions with a consistency constraint, and during sampling it first uses endpoint prediction and then switches to velocity prediction. Each step still runs the network only once; on RoboTwin, 1-step inference surpasses the 16-step results of single-objective baselines, and 2-step inference with LiLa-WAM reduces latency by 77.1%.

</details>

**Fast-JEPA: Advancing the Success-Latency Frontier for Latent World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25927_slides.en.pdf?v=d01bbc3e92c76a66>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25927_slides.pdf?v=31d0b24c3b05583f>) · [arXiv](<https://arxiv.org/abs/2611.25927>) · [Code](<https://github.com/DeepCybo-PhysAI/Fast-JEPA>) · [HF](<https://huggingface.co/papers/2611.25927>)

<details>
<summary>Summary</summary>

Fast-JEPA's approach is: first, use the world model's intermediate predictions to generate a "goal-directed" initial action plan step by step, and then run a lightweight CEM search in the neighborhood of this plan; each complete candidate is scored with just a single query that "predicts the endpoint directly from the current observation", no longer recursively rolling out intermediate states. As a result, on the four tasks PushT, Reacher, Cube, and TwoRoom, it achieves a 96.50% average success rate with a planning latency of 10.88 ms, 2.41x faster than INTACT. The paper also proposes the DynaGoal benchmark to test planning ability under dynamic goals, deadlines, and response latency.

</details>

### November 23, 2026

**Non-penetrating World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.en.pdf?v=ee8b94620140d29e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.pdf?v=19aaad01b7c17c23>) · [arXiv](<https://arxiv.org/abs/2611.27963>) · [Code](<https://github.com/yuhangdai427/NoPeWorld>) · [HF](<https://huggingface.co/papers/2611.27963>)

<details>
<summary>Summary</summary>

When commanded to run into a wall, most existing interactive video world models simply "pass through the wall". The authors find that a frozen DiT, before it renders the next video segment, already contains in its hidden states information about "whether this action will cause a collision". They therefore attach a prediction head with fewer than 2M parameters to the DiT, which scores 34 candidate motions before generation and replaces dangerous commands with a stop or a wall-sliding motion that best matches the user's intent. Without modifying any of the generator's weights, the average penetration rate across six open-source world models drops from 74% to 16%, and the approach transfers zero-shot to open-domain images, third-person viewpoints, and moving obstacles.

</details>

**StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27915_slides.en.pdf?v=e6ae3b6f406ce772>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27915_slides.pdf?v=65c72da3aef5b93a>) · [arXiv](<https://arxiv.org/abs/2611.27915>) · Code · [HF](<https://huggingface.co/papers/2611.27915>)

<details>
<summary>Summary</summary>

\*\*StereoVLM feeds Qwen3-VL calibrated left and right stereo images together with camera parameters (fx, baseline B), and performs full-parameter fine-tuning on hierarchical question-answering data structured as "point correspondence -&gt; disparity -&gt; metric depth -&gt; object-level 3D localization", enabling the VLM to read metric scale directly from binocular geometry. On the self-built Stereo3D-Bench, it substantially outperforms general-purpose VLMs and monocular-depth VLMs (8B: depth δ1 95.17%, object-level average 66.98). Another key finding is that in unseen scenes, supervising "disparity" generalizes much better than directly supervising "stereo depth" (OOD δ1 74.92% vs. 45.89%).\*\*

</details>

**AgentRoboCritic: Understanding the Capability of Frontier Agents on Direct Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26613_slides.en.pdf?v=34d9dd13166b68af>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26613_slides.pdf?v=23b99a0bb2272f64>) · [arXiv](<https://arxiv.org/abs/2611.26613>) · [Code](<https://github.com/cxcscmu/AgentRoboCritic>) · [HF](<https://huggingface.co/papers/2611.26613>)

<details>
<summary>Summary</summary>

AgentRoboCritic has the policy self-report its local intent alongside each action, and then a critic model diagnoses success or failure and the failure type action by action; an analysis of 12 manipulation benchmarks finds that frontier agents can perform closed-loop error correction and far outperform VLAs zero-shot, but their weaknesses lie in millimeter-level physical execution such as grasp localization and tight-tolerance alignment.

</details>

**AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24077_slides.en.pdf?v=8e914b7a366f4ab6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24077_slides.pdf?v=9da5cf5bdf899542>) · [arXiv](<https://arxiv.org/abs/2611.24077>) · [Code](<https://github.com/starsholic/AeroRSI>) · [HF](<https://huggingface.co/papers/2611.24077>)

<details>
<summary>Summary</summary>

\*\*AeroRSI lets a failure-prone drone VLA policy judge repair actions by itself: in the simulator, it returns to the state before the failure, executes each candidate action (actions sampled by the policy itself + simple rule-based proposals), then has the current policy continue flying from there, keeping only the actions with which it can actually complete the flight as labels, and then distills them back into the policy. This process is redone every round, so failures shift as the policy changes and the supervision is updated accordingly. On TravelUAV, three rounds raise the 2B policy's success rate from 46.4% to 67.5%, roughly halve the collision rate, and exceed the previous SOTA (AeroDPO) by 10.6 points. The entire process requires no additional human annotation, and inference overhead does not increase.\*\*

</details>

**Lost in the Hallway: Benchmarking Persistent Spatial Memory Across Revisits**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21485_slides.en.pdf?v=e0c8384e7df6abd3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21485_slides.pdf?v=7fbaac0218a1febe>) · [arXiv](<https://arxiv.org/abs/2611.21485>) · Code · [HF](<https://huggingface.co/papers/2611.21485>)

<details>
<summary>Summary</summary>

\*\*This paper proposes ReSpaceBench: in walkthrough videos of synthetic and real homes, room "revisits" are arranged in a controlled manner, and distractor rooms of the same type are deliberately inserted, specifically to test whether multimodal large models can "recognize which specific room they have returned to" and maintain spatial memory accordingly. The results show that the strongest model achieves only 50.5% (humans 90.1%); existing video agent frameworks are no better than direct inference; and fine-tuning Qwen3-VL-8B with the authors' accompanying RS-30K data raises accuracy from 35.5% to 60.4%.\*\*

</details>

### November 20, 2026

**One Prior, Two Dynamics: Repurposing Video Diffusion Transformers for Self-Supervised Latent Action Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26617_slides.en.pdf?v=8c16f1ac4d7a5949>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26617_slides.pdf?v=6c8d61b2b6d0fe38>) · [arXiv](<https://arxiv.org/abs/2611.26617>) · [Code](<https://github.com/showlab/O2LaF>) · [HF](<https://huggingface.co/papers/2611.26617>)

<details>
<summary>Summary</summary>

\*\*O²LaF initializes both an inverse dynamics model (IDM) and a forward dynamics model (FDM) from the same pretrained video DiT (Wan2.2-5B), each adapted with LoRA: the IDM is a single-forward-pass encoder with "read-only" action queries, and the FDM is a frame-causal, action-conditioned video generator that jointly predicts the whole clip and is trained with a bias toward high noise. The two are trained end to end through a 32-dimensional Gaussian bottleneck to learn latent actions from unlabeled video. These latent actions achieve new SOTA in few-shot action probing for navigation and manipulation, and can transfer zero-shot to new scenes as well as between humans and robots.\*\*

</details>

**Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26444_slides.en.pdf?v=faaad5dc93e3b5d6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26444_slides.pdf?v=b4b6f0260c967db1>) · [arXiv](<https://arxiv.org/abs/2611.26444>) · [Code](<https://github.com/Mind2Act/Mind2Act_World>) · [HF](<https://huggingface.co/papers/2611.26444>)

<details>
<summary>Summary</summary>

\*\*Mind2Act World uses 30 bimanual simulated manipulation tasks, divided into three views: "testing only memory/reasoning (Mind)," "testing only precise and timely execution (Act)," and "closed-loop composition of the two (Mind2Act)." It evaluates 3 multimodal agents, 4 VLAs, and 2 WAMs over 56,700 episodes, and attributes a cause to every failed episode. The conclusion: the strongest model, GPT-6 Astra, succeeds 52.7% of the time on Mind and 39.0% on Act, but only 12.0% on Mind2Act, and no end-to-end policy exceeds 3.6% on Mind2Act. In other words, individual capabilities do not automatically compose; moreover, most composition tasks fail at the very first physical manipulation step, never even reaching the stage that actually requires composition.\*\*

</details>

**ZeroVLN: Learning to Navigate without Supervised Fine-Tuning of the VLM Brain**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26414_slides.en.pdf?v=22bb846c71422654>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26414_slides.pdf?v=bfcc388f9f9583c7>) · [arXiv](<https://arxiv.org/abs/2611.26414>) · [Code](<https://github.com/hzx122/ZeroVLN>) · [HF](<https://huggingface.co/papers/2611.26414>)

<details>
<summary>Summary</summary>

ZeroVLN has the VLM brain direct an action expert through natural-language tool calls. It supervises the expert with trajectories generated according to the brain's requests and then performs joint reinforcement learning. With zero navigation fine-tuning, it achieves the highest success rate under the same conditions on three VLN-CE benchmarks, while changing only 0.015% of the weights and largely preserving general capabilities.

</details>

**Teaching Vision-Language-Action Models to Stop Safely**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26239_slides.en.pdf?v=7450576e07adb047>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26239_slides.pdf?v=58e91bd3d85ad45b>) · [arXiv](<https://arxiv.org/abs/2611.26239>) · [Code](<https://github.com/franciscoliu/SAFI>) · [HF](<https://huggingface.co/papers/2611.26239>)

<details>
<summary>Summary</summary>

The paper finds that existing methods for making a VLA "forget" or "refuse" a prohibited task only appear effective when tested at the start of the task; once control is taken over midway through execution, the robot often completes the task anyway, or drops the object it is holding partway through. To address this, the authors propose SAFI: at \*\*every intermediate state\*\* of the prohibited-task demonstrations, the supervision target is replaced with "hold in place, keep the gripper state unchanged," while the original actions of the retained tasks continue to be imitated. On OpenVLA-OFT + LIBERO, the prohibited-task completion rate after mid-execution takeover drops from 99.7% to 1.3%, no physical accidents were recorded, and retained-task performance is essentially unaffected.

</details>

**Learning What Actions Change: Action Effect Matching for Dynamics-Faithful World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25980_slides.en.pdf?v=eec8bba844449265>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25980_slides.pdf?v=1eb79b39c7bce10b>) · [arXiv](<https://arxiv.org/abs/2611.25980>) · [Code](<https://github.com/alshedivat/al-folio>) · [HF](<https://huggingface.co/papers/2611.25980>)

<details>
<summary>Summary</summary>

The authors have the play policy inject recordable, temporally correlated action noise during execution, and add an auxiliary loss, AFFECT, which requires that the way features in the world model's generated video vary with the noise (i.e., their covariance) match that of the real recordings. This method requires neither repeated executions from the same initial state nor outcome labels, yet it makes video world models more sensitive to small action differences. On DROID, the Pearson correlation between policy success rates inside the world model and on the real robot rises from 0.47 to 0.79, and when used for planning, success rate improves by about 8 percentage points.

</details>

**PAD: Policy-Aware Data Valuation for Autonomous Driving**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25604_slides.en.pdf?v=90947ab7b70ff136>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25604_slides.pdf?v=63953a6f85ff90a5>) · [arXiv](<https://arxiv.org/abs/2611.25604>) · [Code](<https://github.com/PerfectXu88/PAD>) · [HF](<https://huggingface.co/papers/2611.25604>)

<details>
<summary>Summary</summary>

\*\*PAD defines "how much a driving demonstration is worth" as "how much it helps the downstream driving score of a specific planner." Concretely, it first measures the base policy's per-scenario EPDMS on an independent real calibration set and standardizes these into positive and negative "advantage" weights; it then uses random-projection gradients with a damped covariance (a TRAK-style influence function) to estimate each synthetic demonstration's first-order influence on this "score-weighted calibration loss"; finally, it keeps only the top-B scoring demonstrations for retraining after deduplication. On NAVSIM v2, DiffusionDrive using only 25% of the SimScale synthetic data outperforms training on real data alone by +3.5 (NavTest) and +5.0 (NavHard) EPDMS, also does better than using the full synthetic dataset, and reduces scenario-level degradations to roughly one third of the original.\*\*

</details>

**Accord: Universal Online Metric Localization and Dense Mapping from one Camera and an IMU**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25279_slides.en.pdf?v=b2005b083bedde44>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25279_slides.pdf?v=f34d1bd669cace69>) · [arXiv](<https://arxiv.org/abs/2611.25279>) · [Code](<https://github.com/be2rlab/ACCORD>) · [HF](<https://huggingface.co/papers/2611.25279>)

<details>
<summary>Summary</summary>

\*\*Accord adds two layers of scale correction on top of DAVIO's "VIO poses + pose-conditioned DA3 depth" framework: first, it uses sparse points triangulated by VIO to set a metric anchor for each keyframe window; then, using bidirectional dense depth consistency between co-visible images across different windows, it solves for an unsupervised scale correction for each image, suppressing the scale errors of a few percent in the monocular dense map. Running a single configuration on 5 public camera-IMU platforms and self-collected phone/GoPro data, and evaluated under a strict protocol in which "the entire map is placed only according to the system's own trajectory, with no scale fitting," it ranks first in average F@5cm on all four public datasets with scanned ground truth.\*\*

</details>

**Phantom Success, Silent Failure: Auditing the Success Checkers of Simulated Manipulation Benchmarks**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25179_slides.en.pdf?v=bb55a1a46b65abf3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25179_slides.pdf?v=052db341e0b7e1e4>) · [arXiv](<https://arxiv.org/abs/2611.25179>) · Code · [HF](<https://huggingface.co/papers/2611.25179>)

<details>
<summary>Summary</summary>

The paper proposes SimAudit: an LLM agent reads the success-checking code against the task instruction, hypothesizes states that might be misjudged, actually constructs those states in the unmodified simulator, and then hands them to an independent VLM to re-check using multi-view renderings. Using this pipeline, the authors found 61 visually verified checker defects across three mainstream simulation benchmarks, RoboTwin 2.0, RoboCasa365, and RoboDojo, including 40 "phantom successes" and 21 "silent failures." After fixing them and re-scoring replays of the same set of policies, up to 9.1% of episodes had their outcomes flipped.

</details>

**Inhabitant: An Agent Framework for Long-Horizon Human-Scene Interaction with Spatial Control and Quantitative Feedback**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25005_slides.en.pdf?v=eadcb2b9eee824b4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.25005_slides.pdf?v=ed48f4446a5e37ab>) · [arXiv](<https://arxiv.org/abs/2611.25005>) · [Code](<https://github.com/yaozhang182/inhabitant>) · [HF](<https://huggingface.co/papers/2611.25005>)

<details>
<summary>Summary</summary>

\*\*Inhabitant is a training-free LLM agent framework: instead of merely writing text or invoking skills, the agent directly authors constraints for the Kimodo motion generator using positions, paths, and poses (spatial control). After execution in a semi-physical simulator, it measures on demand how far the hand is from an object and where the object landed (quantitative feedback), then revises the constraints and retries, committing a motion segment only when the measurements match the intent. The authors test it on Inhabit, their self-built 75-task whole-body household benchmark; with Claude Opus 5.5 it completes 98.7% of the tasks, while the best existing agent driven by the same model achieves only 26.7%.\*\*

</details>

**WAM-Policy: World Action Models with On-Policy Distillation for Quadrupedal Loco-Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24011_slides.en.pdf?v=806a600eebda3788>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24011_slides.pdf?v=44555ff861c8da68>) · [arXiv](<https://arxiv.org/abs/2611.24011>) · [Code](<https://github.com/AIGeeksGroup/WAM-Policy>) · [HF](<https://huggingface.co/papers/2611.24011>)

<details>
<summary>Summary</summary>

WAM-Policy adapts a world action model pretrained for robotic arms (LingBot-VA) into a language-conditioned policy for a quadruped robot that "walks on three legs and works with one front leg." The approach has two steps. First, it replaces the visual and action interfaces, then uses same-noise on-policy self-distillation to compress sampling to 1 video step + 2 action steps, achieving a 14x speedup with almost no performance drop (77.0% -&gt; 76.7%). Second, it trains expert teachers separately with RL on the hard tasks, then uses task-routed multi-teacher on-policy distillation to merge them back into a single fast student, raising the ten-task success rate to 85.0%.

</details>

**VSpark: Speculative Decoding for Autoregressive Vision-Language-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.22666_slides.en.pdf?v=3603be68266f6406>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.22666_slides.pdf?v=f889133bb703cc7e>) · [arXiv](<https://arxiv.org/abs/2611.22666>) · [Code](<https://github.com/suho-yoo/VSpark>) · [HF](<https://huggingface.co/papers/2611.22666>)

<details>
<summary>Summary</summary>

VSpark keeps \*\*strict (lossless) verification\*\* unchanged and exploits the property that "many different tokens encode approximately the same action" on the \*\*draft side\*\*: it performs rollouts with action noise calibrated to the draft error to expand training state coverage, trains the draft via alignment with the target model's hidden features, and reuses continuations the target has already computed on rejected branches in the next round's draft tree. As a result, across 4 autoregressive VLAs using two types of compressed action tokenizers (FAST and VQ) and 4 manipulation benchmarks, it achieves 1.28x-2.10x speedups over token-by-token autoregressive decoding, and outperforms 5 recent speculative decoding methods on all models and benchmarks.

</details>

### November 19, 2026

**HINT-WAM: Hindsight-Informed Training for World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24789_slides.en.pdf?v=ae300e354d290b4c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.24789_slides.pdf?v=b22ee35555b42d0e>) · [arXiv](<https://arxiv.org/abs/2611.24789>) · [Code](<https://github.com/tuandattt/hintwam_code>) · [HF](<https://huggingface.co/papers/2611.24789>)

<details>
<summary>Summary</summary>

HINT-WAM makes the world action model serve as its own teacher: the teacher sees more than the student, namely the "future frames" (hindsight) in the demonstration video. The student generates actions along its own denoising sampling trajectory and is then aligned with this teacher at the distribution level using an energy score. The whole process requires no rewards, no simulator, and no additional teacher model. In the end, the LIBERO-90 success rate rises from 78.9% with SFT to 85.2%, with less forgetting as well.

</details>

**BiCAT: Bimanual Coordination Action Tokenization**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.23499_slides.en.pdf?v=0f3ee19936383a08>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.23499_slides.pdf?v=d5fa45a5e0cd8be8>) · [arXiv](<https://arxiv.org/abs/2611.23499>) · [Code](<https://github.com/MAGICLAB-NUS/BiCAT>) · [HF](<https://huggingface.co/papers/2611.23499>)

<details>
<summary>Summary</summary>

\*\*BiCAT is a bimanual action tokenizer for autoregressive VLAs. It first mirrors the right arm into the left arm's coordinate convention so that both arms share one encoder and one codebook; it then exchanges information from the other arm using symmetric causal cross-arm attention before quantization and a joint decoder after quantization. On the policy side, prediction is split into two blocks: first the left arm's 8 tokens are produced in parallel, then the right arm's 8 tokens are produced in parallel conditioned on the left arm. On RoboTwin 2.0, its average success rate is 17.6 percentage points higher than the strongest baseline NAC (69.3% vs 51.7%), and each action chunk takes only 40.5 ms; on three real bimanual robots it succeeded 113/150 times, compared with 74/150 for OAT and 25/150 for FAST.\*\*

</details>

### November 18, 2026

**TCP4D: A Unified Tool-Center-Point Tracking and Generation Model for Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.23143_slides.en.pdf?v=1c266ec65cac6791>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.23143_slides.pdf?v=fe5428f9433eed61>) · [arXiv](<https://arxiv.org/abs/2611.23143>) · [Code](<https://github.com/Livioni/TCP4D>) · [HF](<https://huggingface.co/papers/2611.23143>)

<details>
<summary>Summary</summary>

TCP4D uses a single feed-forward 4D scene representation to directly regress, from monocular RGB video, the metric-scale SE(3) pose of the end-effector tool center point (TCP) and the gripper opening/closing (Tracker), then samples features along these trajectories and uses a DiT to generate future TCP trajectories as a policy (Generator). As a by-product, it yields a cross-embodiment data augmentation pipeline that does not require state recordings from the source robot: video → TCP trajectory → target-robot IK → erase the original robot and render the new robot.

</details>

**Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.22275_slides.en.pdf?v=456fb48e4366911e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.22275_slides.pdf?v=9ca2404b879fdaf0>) · [arXiv](<https://arxiv.org/abs/2611.22275>) · [Code](<https://github.com/heaveho-humanoid/Heave-Ho>) · [HF](<https://huggingface.co/papers/2611.22275>)

<details>
<summary>Summary</summary>

Heave-Ho uses a two-level structure to let multiple humanoid robots cooperatively carry heavy objects under the condition of \*\*no network communication at all between robots\*\*: the low level adds a residual policy shared across robots on top of the frozen humanoid foundation tracking model SONIC, post-trained with MAPPO; at the high level, a fine-tuned Qwen3-VL-2B on the leader robot selects one discrete "team skill" at a time and \*\*speaks it aloud\*\*, the followers recognize it via microphone, and everyone starts executing together on the same coarse time grid. The policy, trained with only two G1 robots, can be deployed directly to teams of 4–10 robots, heterogeneous robots, and teams with human participants. In the real world it succeeded in 92 of 100 trials; in simulation the low-level success rate is 94.4%, while all baselines and ablations reach no more than 28.6%.

</details>

**HubEgo-100K: In-the-Wild Egocentric Video of Skilled Work for Robot Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21938_slides.en.pdf?v=25b49a36e96139f3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21938_slides.pdf?v=f6ca21b7064b51c2>) · [arXiv](<https://arxiv.org/abs/2611.21938>) · [Code](<https://github.com/huggingface/lerobot>) · [HF](<https://huggingface.co/papers/2611.21938>)

<details>
<summary>Summary</summary>

\*\*Hub Labs had 12,227 real practitioners use head-mounted phones to record unscripted skilled labor in their own workshops, construction sites, and homes, producing 10,124 hours of 1080p first-person video with IMU aligned to every frame, along with machine-generated action and language annotations, released openly under CC BY 4.0. The paper's core selling point is "diversity measured along multiple axes": both the number of people and the number of environments are an order of magnitude higher than in existing first-person datasets. However, this version provides only statistical analysis, with no model training experiments to demonstrate that the data actually improves robot policies.\*\*

</details>

**ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21099_slides.en.pdf?v=04864c1959db9ff1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21099_slides.pdf?v=15169b78d6259a17>) · [arXiv](<https://arxiv.org/abs/2611.21099>) · [Code](<https://github.com/showlab/ForceHarness>) · [HF](<https://huggingface.co/papers/2611.21099>)

<details>
<summary>Summary</summary>

ForceHarness adds three layers of "harness" between a frontier multimodal model that is accessible only through API calls with frozen weights and a robotic arm: force calibration, self-terminating force primitives, and physical-quantity translation. The fast force closed loop is handed off to primitives beneath the model, and the model only reads physical quantities with uncertainty estimates (mass, contact height, friction coefficient, insertion depth, etc.). The result is that, without any demonstrations or fine-tuning, frontier models can complete manipulation tasks that can only be accomplished through force: the real-robot zero-shot success rate rises from 3.3% to 90%; on HiddenPhys it matches hand-written expert controllers and clearly outperforms a force-aware policy trained on about 200 demonstrations.

</details>

**PanDWM: Panoramic 4D Driving World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.19857_slides.en.pdf?v=7a04775135c087c4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.19857_slides.pdf?v=cd8df68f34b56534>) · [arXiv](<https://arxiv.org/abs/2611.19857>) · [Code](<https://github.com/AIGeeksGroup/PanDWM>) · [HF](<https://huggingface.co/papers/2611.19857>)

<details>
<summary>Summary</summary>

PanDWM stitches the six surround-view cameras of nuScenes into a single 360°×33.3° panoramic strip, then uses a 4-step, block-causal diffusion student model trained on its own generated history to predict future panoramic video window by window. In panoramic-space evaluation on Val-150, its FID and FVD are lower than all multi-camera baselines, and it is 8–46 times faster. Afterwards, a feed-forward decoder lifts the generated frames into 3D/4D Gaussian scenes along the calibrated rays of each pixel's original camera, for novel-view rendering.

</details>

**ResWAM: Learning What Changes, Not What Stays, for World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.19559_slides.en.pdf?v=575772709385b534>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.19559_slides.pdf?v=e78aa15a3b8b6be6>) · [arXiv](<https://arxiv.org/abs/2611.19559>) · [Code](<https://github.com/OPTML-Group/ResWAM>) · [HF](<https://huggingface.co/papers/2611.19559>)

<details>
<summary>Summary</summary>

ResWAM no longer has the world-action model predict "what the future frame looks like"; instead, it only predicts "how much changes from now to the future" in the frozen DINOv3 feature space (Δ = Z\_\{t+H\} − Z\_t). It uses a 0.5B dual-branch DiT to jointly generate actions and this visual residual via flow matching, with 2.3B total parameters and no robot pretraining. On LIBERO-Plus (81.1%), RoboTwin 2.0 (93.8%), RoboDojo (9.40%), and real robots (80.0%), its average success rate is the highest, and its training/inference compute and latency (about 92–100 ms) are also the lowest.

</details>

### November 17, 2026

**ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21607_slides.en.pdf?v=6fd694d72e6ca8eb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.21607_slides.pdf?v=b627a50de1e75e34>) · [arXiv](<https://arxiv.org/abs/2611.21607>) · [Code](<https://github.com/GalaxyGeneralRobotics/ScaleVLA>) · [HF](<https://huggingface.co/papers/2611.21607>)

<details>
<summary>Summary</summary>

\*\*ScaleVLA runs only the first half (the causal encoder) of a frozen 552B MoE frontier VLM (DeepSeek-V4.1-Flash) to extract features, and attaches a GR00T-style flow-matching action DiT trained from scratch. In a controlled comparison with the action head, data, and training budget all held fixed, scaling the backbone from 2B to 552B improves sample efficiency (10 demonstrations outperform the 2B model with 50), out-of-distribution generalization (45.1% vs. at most 31.3% on LIBERO-PRO), and fine-grained real-robot insertion (9/10 vs. 4/10), while the median latency per action chunk remains only 216 ms. This shows that frontier VLMs can serve not only as "reasoning agents" but also as the representational foundation for learned robot policies.\*\*

</details>

**SALA: Semantically Aligned Latent Actions Enable Dual-Axis Scaling of Embodied Foundation Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.17110_slides.en.pdf?v=a7dc5207fec0f80c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.17110_slides.pdf?v=951d470d19d50247>) · [arXiv](<https://arxiv.org/abs/2611.17110>) · Code · [HF](<https://huggingface.co/papers/2611.17110>)

<details>
<summary>Summary</summary>

\*\*Using only atomic-action language descriptions of human and robot videos separately (e.g., "grasp the cup"), and without requiring paired data, SALA softly aligns the latent actions of human videos to robot latent actions that have been "anchored with real robot actions." As a result, human videos without action labels can also directly supervise the same VLA policy that controls the robot. Both usages improve as more human video is added: when the general human video used for pretraining increases from 0 to 2,678 hours, robot action prediction error decreases steadily; as more task-specific human demonstrations are used in post-training, the real-robot success rate rises from 53.75% to 72.5%.\*\*

</details>

**Ego Guidance: Enhancing Robot Policy Learning with Action-Free Human Egocentric Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13685_slides.en.pdf?v=6753244d7330ef70>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13685_slides.pdf?v=e6c733e69f2030e8>) · [arXiv](<https://arxiv.org/abs/2611.13685>) · [Code](<https://github.com/llong-cs/EgoGuidance>) · [HF](<https://huggingface.co/papers/2611.13685>)

<details>
<summary>Summary</summary>

A generative expert (SPAR) that "predicts the visual features of future frames" is attached in parallel alongside the VLM backbone of a VLA. This way, human egocentric videos without action annotations can also take part in training: they serve only to shape the representations of the shared backbone, and the generative expert is removed at inference time. This approach makes the policy's success rate in out-of-distribution (OOD) scenarios rise steadily with video duration, but the improvement is currently only around 1 point.

</details>

### November 16, 2026

**Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.en.pdf?v=72b34e92d820f938>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.pdf?v=a361044dd83c084b>) · [arXiv](<https://arxiv.org/abs/2611.18397>) · [Code](<https://github.com/RainBowLuoCS/Gamer>) · [HF](<https://huggingface.co/papers/2611.18397>)

<details>
<summary>Summary</summary>

\*\*Gamer looks only at screen pixels and outputs only native keyboard and mouse actions. It uses a three-stage pipeline of "continued pretraining on cross-game keyboard-and-mouse trajectories -&gt; multi-level instruction fine-tuning with sparse thinking and memory summaries -&gt; temporally aware GRPO online reinforcement learning segmented by memory", together with an in-house low-latency inference engine, Streaming-vLLM (which cuts per-step latency from 1.31 s to 65 ms), to train Qwen3-VL-8B into an agent that can complete long-horizon tasks in real time in Honkai: Star Rail: it reaches milestone accuracies of 80.0% and 83.6% on two held-out side quests and a macro average of 49.7% across 7 categories of mini-games, all clearly higher than the various general-purpose large model baselines.\*\*

</details>

**Envisioning Agentic Robotics: A New Era of Robotic Systems**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18359_slides.en.pdf?v=96acf31f314ccf09>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18359_slides.pdf?v=5983062588627d80>) · [arXiv](<https://arxiv.org/abs/2611.18359>) · Code · [HF](<https://huggingface.co/papers/2611.18359>)

<details>
<summary>Summary</summary>

Since GPT-6 Astra, \*\*Embodied System 2\*\*, composed of "foundation model + embodied harness" and used to understand intent, orchestrate skills, and verify results, is replacing "training one policy per task category" as the decision-making core of robots. For this "agentic robotics" paradigm, the paper provides a testable definition, an S2/S1/S0 reference architecture, an evaluation framework with 9 dimensions and 53 sub-dimensions, and a harness card reporting standard, and proposes a "delegable work ladder" of L1 primitives -&gt; L2 tasks -&gt; L3 workflows -&gt; L4 roles as a roadmap. Its core judgment is that the principles of digital agents can transfer to the physical world, but the preconditions that make these principles hold reliably need to be rebuilt in the physical world.

</details>

**HALO: Human-Aligned Data Collection for WhoLe-body MObile Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16439_slides.en.pdf?v=365282ed400c1111>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16439_slides.pdf?v=f0c59600d10417c4>) · [arXiv](<https://arxiv.org/abs/2611.16439>) · [Code](<https://github.com/robbyant-research/Lingbot-ALOHA>) · [HF](<https://huggingface.co/papers/2611.16439>)

<details>
<summary>Summary</summary>

\*\*For data collection, HALO removes the mobile base and replaces it with a passive cart that a person can easily push around but that has the same motion constraints as the base. The operator stands right next to the real robot arms and grips them directly for kinesthetic teaching, performing bimanual manipulation while walking. After collection, two processing steps follow: the human hands are segmented out of the images and inpainted, and the cart motion is calibrated and time-aligned into velocity commands for the deployment base. Demonstrations collected this way are up to 2.9 times faster than with Mobile ALOHA, with equal or higher success rates. After fine-tuning π0.5, the policy can complete fine-grained tasks such as fastening cable ties, and reaches a 73.3% success rate on six-stage long-horizon mobile manipulation.\*\*

</details>

**Alloy: A Multi-Material Physics Engine for Robot Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16312_slides.en.pdf?v=cc0630b462f15671>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16312_slides.pdf?v=d23accda817b771c>) · [arXiv](<https://arxiv.org/abs/2611.16312>) · [Code](<https://github.com/argonrobotics-ai/alloy>) · [HF](<https://huggingface.co/papers/2611.16312>)

<details>
<summary>Summary</summary>

\*\*Alloy is an open-source physics engine for robot learning. It puts multiple material solvers, including MuJoCo Warp, Newton (VBD/MPM), and an in-house SPH solver, into the same scene: each object is automatically assigned to an appropriate solver based on its material, the solvers are coupled within each control step via proxy rigid bodies, and the engine automatically selects the step size. The engine runs thousands of worlds in parallel on a single GPU and assigns each world a health score. It also provides an interface designed specifically for coding agents (documentation bundled with the package, error messages that come with suggested fixes, and an MCP tool server). In a cold-start test, a Claude agent that had never seen Alloy before trained walking, cable-lifting, and water-pouring policies using only a single L4 GPU.\*\*

</details>

**OneSteer: Unlocking Steerable General Humanoid Motion Tracking via One-Step Diffusion Whole-Body Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.41354_slides.en.pdf?v=df39de6d9f5beebb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.41354_slides.pdf?v=de1105429ef21444>) · [arXiv](<https://arxiv.org/abs/2610.41354>) · Code · [HF](<https://huggingface.co/papers/2610.41354>)

<details>
<summary>Summary</summary>

OneSteer turns a general-purpose motion tracker for humanoid robots into a "one-step diffusion" state-action plan generator: normally, a single forward pass is enough to track any reference motion (with the lowest local error among the methods tested); at deployment, without changing the weights, it simply performs two steps of gradient descent on the generator's \*\*input noise\*\* using a differentiable task cost, and, combined with masking the reference by body-part groups, this lets the same controller, under zero-shot conditions, duck under low bars, step over obstacles, reach for objects, and withstand motor failures. In addition, the dispersion among plans generated from different noise samples can be used to identify in advance motions that are prone to tracking failure, without needing to run a simulation.

</details>

### November 13, 2026

**Ropedia Xperience 2: A Gold Standard for Scaling Physical AI Environments and Behaviors**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.17060_slides.en.pdf?v=15103b6c559553db>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.17060_slides.pdf?v=73cbd680583e07d0>) · [arXiv](<https://arxiv.org/abs/2611.17060>) · [Code](<https://github.com/Ropedia/Ropedia-Xperience-2>) · [HF](<https://huggingface.co/papers/2611.17060>)

<details>
<summary>Summary</summary>

\*\*An operator first scans a real scene with a handheld LiDAR, then puts on the head-mounted camera HOMIE and performs a specified task, and a processing pipeline registers the human video, camera trajectory, and hand/body motions into the same metric-scale scene coordinate frame. In this way, a single on-site capture can serve as a reference for 3D perception benchmarks and can also be converted into simulation environments and robot trajectories. The dataset has released 1,589 scene scans, and the capture inventory contains a further 4,230 recordings (74 tasks, 131 hours). The paper calls this "joint environment + behavior capture" the "gold standard" for physical AI data collection.\*\*

</details>

**EgoX: Egocentric Cross-Embodiment Manipulation with Embodiment Dreaming**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16728_slides.en.pdf?v=ab2a1fd800010241>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16728_slides.pdf?v=6f84570fc3b682bf>) · [arXiv](<https://arxiv.org/abs/2611.16728>) · [Code](<https://github.com/egox-dream/egox>) · [HF](<https://huggingface.co/papers/2611.16728>)

<details>
<summary>Summary</summary>

EgoX uniformly decomposes human, real-robot, and simulation demonstrations into semantically aligned modalities such as "image / wrist pose / fingertip keypoints / torso / embodiment-specific joints", and places them all in a single egocentric coordinate frame. The model, MXT+, uses a separate tokenizer for each modality of each embodiment and a separate expert for each action modality, with a shared Transformer backbone in between; during training it adds an "embodiment dreaming" objective used only in the training phase: predicting latent representations of future visual and proprioceptive states. Using this approach, pretraining on mixed data from 7 embodiments (human + 6 robots) and then fine-tuning on the target embodiment raises the average task progress across 13 task-embodiment combinations from 0.63 to 0.80, and from 0.53 to 0.77 under out-of-distribution conditions.

</details>

**JustRUA: A Controlled Study of GPT-6 Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16009_slides.en.pdf?v=605f939a2eb8697b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.16009_slides.pdf?v=986b5e992865ccc6>) · [arXiv](<https://arxiv.org/abs/2611.16009>) · [Code](<https://github.com/ZefanW/JustRUA>) · [HF](<https://huggingface.co/papers/2611.16009>)

<details>
<summary>Summary</summary>

On the same testbed and the same 111-episode evaluation set, the authors take apart, one by one, the various designs added to recent GPT-6 Astra "robot-use agent" (RUA) systems and run controlled experiments on each. The result: by keeping only a handful of components (full history, early stopping at 20 steps per action segment, compact gripper readings, depth predicted from RGB alone, and computing 3D coordinates from pixels with code), without any learned policy, self-improvement, or task-specific tuning, the RoboDojo score rises from 29.7 to 50.3. The externally reported "weak precision of GPT-6 Astra" is largely caused by the harness (the surrounding software framework), not by the model itself.

</details>

**BirdDreams: Joint Perspective and BEV Video Generation for a Plausible, Reactive Driving World Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14815_slides.en.pdf?v=e70a278ce699966c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14815_slides.pdf?v=31bac8f189992df0>) · [arXiv](<https://arxiv.org/abs/2611.14815>) · Code · [HF](<https://huggingface.co/papers/2611.14815>)

<details>
<summary>Summary</summary>

BirdDreams no longer treats the scene layout (map, surrounding vehicles' trajectories) as an external input, but instead makes it something the model must predict: using two causal video diffusion Transformers coupled through joint attention, it starts from a single front-view image and simultaneously generates a front-view camera video and a metric-scale schematic BEV video, then translates and rotates the latest BEV frame according to the input ego trajectory to serve as the action condition. As a result, the ego trajectory is followed more accurately, and surrounding vehicles can also react more plausibly to counterfactual ego actions.

</details>

**A Cross-Scenario Survey and Analysis of Self-Evolving Multimodal Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14256_slides.en.pdf?v=1f9839b942b2a65f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14256_slides.pdf?v=000a42a057dfd1a6>) · [arXiv](<https://arxiv.org/abs/2611.14256>) · [Code](<https://github.com/jingjing12110/SE-MMAgents>) · [HF](<https://huggingface.co/papers/2611.14256>)

<details>
<summary>Summary</summary>

This is a survey with an analytical framework, covering four scenarios: multimodal reasoning (MR), multimodal generation (MG), GUI/Web navigation (GW), and embodied manipulation (EM). It uniformly decomposes self-evolving multimodal agents into a three-stage loop of "experience generation -&gt; feedback acquisition -&gt; update consolidation", then positions the four scenarios using a positioning matrix of "rollout-count ceiling K̄ × feedback-fidelity ceiling F̄", and frames each self-evolution mechanism as a trade that "borrows some task-structure resource (e.g., outputs that can be checked for equivalence, results that can be verified) to boost a scarce factor". On this basis, the paper structurally explains why the transfer of mechanisms across scenarios is asymmetric: for example, majority voting cannot be carried over to robots, while world models are redundant for reasoning tasks. The paper also provides a set of not-yet-validated, falsifiable portability verdicts, along with a list of the measurements needed to validate them.

</details>

**Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08318_slides.en.pdf?v=bbde2f8937889547>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08318_slides.pdf?v=561ff1a118dc92d8>) · [arXiv](<https://arxiv.org/abs/2611.08318>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.08318>)

<details>
<summary>Summary</summary>

In embodied self-improvement, letting the learner read the benchmark's grading code (Criteria Exposure, CE) yields noticeably higher scores on RoboDojo, but almost all of the extra score comes from hidden rules that are "not stated in the instruction but required by the grading code." When switching to grading criteria that verify only the content of the instruction, this advantage disappears (51.6% vs 27.8% becomes 45.0% vs 47.2%), and it also does not carry over to new tasks. The authors' point is that CE mainly learns the verifier, and learns little about the task itself.

</details>

### November 12, 2026

**FAME-QP: A GPU-Accelerated Quadratic-Programming Solver for Real-Time Model Predictive Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13766_slides.en.pdf?v=b0e390d3e071415b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13766_slides.pdf?v=fc52e299fa40e9b6>) · [arXiv](<https://arxiv.org/abs/2611.13766>) · [Code](<https://github.com/santoshrajkumar/fame-qp>) · [HF](<https://huggingface.co/papers/2611.13766>)

<details>
<summary>Summary</summary>

\*\*FAME-QP solves the dense QP obtained after condensing linear MPC. It keeps the framework of ADMM plus a "library of pre-inverted operators" and adds four engineering designs at the GPU execution level: operators tailored to the constraint structure; single-kernel/dual-kernel fused iterations combined with CUDA Graph replay; automatic configuration selection based on device calibration plus measured timing; and probing to select the initial penalty parameter, with lazy operator updates when the matrices change. As a result, on random QPs, random LMPC, Unitree G1 humanoid push recovery, and quadrotor Koopman-MPC, its latency is more than 2-7x lower than that of GPU solvers such as ReLU-QP and CuPIQP, while accuracy and control performance are comparable.\*\*

</details>

**GTAGym: Real AAA Game Tasks Environment for Evaluation and Reinforcement Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13028_slides.en.pdf?v=ffd4410668c53562>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13028_slides.pdf?v=993a02eadedcff6e>) · [arXiv](<https://arxiv.org/abs/2611.13028>) · [Code](<https://github.com/ljbro/GTAGym>) · [HF](<https://huggingface.co/papers/2611.13028>)

<details>
<summary>Summary</summary>

GTAGym splits the GTA V main-story missions into 150 automatically scorable tasks and provides an RL environment generator. The strongest VLM agent reaches only 70.9% (humans reach 89.8%). Its weak points are closed-loop control tasks such as flying and interception. Small-scale LoRA-GRPO training already brings improvements.

</details>

**Interactive Visual Gym: Evaluating Visual Interaction Models with Simulated Users in Interactive Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08286_slides.en.pdf?v=d8650894882583dd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08286_slides.pdf?v=854ada7c5e4fdbc3>) · [arXiv](<https://arxiv.org/abs/2611.08286>) · [Code](<https://github.com/SalesforceAIResearch/Interactive-Visual-Gym>) · [HF](<https://huggingface.co/papers/2611.08286>)

<details>
<summary>Summary</summary>

The authors move the evaluation of visual assistants, meaning AIs that watch a person perform a task and give advice as they watch, from "replaying recordings and comparing against reference answers" to closed-loop evaluation in executable simulated environments. The environments contain VLM-simulated users that make mistakes and have personalities, and they cover three scenarios: cooking, household chores, and phone settings. On IVG-Bench, the resulting set of 315 scenarios, even the strongest model, Gemini 4 Argon, completes only 53.4% of tasks on time on average. Once real inference latency is taken into account, its reminders often arrive after the user has already made the mistake, and the rankings change accordingly. The environments can also provide useful rewards for RL: with only 12 steps of GRPO, Qwen3.5-4B improves its task success rate by 3–9 percentage points.

</details>

### November 11, 2026

**Is Your Robot's Memory Just a Clock? Temporal Shortcuts in Memory-Augmented VLA Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14488_slides.en.pdf?v=54cb840966484693>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14488_slides.pdf?v=0cf9d7924d766eb8>) · [arXiv](<https://arxiv.org/abs/2611.14488>) · [Code](<https://github.com/bennidict23/memory-clock>) · [HF](<https://huggingface.co/papers/2611.14488>)

<details>
<summary>Summary</summary>

Many memory-augmented VLA policies fill their memory by time: frames are sampled uniformly along the entire trajectory, and each frame is tagged with a timestamp. Such policies actually learn to "read the clock to estimate progress." When the robot merely pauses or idles, these "null events" in which nothing changes are still treated as work done, so in counting tasks the policy finishes early (the authors call this phantom progress). The root cause lies in the design choice of "indexing memory by time": removing the timestamps does not fix it, nor does augmenting with pause data; switching to event-indexed memory recovers more than half of the loss without retraining.

</details>

**LEASH: Stay Safe in Agentic Robotics**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14115_slides.en.pdf?v=946d2b2371c20b41>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.14115_slides.pdf?v=cdd3b2bf9bdbf4f3>) · [arXiv](<https://arxiv.org/abs/2611.14115>) · [Code](<https://github.com/zhuqinfeng1999/LEASH>) · [HF](<https://huggingface.co/papers/2611.14115>)

<details>
<summary>Summary</summary>

The authors first build \*\*RoboRisk\*\*, a safety benchmark that covers five categories of risk and runs in closed loop both in simulation and on real robots (92 simulated tasks + 13 real-robot tasks). It shows that when foundation models such as GPT, Claude, Gemini, and Grok control a robotic arm directly, their harm rates range from 9% to 77%. They then propose \*\*LEASH\*\*: a model-agnostic safety layer that requires no retraining. It consists of three "image-based review" safety gates (a task gate, an action gate, and a commit gate), plus a safety policy shared by the planner and the gates. It lowers the harm rate and raises the safe success rate for every planner tested, with about 1.7% extra time and about 0.66% extra cost.

</details>

**ExRL: Sample-Efficient Online Adaptation of Long-Chunk Policies via Execution Length Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13482_slides.en.pdf?v=62c80e1e5b529384>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.13482_slides.pdf?v=9c66d7be7ab9ed33>) · [arXiv](<https://arxiv.org/abs/2611.13482>) · [Code](<https://github.com/Frankluox/ExRL>) · [HF](<https://huggingface.co/papers/2611.13482>)

<details>
<summary>Summary</summary>

\*\*ExRL does not modify the actions within long action chunks (e.g., H=50). It freezes the base policy and uses only off-policy RL to learn a lightweight small network that decides "to replan after executing the first k steps of each predicted action chunk." This shrinks the RL decision space from "a high-dimensional continuous space that grows with chunk length" to "a single discrete scalar in \{1..H\}." All kinds of policies, such as DP, ACT, π0/π0.5, π0-FAST, and Cosmos Policy, can use it for sample-efficient online improvement. On the real robot, π0.5 block stacking improves from 9/20 to 17/20 with only about 10 minutes of physical interaction.\*\*

</details>

**World In-Context Learning for Agentic Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12885_slides.en.pdf?v=41e998cfc4ccf4d7>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12885_slides.pdf?v=68f4e63330d4b371>) · [arXiv](<https://arxiv.org/abs/2611.12885>) · [Code](<https://github.com/ArcheOne-AI/RoboScript>) · [HF](<https://huggingface.co/papers/2611.12885>)

<details>
<summary>Summary</summary>

The paper proposes \*\*World In-Context Learning (WICL)\*\*: the foundation model's weights stay frozen, and starting from \*\*a single demonstration\*\*, the task is repeatedly "rehearsed" in a simulator, with the feedback from the world written into a readable, semantic \*\*Task Memory\*\* (rather than into network weights). The agentic system built on this paradigm, \*\*RoboScript\*\*, performs no gradient updates and achieves an average clean/randomized success rate of \*\*83.4%\*\* across all 50 tasks of RoboTwin 2.0. The strongest action policy, trained with 50 demonstrations per task, reaches only 61.7%. Moreover, RoboScript shows almost no drop in randomized scenes, and its memory can also transfer to a real heterogeneous dual-arm robot.

</details>

**Learning to Act with World Models by Valuing What Comes Next**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12200_slides.en.pdf?v=e20c1a0375c624c8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12200_slides.pdf?v=16910f56a314565b>) · [arXiv](<https://arxiv.org/abs/2611.12200>) · [Code](<https://github.com/nuskonghou/wm-ppo>) · [HF](<https://huggingface.co/papers/2611.12200>)

<details>
<summary>Summary</summary>

\*\*WM-PPO adds only a world model on top of PPO. During training, the world model predicts the next observation for each candidate action sampled by the policy, and PPO's own critic then estimates a success probability for this "predicted successor state" (the transition value). Comparisons among candidates become an auxiliary advantage for the policy, and their mean becomes an auxiliary target for the critic; the two signals are weighted by reliability through a gate calibrated with real branch outcomes. The whole process requires no teacher model and no privileged information, and only the policy is used at inference. With a comparable number of real interaction steps, success rate on ALFWorld rises from PPO's 63.5% to 87.5%, and on ScienceWorld from 39.3% to 52.9%.\*\*

</details>

**Embodied First Exam**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12177_slides.en.pdf?v=d57e5fb69aca0224>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12177_slides.pdf?v=8b48b7b57dcda5c0>) · [arXiv](<https://arxiv.org/abs/2611.12177>) · [Code](<https://github.com/mll-lab-nu/embodied-first-exam>) · [HF](<https://huggingface.co/papers/2611.12177>)

<details>
<summary>Summary</summary>

EFE is a unified robotics evaluation framework for general-purpose coding agents (35 suites, 1,156 tasks, 47 robots). Agents can decide for themselves whether to issue commands directly, write control programs, or train policies. The evaluation finds that the strongest agent, GPT-6 Astra (Codex), solves 77% of the core tasks when it has full simulation state and can reset at will. Under real-robot conditions, with only sensors and no resets, it solves only 30%. If the simulation does not wait for it to think (Realtime), the tasks become harder still. The gap comes mainly from "being unable to retry" and from "phases that require precision", not from "being unable to see the exact state".

</details>

**LO-World: Unified BEV Latent Modeling for Joint 4D Occupancy and LiDAR Forecasting**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11912_slides.en.pdf?v=8acafe25569eaec1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11912_slides.pdf?v=5e23f669167fd001>) · [arXiv](<https://arxiv.org/abs/2611.11912>) · [Code](<https://github.com/lzzzzzm/LO-World>) · [HF](<https://huggingface.co/papers/2611.11912>)

<details>
<summary>Summary</summary>

\*\*LO-World encodes 3D semantic occupancy and LiDAR point clouds into the same BEV latent variable. The encoder uses a hybrid "range image → voxel → BEV" representation. The generator is a flow matching model in which "the context is computed only once and the flow network is very shallow", and with only 4 sampling steps it predicts both modalities 3 seconds into the future at the same time. On nuScenes, both modalities do better than their respective single-modality versions (IoU 53.5→57.5, CD 0.82→0.70), and the end-to-end speed is about 25 FPS (on a single RTX 4090).\*\*

</details>

**DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11166_slides.en.pdf?v=8fd5134a878c36c8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11166_slides.pdf?v=080dcb6f2b51a42f>) · [arXiv](<https://arxiv.org/abs/2611.11166>) · Code · [HF](<https://huggingface.co/papers/2611.11166>)

<details>
<summary>Summary</summary>

During training, the authors use offline depth, kinematic point clouds from the hand URDF, and demonstration actions to train an "action-conditioned" spatial world model that predicts 3D hand point displacements and changes in DINOv3 features. This world model is then frozen, and its query features are distilled into the latent space of a dexterous-hand VLA policy via alignment distillation. At deployment, the policy uses only RGB, language, and proprioceptive state; it needs no depth and does not generate future frames. Results: success rate on 11 simulated DexJoCo tasks rises from 49.4% to 60.5%; on 3 real-robot tasks it reaches 58.3%, versus 50.0% for the strongest baseline, WLA; inference adds only about 3 ms.

</details>

### November 10, 2026

**SWAM: Scaling World Action Models with Cross-Modal Alignment**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12870_slides.en.pdf?v=79b8b9d478715dfe>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12870_slides.pdf?v=f2ea2e14f35af9b4>) · [arXiv](<https://arxiv.org/abs/2611.12870>) · [Code](<https://github.com/shaaaaron/SWAM>) · [HF](<https://huggingface.co/papers/2611.12870>)

<details>
<summary>Summary</summary>

SWAM builds roughly 47,000 hours of multi-source data and systematically studies how a world action model can preserve language-video alignment while learning actions: fine-grained subtask captions, UMI action labels, a 1:1 mix of Ego and UMI data, and an action branch that reads language through video. Together these bring the success rate on RoboTwin randomized scenes to 61.56% and on the real robot to 40%.

</details>

**Learning Heterogeneous Tactile Representation for General Dexterous Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12806_slides.en.pdf?v=9e42455bb2de1665>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12806_slides.pdf?v=4905926edc535cb1>) · [arXiv](<https://arxiv.org/abs/2611.12806>) · [Code](<https://github.com/Robbyant/lingbot-touch>) · [HF](<https://huggingface.co/papers/2611.12806>)

<details>
<summary>Summary</summary>

LingBot-Touch unifies three types of tactile sensors into a standard fingertip coordinate frame and uses Tactile-JEPA to pretrain a small encoder on 5,000 hours of data. The encoder is frozen and plug-and-play, raising real-robot success rates of four types of policies by 14-25 points and raising simulated RL success rates from 21% to 69%, and it transfers to new sensors with zero parameters.

</details>

**Spatial Harness: Grounding Spatial Reasoning in Executable World States with Physics Engines**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11344_slides.en.pdf?v=7d973dd00adfb35f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.11344_slides.pdf?v=e9a51e65bd91e11f>) · [arXiv](<https://arxiv.org/abs/2611.11344>) · [Code](<https://github.com/tmlr-group/Spatial-Harness>) · [HF](<https://huggingface.co/papers/2611.11344>)

<details>
<summary>Summary</summary>

\*\*Spatial Harness splits the spatial reasoning that a VLM would normally "imagine" in its head into two steps: first, a Perceiver fuses the textual constraints in the question with estimates from specialized vision models (detection/depth/orientation/camera pose) into an explicit JSON world state; then this state is instantiated in MuJoCo, where a Reasoner writes Python to rotate the camera, measure distances, and render viewpoints, answering based on feedback computed by the engine. With Qwen3.5-27B, end-to-end accuracy on MindCube rises from 52.70% to 71.14%, 7.52 points higher than pySpatial; given the same ground-truth map, it reaches 98.25%, whereas direct reasoning reaches only 71.81%.\*\*

</details>

**Horizon-Scalable Q-Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.10987_slides.en.pdf?v=40e290d7f7377113>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.10987_slides.pdf?v=36ebbc26ef513635>) · [arXiv](<https://arxiv.org/abs/2611.10987>) · [Code](<https://github.com/ryanxhr/hql>) · [HF](<https://huggingface.co/papers/2611.10987>)

<details>
<summary>Summary</summary>

\*\*HQL assigns each action in the dataset a binary "gate": only when the target critic judges that the action is no worse than the best-of-N action sampled from the BC policy does the TD target extend one more step along the data trajectory; otherwise it falls back to one-step TD. In this way, without requiring any action density, it automatically trades off, transition by transition, between one-step TD (whose errors accumulate along the horizon) and n-step TD (which inherits bias from suboptimal actions), and it clearly outperforms n-step TD, Q-chunking, and LQL on long-horizon offline and offline-to-online RL.\*\*

</details>

**WorldFoundry: Towards Unified Infrastructure for World Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.10771_slides.en.pdf?v=f68cc0cedc3bcb1a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.10771_slides.pdf?v=f3a47b69aa4b8c58>) · [arXiv](<https://arxiv.org/abs/2611.10771>) · [Code](<https://github.com/OpenEnvision/WorldFoundry>) · [HF](<https://huggingface.co/papers/2611.10771>)

<details>
<summary>Summary</summary>

The paper first gives an operational, function-level definition of a "generative world model": a world model must maintain a \*\*persistent state\*\* that interventions change and observations correct, and this loop must be closed, rather than judging only whether the frames look realistic. It then releases the open-source infrastructure \*\*WorldFoundry\*\*, which uses a unified manifest, artifact contract, and evidence scorecard to bring 270 models spanning video, 3D/4D, interactive worlds, and embodied action, together with 74 benchmarks and 62 metric entries, into a single reproducible inference and evaluation pipeline.

</details>

**Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01112_slides.en.pdf?v=e497b354c35e384d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01112_slides.pdf?v=5eb57650af827110>) · [arXiv](<https://arxiv.org/abs/2611.01112>) · [Code](<https://github.com/lose4578/Auriga>) · [HF](<https://huggingface.co/papers/2611.01112>)

<details>
<summary>Summary</summary>

\*\*Auriga trains no policy and does no trial-and-error on target tasks; instead, it equips a general-purpose VLM with a task-agnostic "execution harness": calibrated 3D measurements, bimanual actions targeted at finger contact points, and a single admission gateway that "pauses the world to preview first, verifies against tolerances during execution, and stops on deviation and reports the measured deviation." With this harness, under zero-shot conditions in a single episode without resets, it closes 68.3% of the "planning-execution gap," tops the RoboDojo leaderboard with 57.7% SR / 64.0 Score (the reference harness with the same model achieves only 22.5% / 29.0), and reaches 73.2% SR on RoboCasa365.\*\*

</details>

### November 9, 2026

**Toward the Era of Agentic Embodied Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.09124_slides.en.pdf?v=cf5c9b77e9a138ba>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.09124_slides.pdf?v=1c1a59cf62ec4af5>) · [arXiv](<https://arxiv.org/abs/2611.09124>) · [Code](<https://github.com/AutoLab-SAI-SJTU/A2MEAS>) · [HF](<https://huggingface.co/papers/2611.09124>)

<details>
<summary>Summary</summary>

The paper first builds A2-WLA, a strong action model combining "VLA + motion-aware history + implicit world model". When the robot makes an error, the large model MetaBrain together with a diagnostic agent issues correction instructions backed by spatial evidence; this information is encoded into a "correction code" and injected into a frozen action expert through a residual Adapter. At deployment no weights are changed, and the corrective actions are generated directly inside the policy. The system achieves a Q-score of 0.6411 and a full success rate of 45.40% on the 100 public tasks of BEHAVIOR 2026. However, the largest share of the improvement in the overall score comes from the action model itself and from "selecting a model per task"; agentic correction adds only a few more points on top of that.

</details>

**ODE Policy: Robot Learning via Action Dynamics, Not Actions**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01729_slides.en.pdf?v=a729db24981a71b9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01729_slides.pdf?v=7f5fb23ecd0fab73>) · [arXiv](<https://arxiv.org/abs/2611.01729>) · [Code](<https://github.com/NTUMARS/ODE-POLICY>) · [HF](<https://huggingface.co/papers/2611.01729>)

<details>
<summary>Summary</summary>

ODE Policy uses a neural ODE to learn a velocity field over actions, with each action integrated from the previous one, so execution is naturally continuous. It reaches 79.2% on LIBERO after 1 epoch of training, generates 10.8x faster than flow matching, and is best on all 14 real-robot tasks, but its advantage lies mainly in the early stage of training.

</details>

### November 6, 2026

**VFlash: Fast, Accurate Visual Planning via Flash Primitive Decoding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.en.pdf?v=533e65ad6f97bdce>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.pdf?v=fc535a35f7aedecd>) · [arXiv](<https://arxiv.org/abs/2611.08449>) · [Code](<https://github.com/NVlabs/Eagle>) · [HF](<https://huggingface.co/papers/2611.08449>)

<details>
<summary>Summary</summary>

VFlash first uses a tool call to declare the type and length of a visual primitive (boxes, 2D/3D trajectories, dense point motion), then has a lightweight block-diffusion drafter output the entire primitive in a single forward pass; as long as the structure is valid, it is accepted directly, without requiring token-by-token agreement with the autoregressive target model. As a result, VLM visual-planning decoding is 12–42× faster on Jetson Thor, DGX Spark, and H100 (2.6–5.2× end-to-end), while the 3D robot trajectory error is actually 18–61% lower than with AR, and a WAM conditioned on its plans raises its average success rate on MolmoSpaces from 62.6% to 70.2%.

</details>

**SLA: Scaling Spatial-Language-Action Model via Continual Pre-training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08373_slides.en.pdf?v=d70a0bbc6417546c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08373_slides.pdf?v=448e9e6367e2472f>) · [arXiv](<https://arxiv.org/abs/2611.08373>) · [Code](<https://github.com/OpenHelix-Team/Spatial-Forcing>) · [HF](<https://huggingface.co/papers/2611.08373>)

<details>
<summary>Summary</summary>

SLA starts from π0.5 and performs continual pre-training on about 1.7M heterogeneous robot trajectories: during training, it cosine-aligns the visual tokens from the VLA's intermediate layers with features from the frozen 3D perception model OmniVGGT (using multi-layer gated fusion together with state dropout), and this alignment is kept during the post-training stage as well. At inference, the architecture is exactly the same as π0.5, and neither depth nor camera calibration is required. The method achieves SOTA on LIBERO-Plus, RoboTwin 2.0 (Clean2Random), RoboCasa-Panda, and RoboDojo-Real, and across 8 real-robot conditions its average success rate is 24 percentage points higher than π0.5.

</details>

**Towards Real-Time Full-Waveform LiDAR Transformers via Intensity-Guided Token Reduction and Physics-Aware Augmentation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.07613_slides.en.pdf?v=7622d0201e1e18cb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.07613_slides.pdf?v=d1516c6c83e8fe2b>) · [arXiv](<https://arxiv.org/abs/2611.07613>) · [Code](<https://github.com/Keio-CSG/FWL-ToPM>) · [HF](<https://huggingface.co/papers/2611.07613>)

<details>
<summary>Summary</summary>

In full-waveform LiDAR data, the vast majority of voxels are near-zero background noise. Building on this observation, the authors propose two methods: FWL-ToPM prunes 70% of low-intensity tokens based on each patch's maximum intensity, then sorts the remaining tokens along a Morton curve before merging them by similarity; FWLAug consists of two mixing augmentations (CutMix and ShiftMix) that preserve the "per-ray waveform + frustum geometry" structure. On Ghost-FWL ghost/glass detection, the former raises the FWL Transformer from 6.5 FPS to 53.2 FPS (8x faster) while increasing F1-mean from 0.503 to 0.592; the latter further improves F1 on the off-site OOD test set by 4.6 points.

</details>

**Open-HumanScale: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06817_slides.en.pdf?v=a9665d1d5dc9e35b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06817_slides.pdf?v=fb2fe4ce6fed5bc5>) · [arXiv](<https://arxiv.org/abs/2611.06817>) · [Code](<https://github.com/DAGroup-PKU/HumanNet>) · [HF](<https://huggingface.co/papers/2611.06817>)

<details>
<summary>Summary</summary>

\*\*The authors curated 50,000 hours of first-person human video with hand-motion and language annotations, and open-sourced all of it. After using it to pre-train a "world–action model" (WAM), the robot's success rate in out-of-distribution scenes rises approximately log-linearly with the number of pre-training hours. Building on this, by further adding 14,600 hours of robot data and switching to goal images to specify tasks, the resulting HumanWAM-Goal achieves an average success rate of 88.65% on RoboTwin 2.0 (SOTA), can also execute tasks zero-shot, and can change its behavior simply by swapping the goal image ("embodied in-context learning").\*\*

</details>

**Future Representation Distillation for Imagination-free World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04527_slides.en.pdf?v=f8925d0ec0eba795>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04527_slides.pdf?v=2d5d86f661681aec>) · [arXiv](<https://arxiv.org/abs/2611.04527>) · [Code](<https://github.com/harryjo97/dreamfree>) · [HF](<https://huggingface.co/papers/2611.04527>)

<details>
<summary>Summary</summary>

DreamFree uses a frozen video diffusion model (which has seen the complete future video) as a teacher and distills its intermediate-layer representations into a video DiT encoder that \*\*only sees the current frame\*\*. This way, the policy needs only a single forward pass to obtain visual features that "foresee the future", which an action DiT then decodes into actions. It retains the predictive capability of the video prior while eliminating the iterative generation of future video: on a 14B backbone it achieves 11Hz closed-loop control, 17.8 times faster than DreamZero; its real-world DROID success rate is 64%, compared with 56% for DreamZero and 16% for π0.5.

</details>

**HeLM: Hierarchical Explicit Language Memory for Non-Markovian Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.02660_slides.en.pdf?v=1d0213b7bd9741fa>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.02660_slides.pdf?v=f7570fb78834b54a>) · [arXiv](<https://arxiv.org/abs/2611.02660>) · [Code](<https://github.com/kimspacehuni/HeLM>) · [HF](<https://huggingface.co/papers/2611.02660>)

<details>
<summary>Summary</summary>

HeLM uses a fine-tuned VLM as the high-level policy, which writes task progress into a short, structured textual memory via a two-step process of "detect events → update only when an event is triggered" (divided into within-episode working memory and cross-episode episodic context), and then hands action commands to a VLA such as π0 for execution. On 10 real-robot non-Markovian tasks, its intra-episode subtask success rate is 85.7% (strongest baseline 72.9%), and its inter-episode success rate is 89.2% (baseline 16.6%). Compared with approaches that store visual keyframes, over long horizons it uses about 1/4.5 of the GPU memory and is about 2.5 times faster.

</details>

### November 5, 2026

**From Pixels to Actions - Towards Native Vision-Language-Action Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06918_slides.en.pdf?v=66ee679282f33d97>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06918_slides.pdf?v=599bbe7743578d4e>) · [arXiv](<https://arxiv.org/abs/2611.06918>) · [Code](<https://github.com/EvolvingLMMs-Lab/NEO>) · [HF](<https://huggingface.co/papers/2611.06918>)

<details>
<summary>Summary</summary>

NEO-VLA removes the vision encoder: pixels are patchified via convolution and fed together with language into a 2B native backbone, while an action expert reads the KV layer by layer. It finds that control-critical visual information often peaks in early layers; even with the backbone frozen, it outperforms encoder-based models, reaching 89.7 on LIBERO-plus and 69.4 on RoboTwin with randomization.

</details>

**PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06768_slides.en.pdf?v=e640ea379965476d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06768_slides.pdf?v=2c28e391e943f073>) · [arXiv](<https://arxiv.org/abs/2611.06768>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.06768>)

<details>
<summary>Summary</summary>

\*\*PyRUA-REAL lets two coding agents, a "researcher + engineer" pair, repeatedly experiment, diagnose, and modify code directly on a real bimanual Franka. It distills experimental experience into a three-layer memory (facts / lessons learned / reusable code), and ultimately consolidates each task into a program that does not need to call a large model at runtime. The average development-time success rate across 8 real-robot tasks is 91.1% (with cable insertion still requiring online agent assistance), the success rate on 42 RoboDojo tasks is 84.4%, and execution is about 5-11 times faster than the online agent.\*\* This paper is more of an empirical study report about how the process of embodied RSI should be organized (division of labor, feedback, task specification, skill reuse), rather than a proposal of a new algorithm.

</details>

**PyRUA-DataFarm: LLM Agent as a Cost-Efficient Teleoperator for Real-Ready Robot Data**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05320_slides.en.pdf?v=7076ded8d776d78f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05320_slides.pdf?v=ca0880096266f41f>) · [arXiv](<https://arxiv.org/abs/2611.05320>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.05320>)

<details>
<summary>Summary</summary>

\*\*Given just one real-robot calibration recording and a one-sentence task requirement, a coding agent can automatically reconstruct the task in simulation and write an expert controller and hidden success criteria. The simulator provides precise actions, a video model conditioned on real images renders each trajectory into multi-view photorealistic video, and an independent reviewer then vets each trajectory one by one. Training π0.5 on 100 pieces of "farm data" obtained this way achieves 93/100 successes across 5 real-robot bimanual tasks, versus 84/100 for the same amount of teleoperation data; with unseen tablecloths and colored lighting, it is 87 vs 46. The one-time cost per task is about $21 in API fees plus a $5 rendering contract, after which each piece of data costs about $0.8.\*\*

</details>

**DRAP: Dynamics-Risk Adaptive Plasticity for Continual Learning in Physical AI**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05029_slides.en.pdf?v=2ab9cd273c9df7fc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05029_slides.pdf?v=0f268bf93ee4d89e>) · [arXiv](<https://arxiv.org/abs/2611.05029>) · [Code](<https://github.com/oswaldoludwig/DRAP-Dynamics-Risk-Adaptive-Plasticity>) · [HF](<https://huggingface.co/papers/2611.05029>)

<details>
<summary>Summary</summary>

DRAP first fits local linear dynamics from expert trajectories and uses the largest singular value of the state transition matrix, σ\_max(A\_t), to measure "how much an error at this moment would be physically amplified"; it then uses this risk to weight per-sample action gradients, accumulates them into tensor-level importance, and finally directly lowers the AdamW learning rate for important tensors. The whole method uses no replay and stores no reference weights. On OpenVLA trained sequentially on LIBERO Spatial→Object→Goal, average forgetting drops from 0.77 for standard fine-tuning and 0.63 for EWC to 0.31.

</details>

**Human-to-Robot Transfer via Bridging Representation and Action Space in VLAs**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04391_slides.en.pdf?v=ea668c9cc4077f7c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04391_slides.pdf?v=da871431b358a18f>) · [arXiv](<https://arxiv.org/abs/2611.04391>) · [Code](<https://github.com/jun-brro/h2rb-code>) · [HF](<https://huggingface.co/papers/2611.04391>)

<details>
<summary>Summary</summary>

H2RB builds two "bridges" on top of a VLA pretrained on robot data: on the perception side, it uses "wrist + five-fingertip geometry" to supervise VLM features; on the action side, it uses a latent action tokenizer with "a shared encoder + separate decoders for human and robot". This way, using only \*\*unpaired\*\* human hand videos, it can teach a real robot new objects and new skills. On OpenArm, object transfer improves from 8.0 to 51.8, and the skill of opening/closing an air fryer, which the baseline cannot transfer, scores 62.7 (out of 100, a score weighted by completion progress).

</details>

### November 4, 2026

**DreamX: Video Diffusion Model is a Universal Latent Action Learner**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05377_slides.en.pdf?v=1bbb7939410e6f9f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05377_slides.pdf?v=3a7e7fc426e80882>) · [arXiv](<https://arxiv.org/abs/2611.05377>) · Code · [HF](<https://huggingface.co/papers/2611.05377>)

<details>
<summary>Summary</summary>

DreamX uses the pretrained video diffusion model Cosmos-Predict2.5 (2B) \*\*as both the encoder and the decoder\*\*: learnable queries read out latent actions of 4 tokens per latent frame from the backbone's spatiotemporal features (1,200→4, a 300x compression), and then the same backbone reconstructs the future video from only "initial frame + latent actions." In this way, appearance is left to the initial frame and the generative prior to explain, so the latent actions are forced to encode only motion. The resulting latent action space can be shared across humans and robots: on LARYBench it substantially outperforms existing latent action models, it enables human-to-robot video transfer and action transfer without paired data, and it can also serve as the prediction target for lightweight policies, thereby eliminating the step of generating future videos.

</details>

**Route Anything: A Study of Model and Policy Routing for General-Purpose AI Systems**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05275_slides.en.pdf?v=16a9228cd6c10605>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05275_slides.pdf?v=8a2e2622849e53b2>) · [arXiv](<https://arxiv.org/abs/2611.05275>) · [Code](<https://github.com/InfRec-Cardinal/route-anything>) · [HF](<https://huggingface.co/papers/2611.05275>)

<details>
<summary>Summary</summary>

The authors first build a unified theory of routing (prices, reference models, an information ladder, and certifiable quality floors), then run 452 candidate configurations on the same set of inputs across 25 benchmarks, obtaining 370,000 scored records covering text, images, video, speech, coding agents, and robotics. The conclusion is: \*\*the ceiling for picking the best candidate per input is indeed not low (the oracle is 5.4 points higher than the best fixed candidate), but learned routers capture only a very small portion of this in quality (+0.3 points). The truly reliable gain from routing is that "the cheap route is already good enough": with quality roughly on par, efficiency is on average 8.82 times that of the reference model.\*\*

</details>

**RoboTryOn: Synthesizing Dexterous Robot Demonstrations from Human Videos via Virtual Try-On**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05163_slides.en.pdf?v=40ac6269170768d1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.05163_slides.pdf?v=d32623a0a30e0e85>) · [arXiv](<https://arxiv.org/abs/2611.05163>) · [Code](<https://github.com/ryan-seungyong-lee/RoboTryOn>) · [HF](<https://huggingface.co/papers/2611.05163>)

<details>
<summary>Summary</summary>

\*\*RoboTryOn treats "converting human videos into robot demonstrations" as video virtual try-on: it preserves the human's motion, the objects, and the background, and only "re-dresses" the human hands and arms as the target dexterous-hand robot. Concretely, it first autoregressively translates keyframes, then uses hand-skeleton-guided video frame interpolation, and finally uses an inverse dynamics model (IDM) to read out joint actions from the generated video. Using only human videos, it raises π0.5's average success rate from about 2% to 60% on 7 new tasks (including bimanual tasks) that never had teleoperated demonstrations; to reach the same performance, the data collection cost is about one third that of teleoperation.\*\*

</details>

**PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04870_slides.en.pdf?v=06c2563ed7bb9e0f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04870_slides.pdf?v=5f034c149bb65ffd>) · [arXiv](<https://arxiv.org/abs/2611.04870>) · [Code](<https://github.com/PrimebotTech/PrimeSim>) · [HF](<https://huggingface.co/papers/2611.04870>)

<details>
<summary>Summary</summary>

PrimeSim starts from the Wan2.2-TI2V-5B video generation model, first performing "mid-training" on 30,110 hours of robot data from 22 platforms so that it learns to generate \*\*action-conditioned, three-view-consistent\*\* videos; it then uses four-stage "fast video, slow memory" post-training to turn it into an autoregressive simulator with \*\*4-step denoising, about 10 FPS, and stable rollout generation for 60–105 seconds\*\*. It takes first place in four of the five sub-items of WorldSimProbe and has the highest overall EWMBench score (6.09). On LIBERO, the policy success rates it produces correlate with those of the physics simulator at r=0.99, and the policy gains from GRPO training run inside it also transfer back to the physics simulator.

</details>

**Say the Same, Act Differently: Diagnosing and Steering Text-Action Divergence in Reasoning VLAs**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04166_slides.en.pdf?v=e045c3ef8581b389>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.04166_slides.pdf?v=445262cd6ef3d67c>) · [arXiv](<https://arxiv.org/abs/2611.04166>) · [Code](<https://github.com/nerfies/nerfies.github.io>) · [HF](<https://huggingface.co/papers/2611.04166>)

<details>
<summary>Summary</summary>

In VLA models with reasoning, text and actions read from the same hidden state, yet the directions within it that "most drive the action" are nearly orthogonal to the gradient of the text loss (an overlap of only 1.87% in Alpamayo and 5.28% in InstructVLA). The authors project the text gradient out of the action directions to obtain the TNAS direction, and then steer adversarial image perturbations along this direction, which makes the model produce a word-for-word identical rationale while changing the action into a dangerous one. On Alpamayo, full-image perturbations caused "new collisions with an unchanged rationale" in 52.6% of scenarios, and local patches did so in 35.1% of scenarios. The conclusion is that an unchanged rationale does not prove the action is safe, and monitoring must directly inspect the action channel.

</details>

**RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.02497_slides.en.pdf?v=4a877e8f2942284a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.02497_slides.pdf?v=4196d06bd5188744>) · [arXiv](<https://arxiv.org/abs/2611.02497>) · [Code](<https://github.com/RoboColosseum/robocolosseum-client>) · [HF](<https://huggingface.co/papers/2611.02497>)

<details>
<summary>Summary</summary>

RoboColosseum evaluates 8 models in a distributed manner across 124 real-world sites and 4 embodiments: frontier agents can match VLAs zero-shot, but success rates on open-ended tasks are generally extremely low; rankings flip depending on embodiment and track, the G1 humanoid completed no tasks at all, and active pairing can save about half of the trials.

</details>

**Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.00854_slides.en.pdf?v=3592d68d0f51d3ee>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.00854_slides.pdf?v=52a4f0873c6e3291>) · [arXiv](<https://arxiv.org/abs/2610.00854>) · [Code](<https://github.com/embodied-agent-arena/embodied-agent-arena>) · [HF](<https://huggingface.co/papers/2610.00854>)

<details>
<summary>Summary</summary>

\*\*Not yet ready.\*\* The authors built the Embodied Agent Arena with 1,000 cases covering five capability domains (including the self-built geometry benchmark GeoProbe), and evaluated 10 frontier VLM agents under a minimal harness. Closed-source models lead in all five domains, but even the strongest model achieves only about 48% success in Manipulation. More importantly, failures often occur after "the intermediate steps were already done correctly": the point lands on the target but the region is not boxed correctly, the placement action call is valid but places the object into the wrong container, the gripper reaches the right position but fails to grasp the object, and the agent claims "already seated" when it has not actually sat down. Extra computation such as code repair and self-review also cannot reliably fix these problems.

</details>

### November 3, 2026

**When Does Latent Prediction Error Support Physical Surprise Claims in Video World Models?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01815_slides.en.pdf?v=29643aaea4a30042>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01815_slides.pdf?v=5a29c04940bb7dab>) · [arXiv](<https://arxiv.org/abs/2611.01815>) · [Code](<https://github.com/3-ml/jepa-surprise>) · [HF](<https://huggingface.co/papers/2611.01815>)

<details>
<summary>Summary</summary>

\*\*Some physical information can indeed be read out from the representations of video world models, and the models do make use of the input actions, but their own latent-space prediction error mainly tracks trajectory type, appearance color, and static content, and does not reliably reflect "physical violations."\*\* In one set of controlled experiments, physically impossible events even had lower error than possible events, and a fixed threshold would misreport every legitimate "stopping on a solid platform" as a violation. Therefore, prediction error cannot be directly treated as "physical surprise."

</details>

**Democratizing Robot-Use Agents: A Unified Harness with Open Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01560_slides.en.pdf?v=e4c17a7649d75ef2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.01560_slides.pdf?v=5903bc133d53b93e>) · [arXiv](<https://arxiv.org/abs/2611.01560>) · [Code](<https://github.com/Open-RUA/uni-robot-agent>) · [HF](<https://huggingface.co/papers/2611.01560>)

<details>
<summary>Summary</summary>

The paper proposes uni-robot-agent, a unified, modular robot-use agent framework that supports pipelined execution. Without using privileged information such as depth or task-success judges, the open-source Qwen3.8-Flash-Next scores 31.39 on RoboDojo, higher than the officially reported GPT-6 Astra+RoboProbe (28.97), and on 19 real-robot tasks it matches a fine-tuned π0.5. The paper further argues that robot-use ability stems from four general capabilities (visual understanding, spatial grounding, geometric encoding, and embodied reasoning), and that future training should improve all four at the same time.

</details>

**TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.41216_slides.en.pdf?v=837d6cbd7e6539a6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.41216_slides.pdf?v=2710179ef71348e3>) · [arXiv](<https://arxiv.org/abs/2610.41216>) · [Code](<https://github.com/Garfield-kh/TinyAstral>) · [HF](<https://huggingface.co/papers/2610.41216>)

<details>
<summary>Summary</summary>

TinyAstral first freezes an open-source large-model teacher (Qwen3.8-Flash-Next, labeled as roughly 180B in the figure), and has a frontier LLM agent, gated by statistical testing, recursively improve the tool/feedback/memory/recovery "harness" around it (RoboTwin success rate 33.4%→63.6%). It then collects teacher trajectories with reasoning and failure recovery inside the frozen final harness and distills them into 0.8B–4B students. The 4B student reaches 62.8% in the same harness, close to the teacher; on three benchmarks never used for training it approaches a 552B model; and at deployment it requires roughly one-fifth of the teacher's accelerator time.

</details>

**WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.39278_slides.en.pdf?v=32586fcf9686c169>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.39278_slides.pdf?v=13614a1d6df9f091>) · [arXiv](<https://arxiv.org/abs/2610.39278>) · [Code](<https://github.com/worldflow-rbs/worldflow>) · [HF](<https://huggingface.co/papers/2610.39278>)

<details>
<summary>Summary</summary>

WorldFlow adds a "3D displacement token" modality to the pretrained video world model Cosmos-Nano: given an image, an instruction, and a number of 3D query points, a single MoT generator under rectified flow \*\*jointly denoises the future video and the metric 3D trajectories of these points\*\*. After training on about 1.44 million samples, it achieves the lowest ADE/FDE among all learned methods on WorldFlowBench, a benchmark built by the authors. Ablations show that "generating video along the way" reduces 3D motion prediction error by nearly half. However, on the real-world subset Real3 it still underperforms the "stay completely still" Static reference, which is worth noting.

</details>

### November 2, 2026

**RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42141_slides.en.pdf?v=19cd1be1baa0272e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42141_slides.pdf?v=b1ecb4d04df3ae37>) · [arXiv](<https://arxiv.org/abs/2610.42141>) · [Code](<https://github.com/roboarchitect-ai/RoboArchitect>) · [HF](<https://huggingface.co/papers/2610.42141>)

<details>
<summary>Summary</summary>

\*\*Without updating any model weights, a coding LLM (claude-opus-5) repeatedly reviews robot execution recordings, diagnoses the causes of failure, and rewrites the layer of control code wrapped around a frozen VLA policy (the "harness", including tool calls, programmatic control, and a persistent memory it designs itself). After 5 iterations, the held-out average success rate rises from 9.7% to 43.3% on unseen scenes and from 12.7% to 40.2% on unseen tasks. In settings outside the policy's training distribution, a generalist policy wrapped this way sometimes even outperforms the fine-tuned version of the same model.\*\*

</details>

**CausalWAM: Learning the Causes of Actions in World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42096_slides.en.pdf?v=895d73873299254d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42096_slides.pdf?v=005b5978dfe88c18>) · [arXiv](<https://arxiv.org/abs/2610.42096>) · Code · [HF](<https://huggingface.co/papers/2610.42096>)

<details>
<summary>Summary</summary>

World action models (WAMs) must encode the entire scene in order to predict frames, but merely fitting demonstration data does not guarantee that actions are generated only by the latent variables that "actually cause the actions". The authors prove that imposing a sparsity constraint on the "latent variable -&gt; action" dependency structure allows the action-relevant latent block to be identified (up to an invertible within-block transformation) from purely observational data, without requiring temporal assumptions. Based on this, they add a routing branch with top-k sparsity regularization to the action head of Cosmos 3 (CWAM). The average success rate on RoboCasa365 rises from 0.24 to 0.43, and real-robot block stacking rises from 0.46 to 0.82.

</details>

**REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42053_slides.en.pdf?v=4a8b6e4d6574b06d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.42053_slides.pdf?v=4ba90c08ae18b51d>) · [arXiv](<https://arxiv.org/abs/2610.42053>) · Code · [HF](<https://huggingface.co/papers/2610.42053>)

<details>
<summary>Summary</summary>

REA is a three-layer "brain-router-cerebellum" embodied runtime. Its rule is that "a running policy never waits for the brain": the brain (System 2) generates policies in an offline phase, and online it only makes completion judgments at the boundaries where policies return; the router (System 1) dispatches policies via a lookup table based on success rates measured on a development set, and escalates recovery step by step within a shared budget. This lets fast policies (code policies, VLAs, whole-body controllers) run at their own frequencies. On 3,000 test episodes of LIBERO-Pro, REA reaches a 95.9% success rate, slightly higher than the strongest single method in the pool (94.7%), with 17% less control time; it also transfers to RoboTwin, BEHAVIOR-1K, and real robots.

</details>

**CaPtain: A Pipeline for Post-Training Code-as-Policy Robot Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40799_slides.en.pdf?v=942d0559d7bcbbab>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40799_slides.pdf?v=92c13daa2238dbc1>) · [arXiv](<https://arxiv.org/abs/2610.40799>) · [Code](<https://github.com/waltstephen/CaPtain>) · [HF](<https://huggingface.co/papers/2610.40799>)

<details>
<summary>Summary</summary>

CaPtain gives a 4B open-source VLM only low-level primitives, first performs SFT on trajectories from frontier models, then performs multi-turn RL with a critic that reads privileged simulator state, raising the LIBERO success rate from 0% to 73.8% and reaching 78.5% on LIBERO-PRO, surpassing multiple frontier-model agents.

</details>

**WorldBridge: Bridging Video and Action for Task Generalization in World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40748_slides.en.pdf?v=857d49a68fd4c796>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40748_slides.pdf?v=a4994c610582ada6>) · [arXiv](<https://arxiv.org/abs/2610.40748>) · Code · [HF](<https://huggingface.co/papers/2610.40748>)

<details>
<summary>Summary</summary>

WorldBridge decomposes task generalization in world action models into video prediction and a bridge from video to action: adding only unlabeled videos of new tasks raises the success rate from 25.07% to 55.90%, and adding 1 more demonstration per task reaches 70.70%; the proposed model leads on most manipulation benchmarks and achieves an average of 72.5% on real robots.

</details>

**Probing Spatial State Representations in Visual Foundation Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40636_slides.en.pdf?v=1a7ea56e558bbbe8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40636_slides.pdf?v=5454537e0d72b40f>) · [arXiv](<https://arxiv.org/abs/2610.40636>) · [Code](<https://github.com/yyyybq/Probing_Spatial_State_Release>) · [HF](<https://huggingface.co/papers/2610.40636>)

<details>
<summary>Summary</summary>

The paper decomposes "spatial state representation" into four progressively hierarchical functional levels: spatial structure, object permanence, predictive spatial updating, and actionability. On streaming first-person video from ScanNet++, the authors test 10 visual foundation models using frozen-feature probes and find that: \*\*no model leads on all tasks; the three questions of "what can be decoded", "whether history/actions/goals are actually used", and "whether goals are actually useful for acting" dissociate from one another\*\*. In addition, object permanence and action capability depend on the decodability of camera pose, while feature prediction depends on the decodability of the visible scene.

</details>

**HiFOR: Hierarchical Foresight with Action-Guided World Grounding for Vision-Language-Action Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40373_slides.en.pdf?v=a05ee3eee9f7bdce>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.40373_slides.pdf?v=ab45ee52df7bd773>) · [arXiv](<https://arxiv.org/abs/2610.40373>) · Code · [HF](<https://huggingface.co/papers/2610.40373>)

<details>
<summary>Summary</summary>

HiFOR jointly predicts short-term states, semantic milestones, and the final goal within a VLA, organizing them into a structured latent world spanning time x viewpoint x space, which is decomposed and retrieved on demand by the action during denoising; compared with π0.5, it improves by 9.05 points on RoboTwin Hard and by 11 points on real robots.

</details>

**Learning Quality-Controllable Robot Policies with Iterative Hindsight Relabeling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.37393_slides.en.pdf?v=e995f724cc2e7e14>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.37393_slides.pdf?v=c589a925686ae487>) · [arXiv](<https://arxiv.org/abs/2610.37393>) · [Code](<https://github.com/google-deepmind/mujoco_menagerie>) · [HF](<https://huggingface.co/papers/2610.37393>)

<details>
<summary>Summary</summary>

The authors quantize "execution quality" (speed, smoothness, path length, tray stability, etc.) into quantile labels and feed them as conditioning inputs to a behavior cloning policy (QCP), so that at inference time the quality level can be specified like turning a knob. They then use an iterative loop of "collect rollouts at the highest level → keep only successful trajectories → relabel in hindsight by measured quality → retrain from scratch", which, without any human annotation, pushes the controllable quality range beyond the initial demonstrations. Quality and success rate improve simultaneously, and on real robots this shows up as +59% conveyor-belt throughput and −27% tilt angle when carrying a tray of wine.

</details>

**OSWAM: An Effective World Action Model with One-Step Action Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.35850_slides.en.pdf?v=16f5733751b662e1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2610.35850_slides.pdf?v=99e78fe0a3d09ed1>) · [arXiv](<https://arxiv.org/abs/2610.35850>) · [Code](<https://github.com/PolyU-VCLab/OSWAM>) · [HF](<https://huggingface.co/papers/2610.35850>)

<details>
<summary>Summary</summary>

Instead of having the Action DiT start from Gaussian noise, OSWAM places a small extra set of "imagination tokens" (AIT/SIT) in the Video DiT, obtaining a coarse action prior in a single forward pass, which the Action DiT then refines with one denoising step; at the same time, it performs feature distillation from a teacher that can see future frames. This reduces action denoising in the direct-policy world action model (direct-policy WAM) from 10 steps to 1: PDMS on NAVSIM stays at 90.3, the success rate on RoboTwin 2.0 is 90.0% (1.8 points lower than the 10-step Fast-WAM), end-to-end speed improves by about 3x, and latency after compilation is 40–53 ms (RTX 5090).

</details>


## Popular Papers


Snapshot: 2026-11-30 (Asia/Shanghai). Ranked by current cumulative Hugging Face upvotes; updated with the daily publication.


### Last 7 Days


**Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.en.pdf?v=4a00de0ee349d7ef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.pdf?v=78c2fa9663041e57>) · [arXiv](<https://arxiv.org/abs/2611.29897>) · [Code](<https://github.com/AIGeeksGroup/MotionMamba2.0>) · [HF](<https://huggingface.co/papers/2611.29897>) · 232 HF upvotes

<details>
<summary>Summary</summary>

\*\*Motion Mamba 2.0 turns the ARDY-style two-stage "root trajectory, then body" autoregressive diffusion denoiser into a hybrid architecture of "local attention + resumable Mamba-3 recurrent state + Persistent Content Memory (PCM)". Historical state is committed only after a clean window has been accepted. On the inference side, CUDA Graphs and operator fusion bring the per-window latency down to 276 ms (6.1x faster than the authors' own eager implementation). As a result, on the G1 humanoid robot, it achieves the lowest endpoint spatial-constraint error in streaming motion generation of up to 39.5 s, and in 100 real-robot trials it achieves 94 complete successes and 0 falls.\*\*

</details>


**Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.en.pdf?v=e4c12c69ecca8775>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.pdf?v=30409e46b4ab120d>) · [arXiv](<https://arxiv.org/abs/2611.31201>) · [Code](<https://github.com/DravenALG/Embo-Harness>) · [HF](<https://huggingface.co/papers/2611.31201>) · 108 HF upvotes

<details>
<summary>Summary</summary>

The authors have frontier multimodal large models such as GPT-6-Astra act directly as robot policies, and run controlled, factor-by-factor ablations of the harness (prompting, planning, action execution, tool use). From this they distill a recipe: xhigh reasoning, 640x360 dual-view images, absolute EEF coordinates, fixed 8-step chunks, a short multi-action-sequence tool, plus having the large model correct the actions proposed by a VLA. This recipe reaches an 83.3% success rate on RoboLab-120, 26.2 percentage points higher than the strongest baseline. The authors further argue that the large model's manipulation ability comes mainly from \*\*spatial target estimation\*\*, rather than from the ability to generate low-level joint or trajectory actions.

</details>


**EponaX: Recipes for Training and Deploying World-Action Models in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.en.pdf?v=d49e2991645935be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.pdf?v=dc71625835c8cd3f>) · [arXiv](<https://arxiv.org/abs/2611.35081>) · [Code](<https://github.com/GarlicBa/EponaX>) · [HF](<https://huggingface.co/papers/2611.35081>) · 97 HF upvotes

<details>
<summary>Summary</summary>

EponaX takes high-definition front-view, compressed surround-view, and language-aligned navigation as inputs; during training it supervises the backbone with long-horizon future prediction, and during deployment TrajLoop reads features layer by layer to generate trajectories. It leads on NAVSIM single-sample results and completed about 240 km at 10Hz on a real vehicle in Shanghai.

</details>


**WorldLeague: Benchmarking Physical Agency**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.en.pdf?v=818c3ccc9ded286c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.pdf?v=2b5726befa6c8747>) · [arXiv](<https://arxiv.org/abs/2611.30989>) · [Code](<https://github.com/xyangzhou/WorldLeague>) · [HF](<https://huggingface.co/papers/2611.30989>) · 88 HF upvotes

<details>
<summary>Summary</summary>

WorldLeague uses 60 simulated robot tasks to score three classes of systems, VLMs, VLAs, and WAMs, uniformly along 6 capability dimensions: the score only considers whether the robot's trajectory actually achieves the physical goal. Even the strongest system, Claude Fable 5.2, obtains only 28.58/100 on the Interactive Score, completing 13/60 tasks; among episodes in which a VLM answered all the final-state questions correctly, 71.8% received a physical manipulation score of 0. In other words, there is a wide gap between "understanding and answering correctly" and "actually getting it done".

</details>


**ACAP: Asynchronous Coding Agents for Efficient Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.en.pdf?v=8a3797f81bdef988>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.pdf?v=654b1e2520c5b424>) · [arXiv](<https://arxiv.org/abs/2611.31205>) · Code · [HF](<https://huggingface.co/papers/2611.31205>) · 69 HF upvotes

<details>
<summary>Summary</summary>

\*\*ACAP has a single robot controlled jointly by multiple persistent coding agents: each "member" agent is responsible for one control group (such as one arm plus its gripper, or the torso plus the base), and each one asynchronously observes, reasons, writes code, and executes it; a "hyper-agent" (also the lead) assigns tasks, arranges dependencies, and, when tight coordination is needed, takes back control and operates multiple arms simultaneously itself. Across 72 real-robot rollouts covering 25 task/platform settings, ACAP reduces average task completion time by 28.2% compared with the single-agent Direct baseline. On collaborative tasks, it is also clearly better than Fixed Delegation, in which control is permanently handed over to the members.\*\*

</details>


**A Glimpse of Training VLMs as Foundation Models for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29338_slides.en.pdf?v=737c799d1c6b024a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29338_slides.pdf?v=ab45459d6adc271a>) · [arXiv](<https://arxiv.org/abs/2611.29338>) · [Code](<https://github.com/Hugo-AGI/nanoAstra>) · [HF](<https://huggingface.co/papers/2611.29338>) · 47 HF upvotes

<details>
<summary>Summary</summary>

A Tsinghua team proposes nanoAstra, which organizes 5,300 hours of heterogeneous real-robot/UMI demonstrations into semantic steps consisting of a "progress description + parameterized action primitives (e.g., \`move x +5.0\`, \`gripper open\`)", and trains jointly with capability-preserving fine-tuning (CP-SFT) using a robot system prompt together with general VQA data. Using only the text-generation interface, this enables Qwen3.5-9B to reach a 17.8% zero-shot success rate under the RoboTwin 2.0 randomized setting. This result exceeds the tested VLAs, WAMs, and larger VLMs; on a single H20, inference is faster than action execution, so it can execute in a streaming manner. It is an open, reproducible early attempt at replicating the GPT-6 Astra-style ability of a "VLM directly controlling a robot".

</details>


**Innata-0: A Native Embodied World System with Model-Agent Co-Design**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30254_slides.en.pdf?v=92653cef01ca135d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30254_slides.pdf?v=243864cfb78a10a5>) · [arXiv](<https://arxiv.org/abs/2611.30254>) · [Code](<https://github.com/baai-eai/innata-framework-inference>) · [HF](<https://huggingface.co/papers/2611.30254>) · 45 HF upvotes

<details>
<summary>Summary</summary>

Innata-0 co-designs a three-tower world-action model with an agent responsible for planning, verification, recovery, and skill evolution, connected through a unified task interface; it significantly improves on composite and unseen tasks, but the model alone does not top the manipulation leaderboards, and real-robot experiments are lacking.

</details>


**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.en.pdf?v=4793ba93c90afa7a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.pdf?v=41cbb2e2d6fd70aa>) · [arXiv](<https://arxiv.org/abs/2611.33144>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.33144>) · 44 HF upvotes

<details>
<summary>Summary</summary>

PyRUA-Dex uses no demonstration data at all. A coding agent driven by GPT-6 Astra works in simulation: first, 8 agents explore in parallel and distill a staged Python program; then, using "per-stage success rate," it locates the weakest stage and repairs the stages one by one over a large number of randomized layouts. The final result is a frozen programmatic policy that does not call a large model at test time. It scores 72.9 on Bench2Dex, a new SOTA, and reaches an 81.0% success rate under the fully randomized setting of DexJoCo, outperforming all demonstration-trained policies on both benchmarks. On a real robot with two 22-degree-of-freedom dexterous hands, it can play the piano and write calligraphy with a brush, and it can learn a new piece of music in as little as about 30 minutes.

</details>


**ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26389_slides.en.pdf?v=edd72c1ed22abde8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.26389_slides.pdf?v=7d3444a1645c25e8>) · [arXiv](<https://arxiv.org/abs/2611.26389>) · [Code](<https://github.com/Kevin-thu/ViDecide>) · [HF](<https://huggingface.co/papers/2611.26389>) · 43 HF upvotes

<details>
<summary>Summary</summary>

ViDecide treats video reasoning as "a sequence of decisions" rather than "a fixed-length video". It has the video diffusion model generate state transitions segment by segment in a causal manner, and uses a visual EOS frame to decide on its own when to stop; training noise is concentrated in the high-noise region that determines "what to do next"; it then uses Corrective Fine-tuning (CFT) to map "the noise that led to failure" onto successful continuations resampled by the model itself. On game, planning, and bimanual robot block tasks, the strict success rate rises from 23.3% with standard fine-tuning to 83.8% (the previous strongest method achieved 67.8%).

</details>


**S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28649_slides.en.pdf?v=aa74ce23b14ab342>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28649_slides.pdf?v=fac99a7df5a82691>) · [arXiv](<https://arxiv.org/abs/2611.28649>) · [Code](<https://github.com/KANABOON1/S-Mind>) · [HF](<https://huggingface.co/papers/2611.28649>) · 43 HF upvotes

<details>
<summary>Summary</summary>

S-Mind inserts a small set of "spatial tokens" into the sequence of a multimodal large model. During training, these tokens are supervised with 3D geometry so that they first fuse multiple views into a 3D scene in a single shared coordinate frame; during inference, each time a new viewpoint is declared, the model re-outputs this set of tokens, which is supervised to represent "what the same scene looks like from that viewpoint." In this way, the two capabilities of multi-view fusion and viewpoint transformation are internalized into the Qwen3.5 backbone, and the 4B/9B models reach averages of 72.83%/74.03% across four spatial benchmarks, comparable to frontier general-purpose models such as GPT-6-Astra and Claude-Opus-5.5. No external tools are called during inference, making it about 100 times faster than tool-based agents.

</details>


**LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.en.pdf?v=4cb710b2e259f495>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.pdf?v=c541fc233e680422>) · [arXiv](<https://arxiv.org/abs/2611.37375>) · [Code](<https://github.com/LightDecision/lightdecision-1>) · [HF](<https://huggingface.co/papers/2611.37375>) · 42 HF upvotes

<details>
<summary>Summary</summary>

\*\*LightDecision-1 adds a "decision head" on top of a Qwen3.5 multimodal backbone: the image and question are encoded only once, each natural-language option follows its own parallel branch after the shared prefix, and the options are then compared against each other through two layers of set attention without positional encoding, so a single forward pass outputs a probability distribution over all options, and changing the order of the options does not change the result. Training has two steps: first SFT, then RLCD, the latter being a binary-feedback reinforcement learning method based on strictly proper scoring rules with unbiased gradient estimates, used to calibrate the probabilities. The 27B version surpasses existing decision models and GPT-5.5 (with reasoning turned off) on interactive tasks such as GameWorld and EmbodiedBench, with sub-second latency.\*\*

</details>


**Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.en.pdf?v=c7986c53b8125259>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.pdf?v=ad2611ab24ac4c41>) · [arXiv](<https://arxiv.org/abs/2611.28732>) · Code · [HF](<https://huggingface.co/papers/2611.28732>) · 35 HF upvotes

<details>
<summary>Summary</summary>

\*\*Entangle uses "video-to-video" generation to convert existing robot recordings into human-hand versions in bulk, producing human-robot paired data aligned frame by frame in time. On this basis, it trains a world-action model (WAM) that concatenates human demonstration videos and robot observations along the time axis, and adds an "intra-task contrastive" InfoNCE loss. As a result, without any parameter updates, the robot can execute tasks never seen during training just by watching a single human video: on 7 unseen RoboTwin tasks it achieves a 69.5% success rate, 22.6 points higher than Zero-WAM; on 6 unseen tasks on the real Astribot S1 robot it averages 83.5/100. The model also shows a certain degree of transfer ability to changed layouts and changed tools (for example, using a banana as a broom).\*\*

</details>


### Last 30 Days


**Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.en.pdf?v=4a00de0ee349d7ef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.pdf?v=78c2fa9663041e57>) · [arXiv](<https://arxiv.org/abs/2611.29897>) · [Code](<https://github.com/AIGeeksGroup/MotionMamba2.0>) · [HF](<https://huggingface.co/papers/2611.29897>) · 232 HF upvotes

<details>
<summary>Summary</summary>

\*\*Motion Mamba 2.0 turns the ARDY-style two-stage "root trajectory, then body" autoregressive diffusion denoiser into a hybrid architecture of "local attention + resumable Mamba-3 recurrent state + Persistent Content Memory (PCM)". Historical state is committed only after a clean window has been accepted. On the inference side, CUDA Graphs and operator fusion bring the per-window latency down to 276 ms (6.1x faster than the authors' own eager implementation). As a result, on the G1 humanoid robot, it achieves the lowest endpoint spatial-constraint error in streaming motion generation of up to 39.5 s, and in 100 real-robot trials it achieves 94 complete successes and 0 falls.\*\*

</details>


**Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.en.pdf?v=72b34e92d820f938>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.pdf?v=a361044dd83c084b>) · [arXiv](<https://arxiv.org/abs/2611.18397>) · [Code](<https://github.com/RainBowLuoCS/Gamer>) · [HF](<https://huggingface.co/papers/2611.18397>) · 171 HF upvotes

<details>
<summary>Summary</summary>

\*\*Gamer looks only at screen pixels and outputs only native keyboard and mouse actions. It uses a three-stage pipeline of "continued pretraining on cross-game keyboard-and-mouse trajectories -&gt; multi-level instruction fine-tuning with sparse thinking and memory summaries -&gt; temporally aware GRPO online reinforcement learning segmented by memory", together with an in-house low-latency inference engine, Streaming-vLLM (which cuts per-step latency from 1.31 s to 65 ms), to train Qwen3-VL-8B into an agent that can complete long-horizon tasks in real time in Honkai: Star Rail: it reaches milestone accuracies of 80.0% and 83.6% on two held-out side quests and a macro average of 49.7% across 7 categories of mini-games, all clearly higher than the various general-purpose large model baselines.\*\*

</details>


**Envisioning Agentic Robotics: A New Era of Robotic Systems**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18359_slides.en.pdf?v=96acf31f314ccf09>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18359_slides.pdf?v=5983062588627d80>) · [arXiv](<https://arxiv.org/abs/2611.18359>) · Code · [HF](<https://huggingface.co/papers/2611.18359>) · 146 HF upvotes

<details>
<summary>Summary</summary>

Since GPT-6 Astra, \*\*Embodied System 2\*\*, composed of "foundation model + embodied harness" and used to understand intent, orchestrate skills, and verify results, is replacing "training one policy per task category" as the decision-making core of robots. For this "agentic robotics" paradigm, the paper provides a testable definition, an S2/S1/S0 reference architecture, an evaluation framework with 9 dimensions and 53 sub-dimensions, and a harness card reporting standard, and proposes a "delegable work ladder" of L1 primitives -&gt; L2 tasks -&gt; L3 workflows -&gt; L4 roles as a roadmap. Its core judgment is that the principles of digital agents can transfer to the physical world, but the preconditions that make these principles hold reliably need to be rebuilt in the physical world.

</details>


**VFlash: Fast, Accurate Visual Planning via Flash Primitive Decoding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.en.pdf?v=533e65ad6f97bdce>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.pdf?v=fc535a35f7aedecd>) · [arXiv](<https://arxiv.org/abs/2611.08449>) · [Code](<https://github.com/NVlabs/Eagle>) · [HF](<https://huggingface.co/papers/2611.08449>) · 122 HF upvotes

<details>
<summary>Summary</summary>

VFlash first uses a tool call to declare the type and length of a visual primitive (boxes, 2D/3D trajectories, dense point motion), then has a lightweight block-diffusion drafter output the entire primitive in a single forward pass; as long as the structure is valid, it is accepted directly, without requiring token-by-token agreement with the autoregressive target model. As a result, VLM visual-planning decoding is 12–42× faster on Jetson Thor, DGX Spark, and H100 (2.6–5.2× end-to-end), while the 3D robot trajectory error is actually 18–61% lower than with AR, and a WAM conditioned on its plans raises its average success rate on MolmoSpaces from 62.6% to 70.2%.

</details>


**Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.en.pdf?v=e4c12c69ecca8775>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31201_slides.pdf?v=30409e46b4ab120d>) · [arXiv](<https://arxiv.org/abs/2611.31201>) · [Code](<https://github.com/DravenALG/Embo-Harness>) · [HF](<https://huggingface.co/papers/2611.31201>) · 108 HF upvotes

<details>
<summary>Summary</summary>

The authors have frontier multimodal large models such as GPT-6-Astra act directly as robot policies, and run controlled, factor-by-factor ablations of the harness (prompting, planning, action execution, tool use). From this they distill a recipe: xhigh reasoning, 640x360 dual-view images, absolute EEF coordinates, fixed 8-step chunks, a short multi-action-sequence tool, plus having the large model correct the actions proposed by a VLA. This recipe reaches an 83.3% success rate on RoboLab-120, 26.2 percentage points higher than the strongest baseline. The authors further argue that the large model's manipulation ability comes mainly from \*\*spatial target estimation\*\*, rather than from the ability to generate low-level joint or trajectory actions.

</details>


**Learning Heterogeneous Tactile Representation for General Dexterous Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12806_slides.en.pdf?v=9e42455bb2de1665>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.12806_slides.pdf?v=4905926edc535cb1>) · [arXiv](<https://arxiv.org/abs/2611.12806>) · [Code](<https://github.com/Robbyant/lingbot-touch>) · [HF](<https://huggingface.co/papers/2611.12806>) · 107 HF upvotes

<details>
<summary>Summary</summary>

LingBot-Touch unifies three types of tactile sensors into a standard fingertip coordinate frame and uses Tactile-JEPA to pretrain a small encoder on 5,000 hours of data. The encoder is frozen and plug-and-play, raising real-robot success rates of four types of policies by 14-25 points and raising simulated RL success rates from 21% to 69%, and it transfers to new sensors with zero parameters.

</details>


**EponaX: Recipes for Training and Deploying World-Action Models in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.en.pdf?v=d49e2991645935be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.pdf?v=dc71625835c8cd3f>) · [arXiv](<https://arxiv.org/abs/2611.35081>) · [Code](<https://github.com/GarlicBa/EponaX>) · [HF](<https://huggingface.co/papers/2611.35081>) · 97 HF upvotes

<details>
<summary>Summary</summary>

EponaX takes high-definition front-view, compressed surround-view, and language-aligned navigation as inputs; during training it supervises the backbone with long-horizon future prediction, and during deployment TrajLoop reads features layer by layer to generate trajectories. It leads on NAVSIM single-sample results and completed about 240 km at 10Hz on a real vehicle in Shanghai.

</details>


**WorldLeague: Benchmarking Physical Agency**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.en.pdf?v=818c3ccc9ded286c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.pdf?v=2b5726befa6c8747>) · [arXiv](<https://arxiv.org/abs/2611.30989>) · [Code](<https://github.com/xyangzhou/WorldLeague>) · [HF](<https://huggingface.co/papers/2611.30989>) · 88 HF upvotes

<details>
<summary>Summary</summary>

WorldLeague uses 60 simulated robot tasks to score three classes of systems, VLMs, VLAs, and WAMs, uniformly along 6 capability dimensions: the score only considers whether the robot's trajectory actually achieves the physical goal. Even the strongest system, Claude Fable 5.2, obtains only 28.58/100 on the Interactive Score, completing 13/60 tasks; among episodes in which a VLM answered all the final-state questions correctly, 71.8% received a physical manipulation score of 0. In other words, there is a wide gap between "understanding and answering correctly" and "actually getting it done".

</details>


**ACAP: Asynchronous Coding Agents for Efficient Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.en.pdf?v=8a3797f81bdef988>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.pdf?v=654b1e2520c5b424>) · [arXiv](<https://arxiv.org/abs/2611.31205>) · Code · [HF](<https://huggingface.co/papers/2611.31205>) · 69 HF upvotes

<details>
<summary>Summary</summary>

\*\*ACAP has a single robot controlled jointly by multiple persistent coding agents: each "member" agent is responsible for one control group (such as one arm plus its gripper, or the torso plus the base), and each one asynchronously observes, reasons, writes code, and executes it; a "hyper-agent" (also the lead) assigns tasks, arranges dependencies, and, when tight coordination is needed, takes back control and operates multiple arms simultaneously itself. Across 72 real-robot rollouts covering 25 task/platform settings, ACAP reduces average task completion time by 28.2% compared with the single-agent Direct baseline. On collaborative tasks, it is also clearly better than Fixed Delegation, in which control is permanently handed over to the members.\*\*

</details>


**Non-penetrating World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.en.pdf?v=ee8b94620140d29e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.pdf?v=19aaad01b7c17c23>) · [arXiv](<https://arxiv.org/abs/2611.27963>) · [Code](<https://github.com/yuhangdai427/NoPeWorld>) · [HF](<https://huggingface.co/papers/2611.27963>) · 64 HF upvotes

<details>
<summary>Summary</summary>

When commanded to run into a wall, most existing interactive video world models simply "pass through the wall". The authors find that a frozen DiT, before it renders the next video segment, already contains in its hidden states information about "whether this action will cause a collision". They therefore attach a prediction head with fewer than 2M parameters to the DiT, which scores 34 candidate motions before generation and replaces dangerous commands with a stop or a wall-sliding motion that best matches the user's intent. Without modifying any of the generator's weights, the average penetration rate across six open-source world models drops from 74% to 16%, and the approach transfers zero-shot to open-domain images, third-person viewpoints, and moving obstacles.

</details>


**From Pixels to Actions - Towards Native Vision-Language-Action Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06918_slides.en.pdf?v=66ee679282f33d97>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.06918_slides.pdf?v=599bbe7743578d4e>) · [arXiv](<https://arxiv.org/abs/2611.06918>) · [Code](<https://github.com/EvolvingLMMs-Lab/NEO>) · [HF](<https://huggingface.co/papers/2611.06918>) · 59 HF upvotes

<details>
<summary>Summary</summary>

NEO-VLA removes the vision encoder: pixels are patchified via convolution and fed together with language into a 2B native backbone, while an action expert reads the KV layer by layer. It finds that control-critical visual information often peaks in early layers; even with the backbone frozen, it outperforms encoder-based models, reaching 89.7 on LIBERO-plus and 69.4 on RoboTwin with randomization.

</details>


**SLA: Scaling Spatial-Language-Action Model via Continual Pre-training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08373_slides.en.pdf?v=d70a0bbc6417546c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08373_slides.pdf?v=448e9e6367e2472f>) · [arXiv](<https://arxiv.org/abs/2611.08373>) · [Code](<https://github.com/OpenHelix-Team/Spatial-Forcing>) · [HF](<https://huggingface.co/papers/2611.08373>) · 59 HF upvotes

<details>
<summary>Summary</summary>

SLA starts from π0.5 and performs continual pre-training on about 1.7M heterogeneous robot trajectories: during training, it cosine-aligns the visual tokens from the VLA's intermediate layers with features from the frozen 3D perception model OmniVGGT (using multi-layer gated fusion together with state dropout), and this alignment is kept during the post-training stage as well. At inference, the architecture is exactly the same as π0.5, and neither depth nor camera calibration is required. The method achieves SOTA on LIBERO-Plus, RoboTwin 2.0 (Clean2Random), RoboCasa-Panda, and RoboDojo-Real, and across 8 real-robot conditions its average success rate is 24 percentage points higher than π0.5.

</details>


## Monthly Archive


- [November 2026](papers/2026-11.md) — 152 papers

## Contributors

- [Bojun Zou (BojunZou)](https://github.com/BojunZou)
- [Yuanhao Guo (guoyuanhao-git)](https://github.com/guoyuanhao-git)
- [Weihao Yu (yuweihao)](https://github.com/yuweihao)

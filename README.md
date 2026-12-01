# Embodied AI Daily Papers

Website: [Embodied AI Daily Papers](https://ipplab.github.io/embodied-ai-daily-papers/)

Daily embodied AI papers from Hugging Face, with paper summaries and reading slides.

- **Daily papers:** Browse weekly on the website or by month below; expand a summary to read more.
- **Popular papers:** Papers featured in the last 7 or 30 days, ranked by cumulative Hugging Face upvotes, with up to 12 papers per period.
- **Paper links:** English and Chinese slides, the arXiv paper, author code when available, and the Hugging Face discussion.

## Daily Papers — December 2026


Dates refer to the first Hugging Face daily listing. Each paper appears once in the monthly archive.


### December 1, 2026

**Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41846_slides.en.pdf?v=b30903094d11d7b2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41846_slides.pdf?v=145ebaa332a4a1dd>) · [arXiv](<https://arxiv.org/abs/2611.41846>) · Code · [HF](<https://huggingface.co/papers/2611.41846>)

<details>
<summary>Summary</summary>

\*\*An unmodified coding agent (Claude) is made to "build tools" for a VLM (Astra) in simulation: it first breaks the task into multiple stages, uses "takeover probes" to determine whether each stage is lacking control or perception, and then, accordingly, trains VLA skills (π0.5, distilled from an RL privileged teacher), trains keypoint localizers (KPNet), or writes fixed rules as scripts; it then repeatedly finds the first failing stage and fixes it. On 8 fine-grained manipulation RoboDojo tasks, the average success rate rises from 38.5% (the best per-task leaderboard results) to 69.0%; after zero-shot transfer to the real robot, it outperforms π0.5 fine-tuned with 100 real-robot demonstrations on both insertion tasks.\*\*

</details>

**Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41803_slides.en.pdf?v=acd1fc1181421c61>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41803_slides.pdf?v=359a7c7ea162dc52>) · [arXiv](<https://arxiv.org/abs/2611.41803>) · [Code](<https://github.com/AlvinYH/Art2Sim>) · [HF](<https://huggingface.co/papers/2611.41803>)

<details>
<summary>Summary</summary>

\*\*Given a monocular human-object interaction video and a paired articulated-object CAD asset, Art2Sim first recovers the joint motion over the entire trajectory, then aligns the hand to the handle of the moving part, obtaining a 4D reference in which "the hand is actually on the door"; it then trains a residual RL policy on top of a frozen whole-body tracker, combined with finger-level contact rewards and stage-wise joint progress rewards, so that the simulated humanoid robot moves unactuated passive joints (opening doors, pulling drawers) solely through contact forces. On real videos, the execution success rate rises from 38.6% for the strongest baseline to 68.1%.\*\*

</details>

**Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41771_slides.en.pdf?v=f62dbc1080980a62>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41771_slides.pdf?v=3d6303e788dfcef7>) · [arXiv](<https://arxiv.org/abs/2611.41771>) · [Code](<https://github.com/leggedrobotics/terrain-grounded-imagination>) · [HF](<https://huggingface.co/papers/2611.41771>)

<details>
<summary>Summary</summary>

Terrain in simulation is already known, so the world model does not need to learn the terrain, only "how the robot responds to the terrain." Perception, rewards, terminations, and contact geometry are all instead computed directly via \*\*differentiable queries\*\* of the known terrain geometry, combined with "truncating gradients at footholds that land on edges." This makes it possible to train perceptive legged locomotion policies entirely within the world model's imagination: success rates for the G1 humanoid and the ANYmal-D quadruped match or exceed those of PPO, with 4.9–6.1× faster training (at the cost of slightly more falls for the humanoid).

</details>

**EmbodiedBrain: 3D Visual Harness for Embodied Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39655_slides.en.pdf?v=387842ab34e51708>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39655_slides.pdf?v=6dfb6517e9ccab44>) · [arXiv](<https://arxiv.org/abs/2611.39655>) · [Code](<https://github.com/eliahuhorwitz/Academic-project-page-template>) · [HF](<https://huggingface.co/papers/2611.39655>)

<details>
<summary>Summary</summary>

EmbodiedBrain does not train any policy; it only wraps a frozen VLM in a "3D visual harness." This harness provides three things: observations that simultaneously include POV, top-down, and BEV views; a visualized memory bank that the model itself adds to, deletes from, and modifies; and an action interface for directly clicking to select a destination on the BEV or top-down view. With this setup, the same framework achieves leading or competitive results across five task categories (VLN, ObjectNav, lifelong navigation, EQA, and interaction), and has also been deployed on a Unitree G1 humanoid robot.

</details>

**SE-JEPA: Self-Evolving Latent World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39434_slides.en.pdf?v=8929153cf09e29ed>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39434_slides.pdf?v=cd804932da659f46>) · [arXiv](<https://arxiv.org/abs/2611.39434>) · [Code](<https://github.com/Celveen/SE-JEPA>) · [HF](<https://huggingface.co/papers/2611.39434>)

<details>
<summary>Summary</summary>

\*\*Instead of carrying the "one-off weight corrections" obtained from test-time adaptation (TTA) into the next episode, SE-JEPA replays deployment trajectories in a frozen latent space: it first partitions the trajectories, without labels, into several "prediction domains" according to prediction error, then trains a slow predictor for each domain, and a slow predictor is allowed to be invoked only if it is verified on new trajectories to genuinely outperform the pretrained model. In this way, the latent world model can keep getting better with use under recurring distribution shifts. On unseen-shape, color-shift, and deformable-object tasks, it clearly outperforms AdaJEPA.\*\*

</details>

**RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39431_slides.en.pdf?v=1e48f815cfcd9ca1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39431_slides.pdf?v=ed0e730c527c9c55>) · [arXiv](<https://arxiv.org/abs/2611.39431>) · [Code](<https://github.com/RoboAgentLab/awesome-agentic-robotics>) · [HF](<https://huggingface.co/papers/2611.39431>)

<details>
<summary>Summary</summary>

\*\*This is a large survey-plus-platform paper: according to "what responsibility the agent takes on in the robot system," it divides research on "coding/foundation-model agents participating in robotics" into three roles: the Actor, which directly controls the robot; the Infrastructure, which builds development resources and pipelines; and the Evolver, which revises based on feedback and retains improvements. Each role has its own set of fine-grained dimensions (observation × action permissions, collection-training-inference, update targets). The paper also releases an open-source platform, RoboAgentLab, for recording agents' execution and development processes, and repeatedly emphasizes that evaluating "retained improvements" requires independent verification, regression testing, and complete cost accounting.\*\*

</details>

**LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38945_slides.en.pdf?v=97dceb3f9eb600de>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38945_slides.pdf?v=26a76030b2a604e0>) · [arXiv](<https://arxiv.org/abs/2611.38945>) · [Code](<https://github.com/fjscfy/LandV>) · [HF](<https://huggingface.co/papers/2611.38945>)

<details>
<summary>Summary</summary>

LandV models video and LiDAR separately in two generative streams of different depths: the video stream uses the VAE latents of a pretrained Wan2.1, while the LiDAR stream is a lightweight DiT that does not use a VAE and performs x-prediction directly on range maps. The two streams interact through bidirectional cross-attention only in regions that correspond geometrically after calibration, and a KL loss that adaptively selects the teacher per object (ARA) is then used to align the attention in the two directions. On nuScenes, its cross-modal geometric consistency (CGQ 75.68%) exceeds that of UniScene fed with ground-truth occupancy (64.01%) and is not far from the ground-truth upper bound of 80.36%; the generation quality of both modalities is also competitive.

</details>

**Sharing Corrections across Tasks: A Study of Generalizable Action Editing for Pretrained Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38517_slides.en.pdf?v=c572f18c2b68d83f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38517_slides.pdf?v=68ba7509aa28ac5a>) · [arXiv](<https://arxiv.org/abs/2611.38517>) · Code · [HF](<https://huggingface.co/papers/2611.38517>)

<details>
<summary>Summary</summary>

\*\*On a frozen VLA base, a shared "action editor" trained via online reinforcement learning on 112 source tasks can, without any updates, raise the success rate on 18 tasks unseen by the editor from 23.3% to 50.0–57.6%. This gain can be decomposed into "rescued failures" minus "ruined successes": the more source tasks, the more rescues and the less harm; the magnitude of harm varies with the correction magnitude; and an editor trained on only two or three tasks, no matter how well it performs on the source tasks, is actually harmful when transferred out.\*\*

</details>

**PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38268_slides.en.pdf?v=a0252ea3f75da953>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38268_slides.pdf?v=dd1929fde28b4a3c>) · [arXiv](<https://arxiv.org/abs/2611.38268>) · [Code](<https://github.com/ifm-ai/PAN2>) · [HF](<https://huggingface.co/papers/2611.38268>)

<details>
<summary>Summary</summary>

PAN 2 has an off-the-shelf large language model (Kimi-K3) first write out, in structured, timestamped text, "what will happen in the world at the next moment" (the conceptual state), and then hands this to a 29B video diffusion model pretrained from scratch to depict "what it looks like" (the perceptual state), thereby yielding an open-source action-conditioned world model. Using their self-built "six-dimensional physical intelligence" tests and multi-step planning tests, the authors show that both parts are indispensable: removing either one causes the full-plan completion rate to drop to 0. PAN 2 has the highest point estimate of full-plan completion rate among the compared models (34.0%), but its single-action overall score is still lower than that of MiniMax-H3.

</details>

**Mundo: Towards Customizable World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37932_slides.en.pdf?v=7fdef0b580246cd1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37932_slides.pdf?v=9c9f9c79347aff6b>) · [arXiv](<https://arxiv.org/abs/2611.37932>) · [Code](<https://github.com/Luo-Yihang/Mundo>) · [HF](<https://huggingface.co/papers/2611.37932>)

<details>
<summary>Summary</summary>

\*\*Rather than training an end-to-end world model, Mundo converts a few scene photos into an editable, executable "scene program." A VLM agent reconstructs the object layout using 3D boxes, MuJoCo computes motion according to the given forces, friction, and gravity, and a fine-tuned video diffusion model then renders the flat color-block "proxy video" into a photorealistic video that preserves the original scene's appearance. In this way, the same world supports both free roaming and controllable physical interaction.\*\*

</details>

**VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37268_slides.en.pdf?v=81e91aea34837b3b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37268_slides.pdf?v=1fe89c9cac2ee7db>) · [arXiv](<https://arxiv.org/abs/2611.37268>) · [Code](<https://github.com/AtomRecur/VimRobo>) · [HF](<https://huggingface.co/papers/2611.37268>)

<details>
<summary>Summary</summary>

VimRobo no longer builds scene graphs offline. It stores the robot's long-horizon experience in two parts: first, raw video clips with position and time indices (visual memory), and second, trajectory summaries written in natural language (motion memory). At inference time, the agent selects "skills" according to the task, first performs semantic retrieval, then reranks the candidates using spatial or temporal anchors, and performs visual verification while retrieving, assembling an "evidence graph" online in context. The paper trains this agent with SFT and GSPO reinforcement learning on synthetic Q&amp;A data. On NaVQA and the self-built RoboMemBench, it outperforms methods such as ReMEmbR and DAAAM on descriptive, spatial, and temporal question answering, and its preprocessing overhead is also notably lower.

</details>

**Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37247_slides.en.pdf?v=f8effaa64a57331b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37247_slides.pdf?v=e85b151efb118757>) · [arXiv](<https://arxiv.org/abs/2611.37247>) · [Code](<https://github.com/Songyao-Jin/less-fusion-same-action>) · [HF](<https://huggingface.co/papers/2611.37247>)

<details>
<summary>Summary</summary>

Robot policies based on Mixture-of-Transformers (MoT) perform cross-expert joint attention at every layer. Through systematic experiments on 4 models, 4 simulation benchmarks, and a real robot, this paper finds that such layer-wise dense "expert fusion" is largely redundant: randomly cutting half of the connections during fine-tuning, or retaining cross-expert fusion only in the first half of the layers (early-half fusion), essentially keeps the success rate at 96%–101% of Dense. The latter structure also allows the conditioning-expert layers not used by the upper layers to be pruned outright and the historical KV cache to be halved, reducing parameters, GPU memory, and latency accordingly (up to a 1.42× speedup, and 1.50× after compilation), and the whole process requires no re-pretraining.

</details>

**Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37211_slides.en.pdf?v=b90a55041a592fa2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37211_slides.pdf?v=2d94488c029ddf18>) · [arXiv](<https://arxiv.org/abs/2611.37211>) · Code · [HF](<https://huggingface.co/papers/2611.37211>)

<details>
<summary>Summary</summary>

SPELL first trains a meta-network using a large number of single-skill LoRA experts. Given a new long-horizon task, the meta-network generates on the fly, based on each subtask's "language instruction + a demonstration video," a LoRA adapter for that subtask and a completion discrimination head, which are then attached to a frozen π0.5 for sequential execution; when the discrimination head reports that the subtask is complete, it switches to the next adapter. The entire process requires no action labels for the target task and performs no test-time gradient updates. It outperforms both monolithic VLAs and WIZARD, which "generates only one adapter for the entire task," on CALVIN, LIBERO-10, Isaac Sim, and a real Franka robot, and the longer the task, the greater its advantage.

</details>

**EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.en.pdf?v=8d1bb9498713a9ac>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.pdf?v=35f5b25c5c778227>) · [arXiv](<https://arxiv.org/abs/2611.36464>) · [Code](<https://github.com/NJU-LINK/EmbodiedExploreGym>) · [HF](<https://huggingface.co/papers/2611.36464>)

<details>
<summary>Summary</summary>

\*\*The paper builds a 3D interactive environment on UnrealZoo/UE5.7. Spatial computation and pathfinding are both wrapped as tools, and the MLLM is responsible only for high-level "embodied brain" planning. In this environment, the authors construct 307 manually verified long-horizon indoor and outdoor tasks (12 categories, 11 scenes) and evaluate 12 MLLMs. The strongest, Gemini-4-Argon, achieves a success rate of only 67.43%. The largest gaps between models lie in long-term memory and state tracking; 63% of failure cases are caused by early errors propagating all the way through to later stages.\*\*

</details>

**When to Respond, Where to Ground: Streaming 3D Affordance Grounding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34067_slides.en.pdf?v=93e4c78f075ac8ba>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34067_slides.pdf?v=84783df79ca2abc6>) · [arXiv](<https://arxiv.org/abs/2611.34067>) · Code · [HF](<https://huggingface.co/papers/2611.34067>)

<details>
<summary>Summary</summary>

The paper proposes a new task, "streaming 3D affordance part grounding": while watching an RGB-D video stream and receiving an instruction, the robot must decide for itself \*\*when to respond\*\* and \*\*which frame to base its response on\*\*, and segment the 3D part to be manipulated. To this end, the authors construct the StreamFun3D benchmark and the StreamIoU metric, and propose the StreamAff method, which lets the grounding model use its own patch-pointing probabilities plus a "wait" option to make both the "when to respond" and "which frame to ground in" decisions simultaneously. On 15-second streams, StreamAff achieves a StreamIoU of 30.14%, 40.6% higher (relative) than the strongest baseline with an external VLM decision-maker.

</details>

**RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.32622_slides.en.pdf?v=3d4aa4c61c5d601f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.32622_slides.pdf?v=f593e24630ff3c4f>) · [arXiv](<https://arxiv.org/abs/2611.32622>) · [Code](<https://github.com/zju3dv/RoboRecast>) · [HF](<https://huggingface.co/papers/2611.32622>)

<details>
<summary>Summary</summary>

RoboRecast first has an LLM agent extract from real demonstrations (human or robot) "the interaction requirements that must be achieved in each stage" (the participating objects, key contacts, state changes, and their ordering), and then \*\*jointly optimizes the reconstructed scene and the robot waypoints\*\* in MuJoCo simulation. When a stage fails, it diagnoses the cause based on visual and numerical feedback and modifies only the relevant category of parameters each time. This makes it possible to transfer demonstrations to new layouts, objects, and robots, generating physically executable training data; on a real UR5 robot, it raises the policy's full-task success rate from 22.5% to 53.8%, higher than both MimicGen (33.8%) and CP-Gen (40.0%).

</details>

**Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.31098_slides.en.pdf?v=04a43d7cf2033014>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.31098_slides.pdf?v=fa95c1b1e86d1dc0>) · [arXiv](<https://arxiv.org/abs/2611.31098>) · [Code](<https://github.com/real2worlds2real/real2worlds2real>) · [HF](<https://huggingface.co/papers/2611.31098>)

<details>
<summary>Summary</summary>

\*\*Real2Worlds2Real lets a general-purpose coding agent (GPT-6 Astra) autonomously invoke reconstruction, modeling, and physics simulation tools within a "tool orchestration framework (harness)." Starting from a small number of RGB images or videos, it first builds a high-fidelity digital twin, then expands it into a large number of physically executable "digital cousins," next autonomously selects a policy development route in simulation (code-as-policy, RL, imitation learning, DAgger, residual RL) and iteratively improves it, and finally deploys to the real robot. Successful approaches are distilled into reusable skills, so the system grows stronger the more it is used. Experiments show that it clearly outperforms baselines in world fidelity, physical parameter estimation, real-robot transfer, and long-horizon tasks, and two scaling laws, "world diversity" and "interaction data volume," are also observed.\*\*

</details>


## Popular Papers


Snapshot: 2026-12-02 (Asia/Shanghai). Ranked by current cumulative Hugging Face upvotes; updated with the daily publication.


### Last 7 Days


**EponaX: Recipes for Training and Deploying World-Action Models in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.en.pdf?v=d49e2991645935be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.pdf?v=dc71625835c8cd3f>) · [arXiv](<https://arxiv.org/abs/2611.35081>) · [Code](<https://github.com/GarlicBa/EponaX>) · [HF](<https://huggingface.co/papers/2611.35081>) · 113 HF upvotes

<details>
<summary>Summary</summary>

EponaX takes high-definition front-view, compressed surround-view, and language-aligned navigation as inputs; during training it supervises the backbone with long-horizon future prediction, and during deployment TrajLoop reads features layer by layer to generate trajectories. It leads on NAVSIM single-sample results and completed about 240 km at 10Hz on a real vehicle in Shanghai.

</details>


**EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.en.pdf?v=8d1bb9498713a9ac>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.pdf?v=35f5b25c5c778227>) · [arXiv](<https://arxiv.org/abs/2611.36464>) · [Code](<https://github.com/NJU-LINK/EmbodiedExploreGym>) · [HF](<https://huggingface.co/papers/2611.36464>) · 82 HF upvotes

<details>
<summary>Summary</summary>

\*\*The paper builds a 3D interactive environment on UnrealZoo/UE5.7. Spatial computation and pathfinding are both wrapped as tools, and the MLLM is responsible only for high-level "embodied brain" planning. In this environment, the authors construct 307 manually verified long-horizon indoor and outdoor tasks (12 categories, 11 scenes) and evaluate 12 MLLMs. The strongest, Gemini-4-Argon, achieves a success rate of only 67.43%. The largest gaps between models lie in long-term memory and state tracking; 63% of failure cases are caused by early errors propagating all the way through to later stages.\*\*

</details>


**LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.en.pdf?v=4cb710b2e259f495>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.37375_slides.pdf?v=c541fc233e680422>) · [arXiv](<https://arxiv.org/abs/2611.37375>) · [Code](<https://github.com/LightDecision/lightdecision-1>) · [HF](<https://huggingface.co/papers/2611.37375>) · 50 HF upvotes

<details>
<summary>Summary</summary>

\*\*LightDecision-1 adds a "decision head" on top of a Qwen3.5 multimodal backbone: the image and question are encoded only once, each natural-language option follows its own parallel branch after the shared prefix, and the options are then compared against each other through two layers of set attention without positional encoding, so a single forward pass outputs a probability distribution over all options, and changing the order of the options does not change the result. Training has two steps: first SFT, then RLCD, the latter being a binary-feedback reinforcement learning method based on strictly proper scoring rules with unbiased gradient estimates, used to calibrate the probabilities. The 27B version surpasses existing decision models and GPT-5.5 (with reasoning turned off) on interactive tasks such as GameWorld and EmbodiedBench, with sub-second latency.\*\*

</details>


**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.en.pdf?v=4793ba93c90afa7a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.33144_slides.pdf?v=41cbb2e2d6fd70aa>) · [arXiv](<https://arxiv.org/abs/2611.33144>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2611.33144>) · 44 HF upvotes

<details>
<summary>Summary</summary>

PyRUA-Dex uses no demonstration data at all. A coding agent driven by GPT-6 Astra works in simulation: first, 8 agents explore in parallel and distill a staged Python program; then, using "per-stage success rate," it locates the weakest stage and repairs the stages one by one over a large number of randomized layouts. The final result is a frozen programmatic policy that does not call a large model at test time. It scores 72.9 on Bench2Dex, a new SOTA, and reaches an 81.0% success rate under the fully randomized setting of DexJoCo, outperforming all demonstration-trained policies on both benchmarks. On a real robot with two 22-degree-of-freedom dexterous hands, it can play the piano and write calligraphy with a brush, and it can learn a new piece of music in as little as about 30 minutes.

</details>


**Mundo: Towards Customizable World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37932_slides.en.pdf?v=7fdef0b580246cd1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37932_slides.pdf?v=9c9f9c79347aff6b>) · [arXiv](<https://arxiv.org/abs/2611.37932>) · [Code](<https://github.com/Luo-Yihang/Mundo>) · [HF](<https://huggingface.co/papers/2611.37932>) · 43 HF upvotes

<details>
<summary>Summary</summary>

\*\*Rather than training an end-to-end world model, Mundo converts a few scene photos into an editable, executable "scene program." A VLM agent reconstructs the object layout using 3D boxes, MuJoCo computes motion according to the given forces, friction, and gravity, and a fine-tuned video diffusion model then renders the flat color-block "proxy video" into a photorealistic video that preserves the original scene's appearance. In this way, the same world supports both free roaming and controllable physical interaction.\*\*

</details>


**Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.en.pdf?v=c7986c53b8125259>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.28732_slides.pdf?v=ad2611ab24ac4c41>) · [arXiv](<https://arxiv.org/abs/2611.28732>) · Code · [HF](<https://huggingface.co/papers/2611.28732>) · 35 HF upvotes

<details>
<summary>Summary</summary>

\*\*Entangle uses "video-to-video" generation to convert existing robot recordings into human-hand versions in bulk, producing human-robot paired data aligned frame by frame in time. On this basis, it trains a world-action model (WAM) that concatenates human demonstration videos and robot observations along the time axis, and adds an "intra-task contrastive" InfoNCE loss. As a result, without any parameter updates, the robot can execute tasks never seen during training just by watching a single human video: on 7 unseen RoboTwin tasks it achieves a 69.5% success rate, 22.6 points higher than Zero-WAM; on 6 unseen tasks on the real Astribot S1 robot it averages 83.5/100. The model also shows a certain degree of transfer ability to changed layouts and changed tools (for example, using a banana as a broom).\*\*

</details>


**PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38268_slides.en.pdf?v=a0252ea3f75da953>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38268_slides.pdf?v=dd1929fde28b4a3c>) · [arXiv](<https://arxiv.org/abs/2611.38268>) · [Code](<https://github.com/ifm-ai/PAN2>) · [HF](<https://huggingface.co/papers/2611.38268>) · 33 HF upvotes

<details>
<summary>Summary</summary>

PAN 2 has an off-the-shelf large language model (Kimi-K3) first write out, in structured, timestamped text, "what will happen in the world at the next moment" (the conceptual state), and then hands this to a 29B video diffusion model pretrained from scratch to depict "what it looks like" (the perceptual state), thereby yielding an open-source action-conditioned world model. Using their self-built "six-dimensional physical intelligence" tests and multi-step planning tests, the authors show that both parts are indispensable: removing either one causes the full-plan completion rate to drop to 0. PAN 2 has the highest point estimate of full-plan completion rate among the compared models (34.0%), but its single-action overall score is still lower than that of MiniMax-H3.

</details>


**WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34043_slides.en.pdf?v=2e8284c8ca6a3c13>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34043_slides.pdf?v=3e35435ae2aee725>) · [arXiv](<https://arxiv.org/abs/2611.34043>) · Code · [HF](<https://huggingface.co/papers/2611.34043>) · 30 HF upvotes

<details>
<summary>Summary</summary>

\*\*With only 1 human demonstration, WISER-RL lets a frozen large model (GPT-6-Astra) take over operation whenever the diffusion policy is "unsure," helping it collect successful experience (wake); it then uses imitation learning with "conflict-aware reweighting" plus offline RL to distill this experience back into a small DiT diffusion policy (sleep). After several alternating wake-sleep rounds, online PPO is performed, and in the end, on 6 LIBERO tasks and 2 real-robot tasks, the policy achieves 100% success on all of them when executing independently without relying on GPT.\*\*

</details>


**SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29912_slides.en.pdf?v=6f6902c15a1d7d75>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29912_slides.pdf?v=b1074c0bf15e8d76>) · [arXiv](<https://arxiv.org/abs/2611.29912>) · [Code](<https://github.com/zju3dv/SuperNav>) · [HF](<https://huggingface.co/papers/2611.29912>) · 27 HF upvotes

<details>
<summary>Summary</summary>

SuperNav-1.5 lets a large-model agent choose for itself where to place "memory pins" (name, description, fact records, plus SLAM pose) on a 2D SLAM occupancy grid map, complemented by automatically generated "unvisited region descriptions," relocalization in which the agent first points out the rough region and then geometric matching is performed, and an A\* geometric navigation tool. In this way, semantic memory can be turned directly into executable routes, markedly shortening paths in multi-goal, demand-driven, and cross-session navigation (with the largest gains in SPL): multi-goal SPL rises from 0.139 to 0.249, and demand-driven navigation SPL rises from 0.180 to 0.387.

</details>


**LEAP: Lean as Policy for Verifiable Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36564_slides.en.pdf?v=ac3bdf8e828a136a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.36564_slides.pdf?v=e4fe3b0efc4048c3>) · [arXiv](<https://arxiv.org/abs/2611.36564>) · [Code](<https://github.com/WeichenFan/LEAP>) · [HF](<https://huggingface.co/papers/2611.36564>) · 27 HF upvotes

<details>
<summary>Summary</summary>

Instead of having the model directly output a single action, LEAP has a language-model agent use Lean 4 to write out the task's \*\*feasible action set\*\* on top of a library of physical laws (three types of constraints: goal, physics, and embodiment; perceptual uncertainties are represented as intervals, and user preferences are placed separately into the objective function). A model-free solver then selects one action from the set, which is verified before execution using exact interval arithmetic (optionally with Lean kernel theorems). Following this "first define the valid actions, then pick one" approach, the same Claude Opus 5.5 raises its success rate on LIBERO-PRO from 48.0% to 95.0%, reaches 73.8% on RoboDojo, and reaches 90.1% on RoboCasa365.

</details>


**HOG-WAM: Improving Visual Robustness through Future Gradient Prediction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34811_slides.en.pdf?v=4995c844b69ea333>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.34811_slides.pdf?v=1fc76ce37e39e5e0>) · [arXiv](<https://arxiv.org/abs/2611.34811>) · [Code](<https://github.com/iPPLab/HOG-WAM>) · [HF](<https://huggingface.co/papers/2611.34811>) · 22 HF upvotes

<details>
<summary>Summary</summary>

HOG-WAM builds on "world-action models" such as FastWAM by adding, during training, an extra HOG DiT branch used only in training, which reads RGB features via asymmetric attention to predict the \*\*histogram of oriented gradients (HOG) of future frames\*\*. This deterministic structural supervision in turn shapes the RGB representation used for control; at inference the entire branch is removed outright, leaving the architecture and parameter count unchanged. In terms of results, the improvement is most pronounced in noise robustness: 78.86%-&gt;82.86% under RoboTwin mixed noise, and 74.14%-&gt;78.89% under LIBERO Plus sensor noise. The gains are larger on a real Franka robot, where average success rate rises from 40%-&gt;59% without noise and from 17%-&gt;24% with noise.

</details>


**EmbodiedBrain: 3D Visual Harness for Embodied Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39655_slides.en.pdf?v=387842ab34e51708>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39655_slides.pdf?v=6dfb6517e9ccab44>) · [arXiv](<https://arxiv.org/abs/2611.39655>) · [Code](<https://github.com/eliahuhorwitz/Academic-project-page-template>) · [HF](<https://huggingface.co/papers/2611.39655>) · 22 HF upvotes

<details>
<summary>Summary</summary>

EmbodiedBrain does not train any policy; it only wraps a frozen VLM in a "3D visual harness." This harness provides three things: observations that simultaneously include POV, top-down, and BEV views; a visualized memory bank that the model itself adds to, deletes from, and modifies; and an action interface for directly clicking to select a destination on the BEV or top-down view. With this setup, the same framework achieves leading or competitive results across five task categories (VLN, ObjectNav, lifelong navigation, EQA, and interaction), and has also been deployed on a Unitree G1 humanoid robot.

</details>


### Last 30 Days


**Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.en.pdf?v=4a00de0ee349d7ef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.29897_slides.pdf?v=78c2fa9663041e57>) · [arXiv](<https://arxiv.org/abs/2611.29897>) · [Code](<https://github.com/AIGeeksGroup/MotionMamba2.0>) · [HF](<https://huggingface.co/papers/2611.29897>) · 233 HF upvotes

<details>
<summary>Summary</summary>

\*\*Motion Mamba 2.0 turns the ARDY-style two-stage "root trajectory, then body" autoregressive diffusion denoiser into a hybrid architecture of "local attention + resumable Mamba-3 recurrent state + Persistent Content Memory (PCM)". Historical state is committed only after a clean window has been accepted. On the inference side, CUDA Graphs and operator fusion bring the per-window latency down to 276 ms (6.1x faster than the authors' own eager implementation). As a result, on the G1 humanoid robot, it achieves the lowest endpoint spatial-constraint error in streaming motion generation of up to 39.5 s, and in 100 real-robot trials it achieves 94 complete successes and 0 falls.\*\*

</details>


**Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.en.pdf?v=72b34e92d820f938>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.18397_slides.pdf?v=a361044dd83c084b>) · [arXiv](<https://arxiv.org/abs/2611.18397>) · [Code](<https://github.com/RainBowLuoCS/Gamer>) · [HF](<https://huggingface.co/papers/2611.18397>) · 173 HF upvotes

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
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.en.pdf?v=533e65ad6f97bdce>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.08449_slides.pdf?v=fc535a35f7aedecd>) · [arXiv](<https://arxiv.org/abs/2611.08449>) · [Code](<https://github.com/NVlabs/Eagle>) · [HF](<https://huggingface.co/papers/2611.08449>) · 123 HF upvotes

<details>
<summary>Summary</summary>

VFlash first uses a tool call to declare the type and length of a visual primitive (boxes, 2D/3D trajectories, dense point motion), then has a lightweight block-diffusion drafter output the entire primitive in a single forward pass; as long as the structure is valid, it is accepted directly, without requiring token-by-token agreement with the autoregressive target model. As a result, VLM visual-planning decoding is 12–42× faster on Jetson Thor, DGX Spark, and H100 (2.6–5.2× end-to-end), while the 3D robot trajectory error is actually 18–61% lower than with AR, and a WAM conditioned on its plans raises its average success rate on MolmoSpaces from 62.6% to 70.2%.

</details>


**EponaX: Recipes for Training and Deploying World-Action Models in the Real World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.en.pdf?v=d49e2991645935be>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.35081_slides.pdf?v=dc71625835c8cd3f>) · [arXiv](<https://arxiv.org/abs/2611.35081>) · [Code](<https://github.com/GarlicBa/EponaX>) · [HF](<https://huggingface.co/papers/2611.35081>) · 113 HF upvotes

<details>
<summary>Summary</summary>

EponaX takes high-definition front-view, compressed surround-view, and language-aligned navigation as inputs; during training it supervises the backbone with long-horizon future prediction, and during deployment TrajLoop reads features layer by layer to generate trajectories. It leads on NAVSIM single-sample results and completed about 240 km at 10Hz on a real vehicle in Shanghai.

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


**WorldLeague: Benchmarking Physical Agency**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.en.pdf?v=818c3ccc9ded286c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.30989_slides.pdf?v=2b5726befa6c8747>) · [arXiv](<https://arxiv.org/abs/2611.30989>) · [Code](<https://github.com/xyangzhou/WorldLeague>) · [HF](<https://huggingface.co/papers/2611.30989>) · 88 HF upvotes

<details>
<summary>Summary</summary>

WorldLeague uses 60 simulated robot tasks to score three classes of systems, VLMs, VLAs, and WAMs, uniformly along 6 capability dimensions: the score only considers whether the robot's trajectory actually achieves the physical goal. Even the strongest system, Claude Fable 5.2, obtains only 28.58/100 on the Interactive Score, completing 13/60 tasks; among episodes in which a VLM answered all the final-state questions correctly, 71.8% received a physical manipulation score of 0. In other words, there is a wide gap between "understanding and answering correctly" and "actually getting it done".

</details>


**EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.en.pdf?v=8d1bb9498713a9ac>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36464_slides.pdf?v=35f5b25c5c778227>) · [arXiv](<https://arxiv.org/abs/2611.36464>) · [Code](<https://github.com/NJU-LINK/EmbodiedExploreGym>) · [HF](<https://huggingface.co/papers/2611.36464>) · 82 HF upvotes

<details>
<summary>Summary</summary>

\*\*The paper builds a 3D interactive environment on UnrealZoo/UE5.7. Spatial computation and pathfinding are both wrapped as tools, and the MLLM is responsible only for high-level "embodied brain" planning. In this environment, the authors construct 307 manually verified long-horizon indoor and outdoor tasks (12 categories, 11 scenes) and evaluate 12 MLLMs. The strongest, Gemini-4-Argon, achieves a success rate of only 67.43%. The largest gaps between models lie in long-term memory and state tracking; 63% of failure cases are caused by early errors propagating all the way through to later stages.\*\*

</details>


**ACAP: Asynchronous Coding Agents for Efficient Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.en.pdf?v=8a3797f81bdef988>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.31205_slides.pdf?v=654b1e2520c5b424>) · [arXiv](<https://arxiv.org/abs/2611.31205>) · Code · [HF](<https://huggingface.co/papers/2611.31205>) · 70 HF upvotes

<details>
<summary>Summary</summary>

\*\*ACAP has a single robot controlled jointly by multiple persistent coding agents: each "member" agent is responsible for one control group (such as one arm plus its gripper, or the torso plus the base), and each one asynchronously observes, reasons, writes code, and executes it; a "hyper-agent" (also the lead) assigns tasks, arranges dependencies, and, when tight coordination is needed, takes back control and operates multiple arms simultaneously itself. Across 72 real-robot rollouts covering 25 task/platform settings, ACAP reduces average task completion time by 28.2% compared with the single-agent Direct baseline. On collaborative tasks, it is also clearly better than Fixed Delegation, in which control is permanently handed over to the members.\*\*

</details>


**Non-penetrating World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.en.pdf?v=ee8b94620140d29e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-11/pdfs/2611.27963_slides.pdf?v=19aaad01b7c17c23>) · [arXiv](<https://arxiv.org/abs/2611.27963>) · [Code](<https://github.com/yuhangdai427/NoPeWorld>) · [HF](<https://huggingface.co/papers/2611.27963>) · 65 HF upvotes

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


## Monthly Archive


- [December 2026](papers/2026-12.md) — 17 papers

- [November 2026](papers/2026-11.md) — 155 papers

## Contributors

- [Bojun Zou (BojunZou)](https://github.com/BojunZou)
- [Yuanhao Guo (guoyuanhao-git)](https://github.com/guoyuanhao-git)
- [Weihao Yu (yuweihao)](https://github.com/yuweihao)

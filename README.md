# Embodied AI Daily Papers

Website: [Embodied AI Daily Papers](https://ipplab.github.io/embodied-ai-daily-papers/)

Daily embodied AI papers from Hugging Face, with paper summaries and reading slides.

- **Daily papers:** Browse weekly on the website or by month below; expand a summary to read more.
- **Popular papers:** Papers featured in the last 7 or 30 days, ranked by cumulative Hugging Face upvotes, with up to 12 papers per period.
- **Paper links:** English and Chinese slides, the arXiv paper, author code when available, and the Hugging Face discussion.

## Daily Papers — December 2026


Dates refer to the first Hugging Face daily listing. Each paper appears once in the monthly archive.


### December 31, 2026

**VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.en.pdf?v=61635f03333e864e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.pdf?v=c90d81671487d6e6>) · [arXiv](<https://arxiv.org/abs/2612.48731>) · Code · [HF](<https://huggingface.co/papers/2612.48731>)

<details>
<summary>Summary</summary>

\*\*VisionCoder has a multimodal large model watch a video of object interaction and write the articulated 3D object as a MuJoCo MJCF simulation program. After the physics engine executes the program, rule-based rewards are given according to "whether it stands stably, whether the joints are correct, and how it moves when force is applied," and these rewards are then used for reinforcement learning. Training requires only 3D assets, with no human annotation, reference code, or robot data. The model, trained only on single-object reconstruction, transfers zero-shot to visual coding (37% lower Chamfer distance on 3DHarnessBench), tool-free spatial VQA (VSI +3.4pp, MMSI +2.5pp), and robot manipulation (RoboTwin 2.0 +5.2pp), while reducing reasoning tokens by up to 43%.\*\*

</details>

**WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48085_slides.en.pdf?v=c4ba4b4927e04257>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48085_slides.pdf?v=dcc9dcaf62e9c4ab>) · [arXiv](<https://arxiv.org/abs/2612.48085>) · Code · [HF](<https://huggingface.co/papers/2612.48085>)

<details>
<summary>Summary</summary>

WeaveWAM is a causal world action model with about 31B parameters (a 30B-A3B video MoE + a 0.9B action expert). Its pre-training and mid-training \*\*use only public data\*\*: more than 60,000 hours of first-person human video, plus UMI, simulation, and multi-embodiment robot data, trained in four stages. The model uses an "asymmetric block-causal attention": during training, future video is conditioned on actions, while at deployment, actions do not read future video at all and rely only on a self-generated, reusable visual goal. As a result, the overall success rate on RoboTwin 2.0 is 96.37% (the highest among the baselines compared in the paper), and the entire model, with W4A16 quantization on a single RTX 5090, performs real bimanual manipulation at faster-than-real-time speed (average SR 85%).

</details>

**TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47800_slides.en.pdf?v=0c5c5f6cd6c2b710>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47800_slides.pdf?v=8f3487c3a03e8d27>) · [arXiv](<https://arxiv.org/abs/2612.47800>) · [Code](<https://github.com/tower-benchmark/TOWER>) · [HF](<https://huggingface.co/papers/2612.47800>)

<details>
<summary>Summary</summary>

\*\*TOWER uses Jenga blocks to build 12 bimanual long-horizon tasks (6 categories × 2/3 levels), providing 12,000 real-robot and simulated demonstrations, as well as a Real2Sim simulation calibrated with real measurements. It replaces a single success rate with "progress LHPR + non-target disturbance ODR," and on 48 real/simulation paired settings with 960 human-scored rollouts it reaches three conclusions: settings with TSR=0 still show 11.9%–77.5% partial completion; as the tower gets taller, completion drops in five of the six task categories; and progress in simulation and on the real robot is highly correlated (Pearson r=0.880).\*\*

</details>

**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.en.pdf?v=29f950025371b756>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.pdf?v=6abf9df39d569809>) · [arXiv](<https://arxiv.org/abs/2612.47164>) · [Code](<https://github.com/worv-ai/WoRV-0>) · [HF](<https://huggingface.co/papers/2612.47164>)

<details>
<summary>Summary</summary>

WoRV-0 uses memory, reasoning, and action data recorded step by step by simulated experts, together with the text-based action format Adaptive Keypose, to train a 9B model with supervised learning using only 401 H200 GPU hours, reaching 93.1% on RoboMME and 71.5% on LIBERO-PRO.

</details>

**Instant-RUA: Less Reasoning through Skill and Program Reuse**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46283_slides.en.pdf?v=ef0b0d2d25456e49>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46283_slides.pdf?v=7b256723f54d0cb4>) · [arXiv](<https://arxiv.org/abs/2612.46283>) · [Code](<https://github.com/chenkangjie1123/Instant-RUA>) · [HF](<https://huggingface.co/papers/2612.46283>)

<details>
<summary>Summary</summary>

\*\*Instant-RUA no longer pursues "making the large model think faster" but rather "making the large model think less": it compiles robot action sequences that were successfully executed before into executable programs, and in new scenes it reuses them directly after performing local visual alignment separately for each contact point (grasp point, placement point), invoking the language model only when transfer fails or execution goes wrong. Across six simulation suites, it achieves an average 8.44× speedup over Fast-RUA⋆ on shared successful samples, and the success rate rises from 82.6% to 95.9%. However, a large part of the success-rate gain comes from manually designed task-specific geometric skills, and the speedup was measured in wall-clock time in simulation without real-time rate limiting.\*\*

</details>

**Kinvas: Grounding World Action Models with Kinematic Canvases**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44926_slides.en.pdf?v=5dd7229a2090274a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44926_slides.pdf?v=f71d5e18e8e870b9>) · [arXiv](<https://arxiv.org/abs/2612.44926>) · Code · [HF](<https://huggingface.co/papers/2612.44926>)

<details>
<summary>Summary</summary>

\*\*Robots already know their own camera calibration and joint kinematics. Kinvas renders this information into pixel-aligned "kinematic canvases" (each pixel corresponds to a 3D ray point or end-effector surface point in the robot base coordinate frame), which serve as an additional video stream that the world action model (WAM) both takes as input and predicts together with future video and actions. The backbone network needs no modification, and no additional sensors are required. This closes the "action–vision alignment gap": using only half of the DROID data, the RoboLab success rate rises from 27.7% to 44.5% (16.8 points higher than the RGB-only baseline), the success rate under random cameras is 88.8% (baseline 65.0%), and the zero-shot real-robot average is 82% (baseline 39%).\*\*

</details>

**GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44628_slides.en.pdf?v=e037c5e0d398badb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44628_slides.pdf?v=4c203bd23ebf55b9>) · [arXiv](<https://arxiv.org/abs/2612.44628>) · Code · [HF](<https://huggingface.co/papers/2612.44628>)

<details>
<summary>Summary</summary>

Under binary terminal rewards, most GRPO rollout groups are either all successes or all failures, and neither provides a learning signal. GoodRUA addresses this problem with three techniques: it sorts training layouts into four buckets according to "how many wins in the most recent group" and dynamically allocates sampling quotas; on states where the student fails, it lets a teacher take over and provide corrective actions for distillation; and rollouts within the same group share the same set of visual augmentation parameters. Compared with Fast-RUA starting from the same initialization, the proportion of effective mixed groups rises from 17.9% to 51.0%, and training is 2.42x faster. Success rates on LIBERO / LIBERO-PRO / LIBERO-Plus reach 98.50% / 88.12% / 86.79%, respectively.

</details>

**Paidex: Dense Interaction Caption is All You Need**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44304_slides.en.pdf?v=1e104292db0f71dd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44304_slides.pdf?v=756a384cf0f5a528>) · [arXiv](<https://arxiv.org/abs/2612.44304>) · [Code](<https://github.com/primotion-ai/Paidex>) · [HF](<https://huggingface.co/papers/2612.44304>)

<details>
<summary>Summary</summary>

\*\*Paidex argues that when pre-training dexterous hand policies from human first-person videos, the fundamental reason scaling is difficult is that "one task description corresponds to many kinds of hand motions," so the policy only learns the visual shortcut of guessing actions from images. The authors segment about 200,000 hours of video into clips according to each hand's action, target, and contact, generate "Dense Interaction Captions," and combine them with joint training of discrete tokens and continuous flow matching, as well as segment-wise RL guided by the Yuheng progress model, so that instruction-following ability continues to improve with data volume and model scale. The model clearly outperforms baselines such as π0.5 on three simulation benchmarks, HandsOn, DexJoCo-X, and Bench2Dex, and on six real-robot tasks.\*\*

</details>

### December 30, 2026

**PwP: Panoramas without Panoramas: Camera-Controlled 360^circ Video from Any View via Perspective-Only Adaptation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46997_slides.en.pdf?v=204d315718416196>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46997_slides.pdf?v=fd92f74026edefd8>) · [arXiv](<https://arxiv.org/abs/2612.46997>) · [Code](<https://github.com/PwP-360/PwP>) · [HF](<https://huggingface.co/papers/2612.46997>)

<details>
<summary>Summary</summary>

PwP first uses general-domain 360° web videos to learn a camera-controllable video diffusion prior that "can complete a panorama from partial observations," and then adapts it to the driving domain using only \*\*perspective multi-camera videos\*\* from driving datasets (projected into incomplete ERP, with masks removing seams, cut-apart vehicles, and regions without camera coverage, so that only reliable pixels are supervised). In this way, neither adaptation nor inference requires panoramic videos from the target domain, and it can generate camera-controllable complete 360° ERP videos starting from a single view, multiple views, or a full panorama.

</details>

**Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46308_slides.en.pdf?v=3f8d731bb0cbfc19>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.46308_slides.pdf?v=98d45ef812697032>) · [arXiv](<https://arxiv.org/abs/2612.46308>) · [Code](<https://github.com/robota-ai/robota>) · [HF](<https://huggingface.co/papers/2612.46308>)

<details>
<summary>Summary</summary>

\*\*Robota-PD has a frozen "privileged" teacher from the same VLM family (one that reasons longer, or can see simulator ground truth) and the student each attempt the task from the same state, and converts only the difference between their outcomes into the student's reward and advantage; the whole process is pure RL and does not imitate the teacher's tokens. In this way, it raises the LIBERO success rate of the PEAR agent at low reasoning effort from 13.3% to 46.3%, while using 2.5-2.7x fewer thinking tokens per turn; when training a new RGB-only agent from scratch, it reaches a success rate on par with PEAR (72.7% vs. 73.6%) using about 1/3 of the compute (4k+ vs. 13k+ GPU hours).\*\*

</details>

**MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45578_slides.en.pdf?v=33fb9b452645951f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45578_slides.pdf?v=82b8f7d73da9d659>) · [arXiv](<https://arxiv.org/abs/2612.45578>) · [Code](<https://github.com/muxin-zhou/MapNavBench>) · [HF](<https://huggingface.co/papers/2612.45578>)

<details>
<summary>Summary</summary>

MapNavBench uses two orthogonal "ladders" to quantify "the gap between the map and the real world": one is the map ladder M1–M5, in which the map becomes progressively more abstract; the other is the world ladder W1–W5, in which the same drawing faces different construction stages of a building. Two frontier VLM agents both navigate through a unified MCP tool interface, and the results show that the more abstract the map, the lower the success rate: 90% at M1, dropping to only 52% at M5, which is basically close to the 47% with no map. But as long as the agent is told its position on the map at every step, the success rate on the simplest sketch returns to 98%. Therefore, the bottleneck lies in matching the camera view to the map (grounding), not in reading the map or planning the route.

</details>

**PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45377_slides.en.pdf?v=cd8e94192cf0c23a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45377_slides.pdf?v=bdef385afa860075>) · [arXiv](<https://arxiv.org/abs/2612.45377>) · Code · [HF](<https://huggingface.co/papers/2612.45377>)

<details>
<summary>Summary</summary>

PodeRUA has a small 2B VLM write just one snippet of Python code per turn: point to a 2D pixel coordinate on the image, then give a 3D offset. 3D geometry and kinematics are handed off to a harness consisting of about 230 lines of deterministic code (depth back-projection + IK). Training data is generated automatically from simulation rollouts by hand-written "code engines" organized by task cluster, without calling frontier large models; at inference, code templates are used for speculative decoding to speed things up. As a result, this small model is more robust than the compared end-to-end VLAs/WAMs under LIBERO-PRO perturbations and on bimanual RoboDojo, and its model time per successful episode is also lower than theirs (0.6 s vs. 2.1-4.1 s).

</details>

**One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.en.pdf?v=e2a5c7d5ecc565c4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.pdf?v=e1cfab7f04e7d62a>) · [arXiv](<https://arxiv.org/abs/2612.43752>) · [Code](<https://github.com/Suchenl/ManyWorlds>) · [HF](<https://huggingface.co/papers/2612.43752>)

<details>
<summary>Summary</summary>

\*\*ManyWorlds uses a frozen video generation model (MiniMax-H3-turbo) to re-render the appearance of a single robot demonstration (changing the scene, lighting, materials, distractors, robot appearance, and objects), keeping the original actions as labels. It then compares each generated video against the original video at corresponding time steps (camera, robot keypoints, object trajectories, ghost arms, initial state, temporal artifacts, exposure, and whether the edit actually took effect), and keeps only the videos that pass these checks. In a human audit, this filtering reduced the proportion of "action-incompatible" videos from 23.9% to 3.3%; with the same number of variants per demonstration, the average success rate on RoboTwin rose from 29.2% with random selection to 38.3%. The authors also release 80,894 video-action pairs covering 25 embodiments.\*\*

</details>

**PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43639_slides.en.pdf?v=acfc08cbbeb08edc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43639_slides.pdf?v=6370302bbfc04c4e>) · [arXiv](<https://arxiv.org/abs/2612.43639>) · [Code](<https://github.com/DAVIAN-Robotics/PointmapVLA>) · [HF](<https://huggingface.co/papers/2612.43639>)

<details>
<summary>Summary</summary>

\*\*PointmapVLA takes the metric 3D coordinates in the robot base frame corresponding to each pixel (a robot-centric pointmap) as an input alongside RGB, and performs two-stage joint pretraining using 210,000 robot demonstrations with pointmaps and 10.7 million pointmap-paired 3D spatial VQA samples. It outperforms strong baselines on LIBERO-Plus (92.4%), RoboCasa (78.2%), and three real-robot tasks, and ablation experiments show that three things all contribute: the base coordinate frame, using pointmaps already in the pretraining stage, and spatial VQA supervision.\*\*

</details>

**SLALOM: Streaming Localization And Long-term Object Mapping from Video**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42257_slides.en.pdf?v=bdc370b3781cdbdf>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42257_slides.pdf?v=cda1e8baf0b8f75b>) · [arXiv](<https://arxiv.org/abs/2612.42257>) · Code · [HF](<https://huggingface.co/papers/2612.42257>)

<details>
<summary>Summary</summary>

SLALOM jointly trains a multi-view Transformer on top of VGGT-Ω that simultaneously predicts camera poses, amodal 3D cuboids, and semantic embeddings from short windows of 4 RGB frames, and then uses "the same object seen repeatedly" to add long-range constraints to an incremental camera–object factor graph (iSAM2). Using only RGB, without external poses or depth, it can build metric-scale persistent object maps online: on CA-1M, its mapping accuracy exceeds MapDet3D, an RGB method that uses ground-truth poses, while its camera trajectory accuracy is close to current streaming reconstruction / SLAM methods.

</details>

**GRAM: Geometric Relational Action Model for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40603_slides.en.pdf?v=a3495dc5b4cb9735>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40603_slides.pdf?v=713b283e38f0b5bd>) · [arXiv](<https://arxiv.org/abs/2612.40603>) · [Code](<https://github.com/zhongyingji/gram>) · [HF](<https://huggingface.co/papers/2612.40603>)

<details>
<summary>Summary</summary>

The authors find that VLAs that produce actions via "predicting future visual goals + inverse dynamics" take a shortcut: they attend almost exclusively to the predicted visual goal and barely use additional geometric inputs even when these are provided. GRAM organizes geometric information into pairwise relation tokens between the "hand (actor)" and the "target object (target)", then decodes them into a small number of action proposals, forcing the policy to genuinely use 3D geometry. It ranks first on RoboCasa GR1 Tabletop (77.0%), on RoboCasa-Geom, a spatial generalization benchmark newly proposed by the authors, and on real-robot height-variation tasks with the IRON humanoid robot, with the largest gains in tabletop height-variation scenarios.

</details>

**ChangeJEPA: Learning and Planning in the Space of Changes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.en.pdf?v=9a72c5f83020e09e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.pdf?v=4b7ea50ccbbaebe2>) · [arXiv](<https://arxiv.org/abs/2612.32781>) · [Code](<https://github.com/1e12Leon/ChangeJEPA>) · [HF](<https://huggingface.co/papers/2612.32781>)

<details>
<summary>Summary</summary>

\*\*ChangeJEPA makes a visual world model no longer predict future images or future embeddings; instead it predicts only a small number of geometric "change quantities" measured from RGB (displacement, rotation angle, apparent scale; 2-6 scalars per time span). During planning, it directly matches the "predicted change" against the "expected change from the current image to the goal image". Across four tasks, TwoRoom / PushT / Reacher / Cube, it achieves an average planning success rate of 97.81% (95.69% even with only 10% of the data), its predictor has less than 1% of LeWM's parameters, and its first planning is about 4x faster. The cost is that "which changes matter and how to measure them" is specified entirely by hand, using color and geometric rules.\*\*

</details>

### December 29, 2026

**Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45387_slides.en.pdf?v=353f0bbe57371035>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45387_slides.pdf?v=ed4f4fe84118dd53>) · [arXiv](<https://arxiv.org/abs/2612.45387>) · [Code](<https://github.com/y-y-sheng/Look-Ahead-Together-Act-Locally>) · [HF](<https://huggingface.co/papers/2612.45387>)

<details>
<summary>Summary</summary>

\*\*Coordination and control are split into two parts: a shared VLM "brain" that sees the viewpoints of all robots is responsible only for predicting the scene a few steps ahead, trained by aligning with future 3D features extracted by a frozen VGGT, and it then outputs a dedicated guidance signal for each robot; each robot still uses its own single-robot policy (expert) to produce actions, reading this guidance through a zero-initialized cross-attention adapter. On six 2–4-robot tasks in RoboFactory, the average success rate is 86.8% (the best published baseline is 37.7%), and on RoboTwin 2.0 dual-arm tasks it is 73.5%. A single expert can be swapped out directly, without retraining the brain or the other experts.\*\*

</details>

**Gamma-Zero (γ\_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44265_slides.en.pdf?v=84aacc2d1e5fb3fb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44265_slides.pdf?v=3115d21b6c208950>) · [arXiv](<https://arxiv.org/abs/2612.44265>) · [Code](<https://github.com/Gamma-Robot/Gamma-Zero>) · [HF](<https://huggingface.co/papers/2612.44265>)

<details>
<summary>Summary</summary>

γ₀ first learns hand-object interaction from ten thousand hours of human first-person video, then, via unidirectional attention, generates humanoid whole-body actions conditioned solely on the interaction latent states and tracks them at high frequency. It ranks first in overall success rate on LocoManiLab, HumanoidArena, and the real robot, with the largest advantage on compositional tasks.

</details>

**TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44071_slides.en.pdf?v=f6a9038174483dbb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44071_slides.pdf?v=183d28e95d5750e1>) · [arXiv](<https://arxiv.org/abs/2612.44071>) · [Code](<https://github.com/ReaganWu/TouchOrPose>) · [HF](<https://huggingface.co/papers/2612.44071>)

<details>
<summary>Summary</summary>

\*\*This paper builds a diagnostic benchmark, TouchOrPose. The approach compares which frame presses harder on frame pairs where "the estimated hand poses are nearly identical but the measured pressures differ," adds two reference baselines, "hand pose only" and "retrained with the image removed," and also uses motion capture to independently measure the true hand pose. The results show that HOPE and TouchAnything do indeed read out more information than the estimated hand pose, but a large part of this is merely hand-shape detail missed by the video hand-pose estimator. A nearest-neighbor lookup using motion-capture hand poses, without looking at the image at all, can outperform HOPE and match TouchAnything. The authors therefore argue that vision-to-touch models should only be scored on "the part beyond the hand pose itself."\*\*

</details>

**HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42892_slides.en.pdf?v=b61ecf09b268be1e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42892_slides.pdf?v=0d9376771d381392>) · [arXiv](<https://arxiv.org/abs/2612.42892>) · Code · [HF](<https://huggingface.co/papers/2612.42892>)

<details>
<summary>Summary</summary>

\*\*HOIDirector, within a pretrained Cosmos2.5-2B image-to-video DiT, concatenates video tokens and "motion tokens" (MANO 3D hands + 2D object trajectories) into a single sequence and denoises them jointly; it then aligns them using two mechanisms: a cross-modal attention head supervised by projected joint/object positions, and, during conditional generation, letting motion tokens directly borrow the RoPE positional encodings of the corresponding video patches. This allows a 2B model to perform joint generation as well as generation conditioned on hands or trajectories, and its consistency between video and hand motion (HAE 0.028) is better than that of the 5B HandWorld (0.044).\*\*

</details>

**Code2World2Action: Code-Guided World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42338_slides.en.pdf?v=ee15b1ea9e75b74c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.42338_slides.pdf?v=de34f0124b136389>) · [arXiv](<https://arxiv.org/abs/2612.42338>) · [Code](<https://github.com/BWR-hhh/Coding-WAM>) · [HF](<https://huggingface.co/papers/2612.42338>)

<details>
<summary>Summary</summary>

\*\*Coding-WAM has a coding agent first build, from a single RGB-D image, a physical twin scene composed of simple geometric primitives, then write code, run simulations, and revise repeatedly inside it until the robot accomplishes the task in simulation; this successful simulation is then rendered from the robot's camera viewpoint into a "twin video," which is given to a world action model (WAM) as an in-context reference, and the WAM executes in closed loop. Replacing human demonstration videos with twin videos raises the average success rate on 7 unseen RoboTwin tasks from 54.6% to 61.6%; on the real robot, a never-before-seen blue can in a new layout succeeds 24/30 times.\*\*

</details>

**Improving Generalist Policies via Contrastive Flow at Test-Time**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27445_slides.en.pdf?v=dde25edb79eba5b2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27445_slides.pdf?v=27327918dbd2b783>) · [arXiv](<https://arxiv.org/abs/2612.27445>) · [Code](<https://github.com/dwipddalal/ContrastFlow>) · [HF](<https://huggingface.co/papers/2612.27445>)

<details>
<summary>Summary</summary>

\*\*The text-to-vision attention of generalist robot policies actually already "looks at the right places," but the actions do not follow through. At test time, ContrastFlow masks out these high-attention visual tokens so that the same frozen policy produces a "negative reference" velocity, and then, during flow-matching integration, amplifies the difference between the two velocity predictions "with/without this visual evidence." In this way, without any training and without external models, it makes the actions of 5 policies, including π0.5 and Cosmos3, better fit the current scene. On simulated OOD benchmarks, success rates improve by about 4–7 percentage points; on real-robot fine-alignment tasks, success rates more than double, with only a slight increase in inference latency.\*\*

</details>

### December 28, 2026

**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.en.pdf?v=59c097b1cdc33af6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.pdf?v=bf20402c21ae4ccd>) · [arXiv](<https://arxiv.org/abs/2612.41456>) · [Code](<https://github.com/H-EmbodVis/Uspace>) · [HF](<https://huggingface.co/papers/2612.41456>)

<details>
<summary>Summary</summary>

\*\*Uspace builds a "native" streaming multimodal large model on Qwen3.5: video is fed in causally, frame by frame, and the model decodes each frame's dense depth, camera pose, and scale directly from the LLM's own hidden states; the same states are also used to answer spatial questions and to decide when to speak. It requires no external 3D module. The 4B model matches the streaming reconstruction model CUT3R on camera pose and does better on video depth; it scores 74.2 on VSI-Bench and 96.1% answer-timing accuracy on Stream3D-Bench, at about 33 ms per frame.\*\*

</details>

**Motion World Models for Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41448_slides.en.pdf?v=d383b42c0656943f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41448_slides.pdf?v=711d9b66c9c57447>) · [arXiv](<https://arxiv.org/abs/2612.41448>) · [Code](<https://github.com/LostXine/MWMs>) · [HF](<https://huggingface.co/papers/2612.41448>)

<details>
<summary>Summary</summary>

\*\*Multi-view RGB, dense pixel motion (optical flow), and relative depth are "tiled" (view tiling) into the same video frame, and the pretrained video diffusion model Wan2.2-5B is fine-tuned only with LoRA to jointly predict these three kinds of future; a discrete, classification-style Action Expert then reads the internal features from its single forward pass to directly output action chunks. The resulting MWMs, using only CALVIN's own data, reach an average sequence length of 4.743 on ABC→D, and also clearly outperform RGB-only world models on a real robot.\*\*

</details>

**Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.en.pdf?v=82d705d285eb3efc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.pdf?v=a3ebe33185c6bcc6>) · [arXiv](<https://arxiv.org/abs/2612.40783>) · Code · [HF](<https://huggingface.co/papers/2612.40783>)

<details>
<summary>Summary</summary>

\*\*Obs2Act splits a robot agent's execution experience into two parts by function: strategic lessons are written into a text memory, while perceptual computations (3D geometry, contact judgments) are compiled into self-checking Python tools. It then uses a structured "blackboard" record, one per subtask, to perform failure attribution, deciding whether a given failure should be fixed by repairing a tool or by adding a lesson. The whole process does not update model parameters. After three rounds of evolution, the overall success rate across three real-robot tasks is 40 percentage points higher than the text-memory-only baseline RPent (93.3% vs 53.3%), with 44.3% fewer tokens amortized per success on average; the frozen tools still work when the camera viewpoint is changed, objects are moved, new tasks are introduced, or a more lightweight execution model is swapped in.\*\*

</details>

**HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40471_slides.en.pdf?v=adebab8bc3e13003>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40471_slides.pdf?v=a1fce496d09ae09a>) · [arXiv](<https://arxiv.org/abs/2612.40471>) · Code · [HF](<https://huggingface.co/papers/2612.40471>)

<details>
<summary>Summary</summary>

HOI-World adds a point-cloud latent branch to the pretrained video diffusion model Wan2.2-5B. Given the first-frame image, the first-frame 3D hand-object geometry, and a text prompt, it simultaneously generates, within a single denoising process, the future RGB video and a "canonicalized 4D point cloud" with correspondences to the first frame, and then fits MANO hand parameters and the object's rigid-body poses from the point cloud. In this way, motion priors learned from internet videos are applied to 4D hand-object interaction prediction.

</details>

**Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37610_slides.en.pdf?v=d5220bf3f3e4157d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37610_slides.pdf?v=108a089d6dd3b2d5>) · [arXiv](<https://arxiv.org/abs/2612.37610>) · Code · [HF](<https://huggingface.co/papers/2612.37610>)

<details>
<summary>Summary</summary>

\*\*This paper studies the problem of "when a user changes their mind midway by voice, the robot correctly completes the new task by continuing from the current state without resetting the environment." The authors present two contributions: first, the evaluation benchmark Talk2Switch, which distinguishes between "achieving the new goal" and "achieving it together with all constraints"; second, the framework SHINE, in which four role-specific LLM agents plus a time-indexed scene memory direct a VLA, fine-tuned via the RSI data pipeline, to carry out execution. On LIBERO-Goal-Switch, SHINE raises the instruction success rate of π0.5 from 9.74% to 73.57% (+63.83 percentage points); in voice interaction, its interaction success rate is 41.19 percentage points higher than the ASR+Agent baseline.\*\*

</details>

### December 25, 2026

**WAM Beats VLA on Most Tasks in a Controlled Comparison**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41454_slides.en.pdf?v=e0d8dd5765aece84>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41454_slides.pdf?v=f20ac74085f85e89>) · [arXiv](<https://arxiv.org/abs/2612.41454>) · [Code](<https://github.com/iPPLab/WAM-vs-VLA>) · [HF](<https://huggingface.co/papers/2612.41454>)

<details>
<summary>Summary</summary>

The authors attach structurally identical 638M flow-matching action experts, each trained from scratch, to two pretrained backbones of comparable scale (Qwen3-VL-8B and Wan2.2-TI2V-5B), and train them with the same data and training recipe. Under these strictly controlled conditions, the world action model W-WAM achieves higher overall success rates than the VLA model Q-VLA on all three benchmarks, LIBERO, RoboTwin, and RoboCasa, winning 62 of 114 tasks; the stronger the perturbation and the more data, the larger the lead. This advantage comes from video-prediction supervision during training: after the video loss is removed, W-WAM falls behind Q-VLA in all 6 settings.

</details>

**PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41052_slides.en.pdf?v=5c418efbcfbe74cd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41052_slides.pdf?v=99fbc5bc57d246f5>) · [arXiv](<https://arxiv.org/abs/2612.41052>) · Code · [HF](<https://huggingface.co/papers/2612.41052>)

<details>
<summary>Summary</summary>

PhysBarrier-WM uses stateless dithering to eliminate 4-bit quantization cheating, uses a division-free Triton polytope DCBF for sub-millisecond certified projection, and pairs these with a structure-preserving online world model, reducing OOD penetration to 0.39% and raising safe success to 82.3% in simulation, but the way some of the gains are measured should be viewed with caution.

</details>

**MoRA-World: A World Robots Can Practice In**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40964_slides.en.pdf?v=f2e41a20018522fb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40964_slides.pdf?v=cd2424daf0e91c84>) · [arXiv](<https://arxiv.org/abs/2612.40964>) · [Code](<https://github.com/morphi-ai/MoRA-World>) · [HF](<https://huggingface.co/papers/2612.40964>)

<details>
<summary>Summary</summary>

\*\*MoRA-World builds a hybrid neural simulator in which a physics engine handles "geometry and contact" and a 33B video model fine-tuned on 5,175 hours of cross-embodiment manipulation video handles "making it look real." It is used for three things at once: real-time VR teleoperation at 24 fps; using OMP to expand 1 demonstration into multi-layout, photorealistic three-view training data (the average success rate across five real-robot tasks rises from 18% to 66%); and closed-loop policy evaluation (Pearson r = 0.98 between simulated and real-robot success rates across 10 conditions, MAE 3.7%).\*\*

</details>

**From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40954_slides.en.pdf?v=9d9807abcb5b7bc4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40954_slides.pdf?v=29df88e885d89464>) · [arXiv](<https://arxiv.org/abs/2612.40954>) · [Code](<https://github.com/wan-research-group/EmbodiedPerf>) · [HF](<https://huggingface.co/papers/2612.40954>)

<details>
<summary>Summary</summary>

\*\*EmbodiedPerf shifts efficiency evaluation of embodied AI from "how fast a single inference is" to "how much time and energy it takes to complete a task, and whether the control loop can respond on time." Using a unified measurement contract, high-/low-level co-execution benchmarks, and task-level metrics, it finds that most of a task's time and energy is spent outside accelerator computation; based on this, it builds a cross-layer performance model (task latency error ≤11.2%, energy error ≤3.1%) and a GPU-sharing runtime, Policy Backbone. Policy Backbone reduces control P99 by up to 5.8× and raises the number of successful landings in humanoid robot simulation from 28/50 to 47/50.\*\*

</details>

**WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40532_slides.en.pdf?v=71e5833986502dfd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40532_slides.pdf?v=24e03b2d212fcc46>) · [arXiv](<https://arxiv.org/abs/2612.40532>) · [Code](<https://github.com/worldEngineDev/WEDex-Harness>) · [HF](<https://huggingface.co/papers/2612.40532>)

<details>
<summary>Summary</summary>

WEDex uses the same tool-calling harness to let 7 frontier large models, with zero training, directly control a real dual-arm + dual five-fingered dexterous hand robot to complete 33 tasks, across a total of 4,305 human-judged trials. The strongest, GPT-6.3 Astra, has a success rate of only 45.2%, and the weakest only 4.8%. The models' performance is highly unstable (Astra 6.3 succeeded at least once on 22 tasks, but succeeded in all ten trials on only 5). Failures concentrate in two places: the first grasp, and "using an object in hand to act on another object" (e.g., inserting a key into a lock). Ablations show that for this kind of interface, camera calibration matters more than depth; turning reasoning "deeper" is not necessarily better either, because both thinking time and action time are deducted from the same 40-minute time limit.

</details>

**Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39846_slides.en.pdf?v=615ad6c2c865d3a5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39846_slides.pdf?v=383f465773ee03fe>) · [arXiv](<https://arxiv.org/abs/2612.39846>) · [Code](<https://github.com/GANWANSHUI/Spatial-Coding-First-Exam>) · [HF](<https://huggingface.co/papers/2612.39846>)

<details>
<summary>Summary</summary>

The paper builds a benchmark: given only a single real RGB image, a VLM must, without the help of any external perception model, write executable Blender scene code in metric units on its own, and the rendered depth, semantics, and appearance are then compared against ground truth. The strongest model, GPT-6.3 Astra \[Max\], outperforms all 5 specialized depth models on the macro-averaged depth metrics across six datasets (AbsRel 0.082 vs. 0.161 for DA3, δ1 93.0% vs. 74.1%). The paper also uses Sim2Sim2Sim and Real2Sim2Real experiments to preliminarily show that such "code-reconstructed scenes" can be used to plan actions and transfer back to the original environment.

</details>

**From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39800_slides.en.pdf?v=cd729888fa4d09a2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39800_slides.pdf?v=eb483add6cd0099a>) · [arXiv](<https://arxiv.org/abs/2612.39800>) · Code · [HF](<https://huggingface.co/papers/2612.39800>)

<details>
<summary>Summary</summary>

\*\*This paper decomposes articulated objects into three levels, "fine-grained geometric components → rigid links → joints with dynamics parameters," and uses an autoregressive VLM to write these three levels as a code-like sequence generated in one go; training uses mixed supervision from 430,000 assets with only part annotations and 30,000 complete simulation assets. The generated results can be directly exported to USD/URDF and placed into Isaac Sim, and they lead on both geometry and joint metrics on PartNet-Mobility; after π0.5 is fine-tuned on simulation trajectories collected with them, it can also complete tasks such as opening and closing a microwave and closing a laptop on real objects.\*\*

</details>

**DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39173_slides.en.pdf?v=b86d987e8de136d5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39173_slides.pdf?v=26f62eeeda2d348f>) · [arXiv](<https://arxiv.org/abs/2612.39173>) · [Code](<https://github.com/robbyant-research/DreamTamer>) · [HF](<https://huggingface.co/papers/2612.39173>)

<details>
<summary>Summary</summary>

DreamTamer finds that changing the seed of an action-conditioned world model changes the predicted outcome and that this is determined by the early denoising steps; it therefore uses reinforcement learning focused on the early steps, adding a motion reward and a downward penalty, which reduces cross-seed variance on three models and raises real-robot success recall to 90.6%.

</details>

**SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30876_slides.en.pdf?v=c98442928f50fa9f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30876_slides.pdf?v=54fab5ecc3df4396>) · [arXiv](<https://arxiv.org/abs/2612.30876>) · [Code](<https://github.com/HVision-NKU/SpaceNeXt>) · [HF](<https://huggingface.co/papers/2612.30876>)

<details>
<summary>Summary</summary>

\*\*SpaceNeXt has the VLM do only one thing: find the objects mentioned in the question within the video, and give the frames in which they appear and where their bounding boxes are. It then uses frozen SAM 3.1 and DA3 to lift these objects into a single shared metric 3D space, and uses fixed geometric functions to compute answers such as distance, size, and direction. This design structurally guarantees that "the answer is consistent with the geometry". The 4B model, trained on only 17K grounding/counting samples, scores 76.5 on ReVSI, 18.2 higher than the strongest open-source baseline.\*\*

</details>

### December 24, 2026

**The Geometry of Action-Induced Change in World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39633_slides.en.pdf?v=96141b9dcc1f3de8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39633_slides.pdf?v=e485bc4bc2504a37>) · [arXiv](<https://arxiv.org/abs/2612.39633>) · [Code](<https://github.com/yupuyao/l2wm>) · [HF](<https://huggingface.co/papers/2612.39633>)

<details>
<summary>Summary</summary>

The authors reset the same state in a simulator and try out a large number of actions, finding that "action-induced change" in a world model's latent space is locally only a few to a dozen or so dimensions, but that this low-dimensional subspace rotates as the state changes. Based on this, they propose L2WM: the full state is preserved via a residual path, each step updates only within a low-rank subspace predicted from history, and the action mixing matrix can be precomputed in parallel for all candidate actions. As a result, it achieves an average planning success rate of 93.3% on 4 visual control tasks, 10.0 pp higher than LeWM, with 9.66× faster solving.

</details>

**SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38982_slides.en.pdf?v=c0ad93abb2696996>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38982_slides.pdf?v=82fa19edabd563f3>) · [arXiv](<https://arxiv.org/abs/2612.38982>) · [Code](<https://github.com/Thrillcrazyer/SunyaWM>) · [HF](<https://huggingface.co/papers/2612.38982>)

<details>
<summary>Summary</summary>

\*\*The paper first uses controlled experiments to show that whether a visual world model's latent state is "good" cannot be judged by isolated static metrics such as effective rank or linear probes (the authors call this the Rank–Control paradox); what actually predicts control success rate is the quality of action-conditioned state transitions. Based on this, the authors propose SunyaWM: it places image latents and actions in the same sequence and jointly trains the encoder, dynamics, and planner end to end with 4-mode masked Rectified Flow; at test time, the same network "completes the trajectory between the start and the goal, then self-verifies forward," without requiring search, remaining-step hints, or test-time gradients. Its average success rate across 7 settings in 6 environments is 90.8%, higher than the strongest baseline's 85.1%, while the effective rank of its latent space is only about 10.\*\*

</details>

**Memor: Scaling Flexible Memory Decoding for Spatial Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38632_slides.en.pdf?v=b2de798f407a1ec2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38632_slides.pdf?v=dfd29bf621da2a16>) · [arXiv](<https://arxiv.org/abs/2612.38632>) · [Code](<https://github.com/facebookresearch/memor>) · [HF](<https://huggingface.co/papers/2612.38632>)

<details>
<summary>Summary</summary>

\*\*Memor is pretrained using only camera poses and metric geometry, encoding multi-view images into a shared "scene memory" (the same weights are used offline and online); it then freezes this 6B backbone and trains only lightweight cross-attention decoders to query it. It is currently the strongest feed-forward model for 3D reconstruction, matching or exceeding SfM on up to 2,048 views without BA; it also matches or exceeds specialized methods on 4D tracking, 3D language grounding, robot navigation, and static/dynamic novel view synthesis, and performance on these tasks keeps improving as pretraining scale increases.\*\*

</details>

**JevBot: Embodied Decision Models as Efficient Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38446_slides.en.pdf?v=a107778f8fe0f864>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38446_slides.pdf?v=786355e0e9dd1d48>) · [arXiv](<https://arxiv.org/abs/2612.38446>) · [Code](<https://github.com/AIGeeksGroup/JevBot>) · [HF](<https://huggingface.co/papers/2612.38446>)

<details>
<summary>Summary</summary>

JevBot converts a 27B decision model into a keyframe policy that uses a single forward pass and generates zero tokens, first imitating demonstrations and then applying reinforcement learning with binary rewards. It achieves a 59.1% success rate on RLBench-18 at 0.331 seconds per round and zero-data real-robot transfer with 100/120 successes, but its precision still lags behind 3D-specialized policies.

</details>

**WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38306_slides.en.pdf?v=ec4a0659d1b22bbd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.38306_slides.pdf?v=8ee327c45c191710>) · [arXiv](<https://arxiv.org/abs/2612.38306>) · [Code](<https://github.com/WURO-AI/WorldRUA>) · [HF](<https://huggingface.co/papers/2612.38306>)

<details>
<summary>Summary</summary>

\*\*WorldRUA lets an off-the-shelf large-model agent grow its own "foveated" geometric world model while it works: every robot program segment is first rehearsed in the model with an "uncertainty margin," and only steps proven safe are executed on the real robot; when uncertain, it actively moves the wrist camera to look, and the model is retained across tasks. This moves trial and error from the robot into the model. As a result, it achieves a 90.6% success rate on RoboTwin 2.0 (strongest baseline with the same model: 85.0%), takes 37% less time per episode, and uses 58% fewer environment steps on LIBERO-PRO.\*\*

</details>

**Roll-JEPA: Compressing the World Without Losing Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37438_slides.en.pdf?v=4fa41f46b249035d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37438_slides.pdf?v=3c9f439ddd3eab32>) · [arXiv](<https://arxiv.org/abs/2612.37438>) · [Code](<https://github.com/teee000/Roll-JEPA>) · [HF](<https://huggingface.co/papers/2612.37438>)

<details>
<summary>Summary</summary>

Roll-JEPA uses the same encoder to encode the current frame and future frames, then trains two things: first, a shared predictor rolls out step by step according to expert action chunks to predict the latents of future frames, and the gradient of this prediction error is also backpropagated into the "future targets" themselves; second, the representations at both time points are each used to predict expert action chunks. The former compresses the visual representation into a few directions, and the latter prevents representation collapse. The whole framework uses no EMA, stop-gradient, or any anti-collapse regularization. At inference it has only about 20M parameters, it trains in about 2 hours on a single RTX 5090, and it reaches a 96.7% success rate on LIBERO, 97.3% with image augmentation, and 86.1% on LIBERO-Plus. It shows that a small policy, as long as its representation is compact and control-relevant, can also approach the performance of billion-parameter-scale VLAs.

</details>

**Parallelizing Flows for One-Pass Action Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.en.pdf?v=7e5bc202a5cdf607>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.pdf?v=96f02bff9e5261fb>) · [arXiv](<https://arxiv.org/abs/2612.37079>) · [Code](<https://github.com/ky-ji/OneFlow>) · [HF](<https://huggingface.co/papers/2612.37079>)

<details>
<summary>Summary</summary>

\*\*OneFlow takes the process in flow-matching policies that originally "runs N denoising steps serially within one replanning" and spreads it "diagonally" across adjacent replannings: it maintains a rolling pipeline of N action chunks staggered across noise levels, and each replanning performs only one batched forward pass to advance all chunks by one step while simultaneously emitting one fully denoised action chunk. The whole method is training-free and does not modify the model; on FM policies, VLAs, and world action models, a single forward pass matches or even exceeds the success rate of multi-step denoising. Combined with a dedicated execution engine (OneFlow+), end-to-end action generation is up to 30× faster (GR00T N1.7 drops to 9.77 ms), and the real-robot hockey puck return rate rises from 6% to 66%.\*\*

</details>

**Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37032_slides.en.pdf?v=566b73b5b6119545>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37032_slides.pdf?v=34c567f9e503bccd>) · [arXiv](<https://arxiv.org/abs/2612.37032>) · [Code](<https://github.com/ant-research/Touch-AoE>) · [HF](<https://huggingface.co/papers/2612.37032>)

<details>
<summary>Summary</summary>

\*\*Touch-AoE defines hand pose, a "signed distance field from the hand to the object surface," contact, and relative tactile intensity in a unified way on the same MANO hand mesh (EHI), and trains FeelFormer to predict these four quantities using only 4 frames of egocentric RGB plus camera intrinsics. To let bare-hand geometric data and gloved tactile data complete each other's labels, the authors use a video editing model to create bidirectional "glove-on/glove-off" appearance pairs. Finally, they use it to automatically annotate 2,000 hours of human video with geometry and touch, then pretrain on these annotations, reducing hand pose error and tactile response error on three real-world dexterous hand datasets.\*\*

</details>

**EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34004_slides.en.pdf?v=56e378232bc56a96>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34004_slides.pdf?v=4953f742ca8545fa>) · [arXiv](<https://arxiv.org/abs/2612.34004>) · [Code](<https://github.com/meituan-longcat/EmbodiGrade>) · [HF](<https://huggingface.co/papers/2612.34004>)

<details>
<summary>Summary</summary>

EmbodiGrade decomposes embodied generalization into 10 controlled dimensions and evaluates 21 models on 568 lab tasks and real-world work tasks, finding that novel actions and novel positions are the hardest to generalize to, that the highest real-task success rate of VLM agents is only 34%, and that the open-loop metric IWDE correlates with closed-loop rankings at ≥0.90.

</details>

**Understanding Active Perception in MLLM-Based Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20083_slides.en.pdf?v=09bcd99f09adb145>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20083_slides.pdf?v=d1be89180e75821f>) · [arXiv](<https://arxiv.org/abs/2612.20083>) · Code · [HF](<https://huggingface.co/papers/2612.20083>)

<details>
<summary>Summary</summary>

\*\*This work adds a "Look (take a glance)" tool to the approach of "directly using general-purpose multimodal large models as robot policies": before each action, the model decides by itself whether to obtain an additional image from an arbitrary virtual viewpoint. Without any training, the success rate on 17 hard RoboLab tasks rises from 22.4% to 56.5% (views reconstructed from RGB-D still reach 49.4%), and the API cost per success is about one third of the original. But seeing clearly does not mean doing it right: misreading images, failing to account for the robot's own body constraints, and not understanding object affordances remain the main bottlenecks.\*\*

</details>

### December 23, 2026

**EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37754_slides.en.pdf?v=55e16204b2c8eb2b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37754_slides.pdf?v=640e61aae2a33749>) · [arXiv](<https://arxiv.org/abs/2612.37754>) · [Code](<https://github.com/KyungWonCho/EgoUniVerse>) · [HF](<https://huggingface.co/papers/2612.37754>)

<details>
<summary>Summary</summary>

EgoUniVerse "renders" both the head-camera trajectory and full-body pose into 2D maps laid out in the same way as video (raymap + a humanoid-unwrapped canonical body map + first-person body rendering), hands them to an "embodiment tower" copied from a pretrained video DiT for processing, and applies noising on the pose manifold rather than per pixel. This way a single model can do three things: given only the first frame and text, jointly generate video, a metric-scale camera trajectory, and gravity-aligned full-body motion; reconstruct camera and body from video; and synthesize video according to given actions. On NymeriaPlus and Ego-Exo4D, its world-coordinate joint error is roughly half that of the strongest specialized estimator.

</details>

**Mira-Action: Canonical Visual Action Maps for Robotic World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.36781_slides.en.pdf?v=9ec20ec01e1a48ad>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.36781_slides.pdf?v=3988752b370ea5c5>) · [arXiv](<https://arxiv.org/abs/2612.36781>) · Code · [HF](<https://huggingface.co/papers/2612.36781>)

<details>
<summary>Summary</summary>

\*\*Mira-Action represents robot actions with "Canonical Coordinate Maps" (CCM): each robot pixel stores the normalized 3D coordinates of that surface point under a fixed reference pose. This turns actions into a "video" that is pixel-aligned with the video, appearance-agnostic, and maintains correspondence across time and viewpoints, so it can be placed directly into a pretrained video diffusion model (Wan2.2) as both condition and generation target; the generated CCM can be converted into executable actions with a neural decoder, or used to recover joint angles with a training-free geometric solver (FK + differentiable rendering). The paper outperforms two visual action representations, RGB-mask and pointmap, across four categories of tasks: world modeling, inferring actions from video, policy execution, and cross-embodiment transfer.\*\*

</details>

**Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35514_slides.en.pdf?v=5774315b42b86980>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35514_slides.pdf?v=c218f02f756779ba>) · [arXiv](<https://arxiv.org/abs/2612.35514>) · [Code](<https://github.com/amazon-far/SIMON-Agent>) · [HF](<https://huggingface.co/papers/2612.35514>)

<details>
<summary>Summary</summary>

\*\*SIMON has a coding agent (LLM) "write" 50 Hz humanoid whole-body motion reference trajectories in Python code, which are handed to a pretrained controller capable of world-frame tracking, HERO-S, for execution in physics; the agent compares the "planned trajectory" with the "actually executed trajectory" to identify the causes of failure and revises the code, then distills verified lessons and skills into plain-text context, and the entire process does not update any model weights. In simulation, starting from scratch (no motion priors, no walking policy), it solved 98.4% of 1,856 scenarios. Its skills can also be compiled into LLM-free data generators used to train vision-language planners that can be deployed on real robots; it can also learn by trial directly on a real G1 robot.\*\*

</details>

**AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31345_slides.en.pdf?v=2dac6b84528a636c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31345_slides.pdf?v=31b27eae4d03545f>) · [arXiv](<https://arxiv.org/abs/2612.31345>) · [Code](<https://github.com/ruili3/auro-rua>) · [HF](<https://huggingface.co/papers/2612.31345>)

<details>
<summary>Summary</summary>

AuroRUA trains Qwen3.8-27B into an open-source agent that operates robots by calling tools, relying on two things: first, a toolset whose tools are functionally complementary and mutually substitutable; second, "Reflective Fine-Tuning" (ReF2T). ReF2T has an auditing agent identify the turn in a failed trajectory where the root cause lies, write a reflection, and then restore from the simulator snapshot at that turn to retry, using only successful trajectories for training. The model is trained only in the LIBERO simulation environment with a single Franka arm, yet achieves 80.9% on LIBERO-PRO and 53.8% on ManiSkill3, both surpassing previously trained open-source methods; inference is 5-50 times faster; and it can also transfer zero-shot to real AgileX Piper single-arm and dual-arm platforms.

</details>

**AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30173_slides.en.pdf?v=9424ff926be4c39e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30173_slides.pdf?v=0ef1bc40a040ff1e>) · [arXiv](<https://arxiv.org/abs/2612.30173>) · Code · [HF](<https://huggingface.co/papers/2612.30173>)

<details>
<summary>Summary</summary>

\*\*AstraBrain-Agent is a system that leaves the foundation model untouched and changes only the runtime architecture: using a dual-rate structure of "S1 real-time dialogue/safety + S2 asynchronous role reasoning," together with a bounded event-sourced context, revocable output leases, and stale-decision checks, it lets a robot "stand duty" for long periods (greeting, guiding tours, attracting customers) in venues with constant foot traffic and an ever-changing environment, while being interruptible by people at any moment and handling changed requests at any time without things going wrong.\*\*

</details>

### December 22, 2026

**Keep Moving, Robot**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35234_slides.en.pdf?v=d2a591c7be4da002>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35234_slides.pdf?v=6ca04f1fe4645ffb>) · [arXiv](<https://arxiv.org/abs/2612.35234>) · [Code](<https://github.com/SuhZhang/AsyncRUA>) · [HF](<https://huggingface.co/papers/2612.35234>)

<details>
<summary>Summary</summary>

\*\*AsyncRUA lets a VLM robot agent that "outputs only one end-effector (EEF) command per inference" predict the next command while the robot is still executing the current action (speculative prediction). When the robot reaches the next observation, it immediately executes this predicted command, while the VLM uses the new observation to treat the prediction as a speculative decoding draft for fast verification and correction (command correction); when the directions of two adjacent action segments are close, the controller also switches targets early and blends them mid-motion (motion blending). The entire method requires no training. On LIBERO / LIBERO-Plus / LIBERO-PRO, the average episode time is reduced to 1/1.45, 1/1.36, and 1/1.28 of the original (i.e., speedups of 1.45×/1.36×/1.28×), with success rates essentially unchanged.\*\*

</details>

**Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35146_slides.en.pdf?v=f7660af97e31f268>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35146_slides.pdf?v=f9c9c80b331753ae>) · [arXiv](<https://arxiv.org/abs/2612.35146>) · [Code](<https://github.com/bennidict23/Datum-4B>) · [HF](<https://huggingface.co/papers/2612.35146>)

<details>
<summary>Summary</summary>

\*\*Using scripts driven by simulator state to automatically generate demonstration data consisting of both "reasoning text + textual action commands," and adding two augmentations, "action representation transformation" and "perturbation-correction," SFT alone enables Qwen3.5-4B to match PEAR-27B, which is trained purely with RL, on LIBERO (74.3% vs 74.4%), with only about 1/880 of its training compute, and it can also transfer zero-shot to a real robot; adding a small amount of online RL raises it to 80.6%, but RL mainly makes already-learned skills more stable and cannot learn skills entirely absent from the demonstrations.\*\*

</details>

**Measuring progress in embodied AI for autonomous scientific experimentation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35038_slides.en.pdf?v=1e77317a4b25b87e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35038_slides.pdf?v=1547158e60a64919>) · [arXiv](<https://arxiv.org/abs/2612.35038>) · [Code](<https://github.com/CSU-JPG/LabAtlas>) · [HF](<https://huggingface.co/papers/2612.35038>)

<details>
<summary>Summary</summary>

LabAtlas is a physics-simulation-based embodied scientific experimentation benchmark containing 45 experiments across 8 disciplines. Testing 8 frontier coding agents on it, the authors find that even the strongest, GPT-6.3 Astra, fully completes only 57.8% of the experiments; more importantly, there is an "execution-evidence gap": a robot performing all the operations correctly does not mean it has obtained valid observations capable of answering the scientific question.

</details>

**CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34071_slides.en.pdf?v=f3589b50d0828ec8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34071_slides.pdf?v=d474a95a83ddac53>) · [arXiv](<https://arxiv.org/abs/2612.34071>) · [Code](<https://github.com/cyw-3d/CoSiT>) · [HF](<https://huggingface.co/papers/2612.34071>)

<details>
<summary>Summary</summary>

CoSiT handles "physical correctness" and "looking realistic" separately: a VLM writes code to build a physical scene with only simplified geometry, a physics engine computes the outcomes of interactions, and then a video diffusion renderer conditioned on a "physical proxy video" renders those outcomes into photorealistic multi-view imagery. A VLM agent first repeatedly tries and fails in this simulation, recording which approaches work, and then carries this trial-and-error record as context onto the real robot. As a result, across four real-robot tasks, the total number of action segments is reduced by 62.0% and the total execution time is reduced by 39.7%.

</details>

**Experience Prompting: In-context Adaptation to Object Physics in Video Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34022_slides.en.pdf?v=ce8130cc6e3ca7a7>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.34022_slides.pdf?v=e5a6cdf626a4170a>) · [arXiv](<https://arxiv.org/abs/2612.34022>) · [Code](<https://github.com/eliahuhorwitz/Academic-project-page-template>) · [HF](<https://huggingface.co/papers/2612.34022>)

<details>
<summary>Summary</summary>

\*\*This paper proposes a new task, "in-context physics adaptation," and the Experience Prompting method: one or two raw reference videos of "how an object was previously struck, squeezed, or dropped" are fed, via a ControlNet with dual V-JEPA 2 + VAE encoding and then through supervised cross-attention, into a frozen Wan2.2-5B. Trained only on synthetic data, the model can predict whether the same object will bounce back, deform, or shatter across real scenes, different actions, and different actors (human hands, feet, tools, robots). On a small-scale human-evaluation benchmark, single-reference accuracy is 96.7% and multi-reference accuracy is 82.5%. When it is used as a world model for robot "bridge-building/stacking" planning, video plan accuracy is above 90% in all cases.\*\*

</details>

**Where Thought Meets the World: Anatomy of Embodied Agent Harnesses**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.33998_slides.en.pdf?v=7d85ba0e34693c40>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.33998_slides.pdf?v=acbf5eab045bf334>) · [arXiv](<https://arxiv.org/abs/2612.33998>) · [Code](<https://github.com/xiarunyang/awesome-Rua-Harness>) · [HF](<https://huggingface.co/papers/2612.33998>)

<details>
<summary>Summary</summary>

\*\*This survey treats the "runtime system" layer surrounding foundation models (i.e., the embodied agent harness) as an independent object of study. It uses the closed loop of "context construction -&gt; capability scheduling -&gt; state update" to connect System 2 (reasoning), System 1 (skills), and System 0 (real-time control), and organizes the design space through three gaps: action grounding, sustained interaction, and experience transformation. The core argument is that for robots to move from lab demos to long-term reliable deployment, the bottleneck lies at the system level, requiring models and harnesses to evolve together.\*\*

</details>

**Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.33569_slides.en.pdf?v=7057ec249ce85a65>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.33569_slides.pdf?v=d571b019c6691076>) · [arXiv](<https://arxiv.org/abs/2612.33569>) · [Code](<https://github.com/YS-IMTech/EmbodiedStudio>) · [HF](<https://huggingface.co/papers/2612.33569>)

<details>
<summary>Summary</summary>

The paper proposes \*\*Embodied Studio\*\*: a user describes a task with text, reference images, and grading rules; based on this, a coding agent writes the scene, physical mechanisms, robot control, and deterministic scoring code itself in Blender and Isaac Sim, which are then repeatedly vetted by two independent reviewers for appearance and task quality, and finally an editable task package is exported. The authors used it to build \*\*RoboCha-40\*\*, a set of 40 tasks, to test how well multimodal large models perform when used directly as "robot-use agents" (RUAs). The results show that the strongest model, GPT-6.3 Astra, achieves an overall success rate of only 55%; on collaborative tasks, no model exceeds 30%; and VLA/WAM models such as π0.5 failed to complete a single task.

</details>

**Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31362_slides.en.pdf?v=8983ca22b403d941>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31362_slides.pdf?v=aa49e9b66ce6e78a>) · [arXiv](<https://arxiv.org/abs/2612.31362>) · [Code](<https://github.com/spatial-agi/awesome-spatial-intelligence>) · [HF](<https://huggingface.co/papers/2612.31362>)

<details>
<summary>Summary</summary>

This is a "handbook of spatial intelligence" co-written by about 40 authors from institutions including Oxford, NUS, NTU, Imperial, Stanford, MIT, and Microsoft. It places SLAM, 3D vision, neural rendering, spatial language, GIS, robotics, and cognitive science within a single "representation-centric" framework: the system maintains a world-centric spatial representation R; perception writes into it, reasoning and prediction operate on it, action reads from it, and an update function Ψ keeps it correct over time. The core judgment is that current systems are already quite strong at perception or action at a single moment; what truly remains unsolved is \*\*maintaining, over long periods and amid movement, occlusion, and environmental change, a world state that is consistent, correctable, and usable for action\*\*.

</details>

**SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29342_slides.en.pdf?v=085e1b5f37821110>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29342_slides.pdf?v=5ad15ab6955268f3>) · [arXiv](<https://arxiv.org/abs/2612.29342>) · [Code](<https://github.com/DAGroup-PKU/SwiftWAM>) · [HF](<https://huggingface.co/papers/2612.29342>)

<details>
<summary>Summary</summary>

SwiftWAM trains a "world-action model" of under 0.5B parameters from scratch in a frozen, small DINO feature space: at each step it performs only a single rolling denoising pass, simultaneously predicting future features that are "dense for the near 8 frames + sparse for the far 16–64 frames," and then hands them to an inverse dynamics model (IDM) that cannot see the language instruction to output actions. On RoboTwin 2.0, the LIBERO suite, and the MIKASA memory tasks, it outperforms baselines trained from scratch under the same conditions, and also outperforms several pretrained models with billions of parameters, and it can perform closed-loop control of a real dual-arm robot at 15–30 Hz on a single RTX 4090.

</details>

**Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19876_slides.en.pdf?v=c40c4458dfab83b8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19876_slides.pdf?v=13a5b1b081f99dfe>) · [arXiv](<https://arxiv.org/abs/2612.19876>) · Code · [HF](<https://huggingface.co/papers/2612.19876>)

<details>
<summary>Summary</summary>

Between an upstream large model (System 1, called via a remote API, with response latency ranging from several hundred milliseconds to several seconds) and low-level motor control (System 0), the authors insert Sys0.5, a 20 Hz proprioceptive executor with only 319k parameters trained with PPO. It treats the joint-target chunks sent from upstream as "motion guidance" rather than rigidly replaying them; when a chunk runs out, it takes over the whole hand on its own to prevent the object from slipping. On a simulated LEAP Hand Rubik's cube reorientation task, it outperforms a variety of baselines under 250–1000 ms latency, can reduce the upstream request frequency by 45–70%, and its gains also grow as the upstream policy becomes stronger.

</details>

### December 21, 2026

**ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31059_slides.en.pdf?v=3314823876b5ff24>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.31059_slides.pdf?v=d3f42657bf42de59>) · [arXiv](<https://arxiv.org/abs/2612.31059>) · [Code](<https://github.com/ExecWorld/execworld>) · [HF](<https://huggingface.co/papers/2612.31059>)

<details>
<summary>Summary</summary>

ExecWorld has a multimodal LLM agent write code from robot or human-hand manipulation videos to construct a simulatable world (3D assets, robot configuration, tasks, and policies), and then actually executes the tasks in Isaac Sim. The execution results are organized into three tiers of quantitative feedback: visual consistency, physical validity, and task constraints. Based on this, the agent locates whether an error lies in the world model or in the policy, and then iteratively revises it. On Video2World, it achieves the highest V2WScore among fully automatic methods, 68.14; on complex tasks, it raises the success rate from Real2Gym's 25.0% to 66.7%.

</details>

**Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30218_slides.en.pdf?v=107fb3c4c87883f5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30218_slides.pdf?v=0b7d10d97e74039c>) · [arXiv](<https://arxiv.org/abs/2612.30218>) · [Code](<https://github.com/I-ESC/Etak>) · [HF](<https://huggingface.co/papers/2612.30218>)

<details>
<summary>Summary</summary>

\*\*Etak requires no training at all: it uses an off-the-shelf VLM for reasoning and supervision, and an off-the-shelf VLN model only for walking "the short segment right in front of it"; it links the robot's past raw trajectories by semantic region into an associative memory graph (EAM) that can infer "routes never fully traversed before" and self-corrects after each task, and adds three levels of verification: action / progress / task. On HM3D-OVON, A-EQA, and the authors' self-built MMI-Nav, it achieves success rates 24–39 absolute points higher than 15 map-based and VLN baselines.\*\*

</details>

**WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30215_slides.en.pdf?v=1e23808e1f1323b9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.30215_slides.pdf?v=d90e4fab332f914b>) · [arXiv](<https://arxiv.org/abs/2612.30215>) · [Code](<https://github.com/ZYT-AIM/WorldWalker>) · [HF](<https://huggingface.co/papers/2612.30215>)

<details>
<summary>Summary</summary>

\*\*WorldWalker adds just two tools to a general-purpose coding agent, "see" (\`vln\_observe\`) and "walk" (\`vln\_move\`), and then reuses the training pipeline of digital-world agents: first SFT on interleaved image-text navigation trajectories and general agent data, then closed-loop simulation RL that "rewards only whether the goal is ultimately reached." As a result, Qwen3.5-122B's average success rate across four navigation benchmarks rises from 42.7% to 83.4%, surpassing its teacher GPT-6 Astra (79.2%), and its coding ability improves rather than degrades. The paper aims to show that navigation need not rely on dedicated VLN systems and can instead be trained as one capability of a general-purpose agent.\*\*

</details>

**Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29867_slides.en.pdf?v=e097daa10f2d50c9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29867_slides.pdf?v=ca8e66f60e243077>) · [arXiv](<https://arxiv.org/abs/2612.29867>) · Code · [HF](<https://huggingface.co/papers/2612.29867>)

<details>
<summary>Summary</summary>

\*\*Drift-WAM requires neither a multi-step teacher nor a distillation stage, directly training a "one-step" world-action model in which the video branch and the action branch each run only a single forward pass: the video branch uses "Future Video Alignment (FVA)," which pushes the single-pass features obtained from pure-noise input toward the features obtained when "seeing the real future"; the action branch uses a drifting loss computed separately per action component to generate multimodal actions in one step. As a result, on RoboTwin 2.0 it achieves a 92.6% success rate at 45.5 ms per action chunk, essentially on par with the 10-step Faster-WAM (93.1%, 175.9 ms), and outperforms all consistency-distilled one-step baselines.\*\*

</details>

**Native-RUA: Learning to Use Robots Beyond Action Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28879_slides.en.pdf?v=956b9c000cebe03f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28879_slides.pdf?v=1fe0c1e85a22562f>) · [arXiv](<https://arxiv.org/abs/2612.28879>) · [Code](<https://github.com/WZDTHU/NativeRUA>) · [HF](<https://huggingface.co/papers/2612.28879>)

<details>
<summary>Summary</summary>

Native-RUA post-trains an open-source 9B VLM into a robot-use agent: the model only points on RGB images and writes object-anchored Python subgoal code, with 3D computed from calibrated geometry, and it reasons again when contact events occur. Requiring no depth and no external modules, it outperforms mainstream action policies on RoboDojo, RoboTwin, and LIBERO.

</details>

**Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22483_slides.en.pdf?v=93c2139749292f59>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22483_slides.pdf?v=fd4f9f065a246a98>) · [arXiv](<https://arxiv.org/abs/2612.22483>) · [Code](<https://github.com/zhaolin-Sun-AI/Uni-MapX>) · [HF](<https://huggingface.co/papers/2612.22483>)

<details>
<summary>Summary</summary>

\*\*Using only an RGB wrist camera, Uni-MapX exploits the arm's own motion to perform "motion stereo" and builds, online, a millimeter-scale surfel point cloud map annotated with precision, recency, and "unseen means empty" markers. The controller uses this map directly to compute paths, compute object shapes, and run action previews, while the LLM planner queries it in the form of "measurements with uncertainty + orthographic metric views." The system is not trained for any task; on the 46 tasks of the RoboDojo Agent track, it scores 98.58/100 with GPT-6.3 Astra and 92.36 with Gemini 4 Neon, both higher than the best score on the public leaderboard, 89.80. However, these evaluations were run locally by the authors, and no ablation experiments were conducted.\*\*

</details>

**CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19738_slides.en.pdf?v=7fb300fd60447fe5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19738_slides.pdf?v=b326a8c51c1b9d07>) · [arXiv](<https://arxiv.org/abs/2612.19738>) · [Code](<https://github.com/lzhangbj/CAESR-Bench>) · [HF](<https://huggingface.co/papers/2612.19738>)

<details>
<summary>Summary</summary>

CAESR-Bench uses 60 tasks, four capability categories (reconstruction / simulation / control / diagnosis), and purely numerical metrics that do not rely on human or LLM grading to test whether coding agents can, within 1 hour, turn a target scene into an executable digital replica that "looks like it, responds like it to new inputs, and can also be used for planning, control, and correction." Eleven agents were run a total of 1,320 times; the strongest, GPT 6 Astra, scored only 76/58/66/72 on the four categories respectively, while the weakest scored only 39/15/3/18. It can be said that "code that runs" and "fitting existing observations well" are still far from true "faithful replication."

</details>

### December 18, 2026

**AMoMo: The Future as a Query for World Motion Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29449_slides.en.pdf?v=e08ac7386611b507>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29449_slides.pdf?v=d3c2eca660ef598b>) · [arXiv](<https://arxiv.org/abs/2612.29449>) · [Code](<https://github.com/Inception3D/aMoMo>) · [HF](<https://huggingface.co/papers/2612.29449>)

<details>
<summary>Summary</summary>

\*\*AMoMo uses the pretrained video diffusion model Wan2.2 as a "motion prior querier": it places a pure-noise frame of "future tokens" in the DiT, performs only a single forward pass, reads the future tokens' attention to the current frame along with the current frame's features, then uses a pixel-aligned decoder to predict a heatmap and depth for each waypoint, and finally back-projects these into contact points plus metric 3D trajectories. The whole process does not generate any future frames. Across 7 test sets, the average absolute ADE drops from 24.7 cm for the strongest baseline to 13.8 cm, with 0.35 s per inference.\*\*

</details>

**Benchmarking Embodied Fluid Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29393_slides.en.pdf?v=7770ad6cfe6b18bd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29393_slides.pdf?v=3aaa6e58d808b21f>) · [arXiv](<https://arxiv.org/abs/2612.29393>) · [Code](<https://github.com/apple-aiml-research/ml-flint>) · [HF](<https://huggingface.co/papers/2612.29393>)

<details>
<summary>Summary</summary>

The authors used coding agents to build environments in bulk, then hardened them adversarially and verified them manually, producing \*\*Flint\*\*: 283 first-person 3D physics puzzle environments. Agents are not told the goal; they must explore on their own using vision alone, infer the goal and the mechanism, and then complete the task. In testing, the failure rate of frontier multimodal large models dropped within half a year from 74.4% (Claude Opus 4.8) to 1.9% (Gemini 4 Neon), a reduction of about 39x, and their solve rate has caught up with or even surpassed that of humans (92.9%). However, their cost efficiency is only about half that of humans (highest SCE of 0.51). The progress comes mainly from "understanding and making good use of parts already found", rather than from "being better at finding parts".

</details>

**DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29367_slides.en.pdf?v=83f2ab56f99d9b5c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29367_slides.pdf?v=4c48585580498b83>) · [arXiv](<https://arxiv.org/abs/2612.29367>) · [Code](<https://github.com/eliahuhorwitz/Academic-project-page-template>) · [HF](<https://huggingface.co/papers/2612.29367>)

<details>
<summary>Summary</summary>

The authors first have a world model specifically learn to "cause accidents" (DemonWorld), turning a small number of real accident videos from different distributions into dangerous continuations of nominal PAI driving scenarios. After VLM filtering, these are used to train DangerWorld, whose generation can be controlled via \`safe/dangerous\` labels. They then reconstruct BEV trajectories from the generated videos to build a safety evaluation set and a "counterfactual safe trajectory" training set. After fine-tuning 6 existing end-to-end driving policies with it, both open-loop and closed-loop safety metrics improve markedly, with the single Overlap metric dropping by up to about 80%, while regular driving performance is essentially unaffected.

</details>

**EMCoP: Efficient Multi-Task Cooperative Perception**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29142_slides.en.pdf?v=74f8d91f49bd4fef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29142_slides.pdf?v=823aa2870012eaa1>) · [arXiv](<https://arxiv.org/abs/2612.29142>) · [Code](<https://github.com/UCR-Vision-and-Learning-Group/EMCoP>) · [HF](<https://huggingface.co/papers/2612.29142>)

<details>
<summary>Summary</summary>

EMCoP trains only a single reinforcement learning policy that, using "how good the ego trajectory produced by a frozen planner is" as its criterion, decides in a unified way how much of each of three kinds of features (detection, segmentation, and motion prediction) to send between vehicles, and which groups to send. It further saves bandwidth with a "skip retransmission while the cache is still fresh" rule fitted from offline paired trials. On V2X-Sim, using only 26.61% of the bytes of full broadcast, it retains 92.44% of the ADE improvement that full sharing achieves over single-vehicle perception.

</details>

**PEAR-Go: Learning to Use Robots Efficiently**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29072_slides.en.pdf?v=ca99ecac5472a40a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29072_slides.pdf?v=4e5e4816891291ae>) · [arXiv](<https://arxiv.org/abs/2612.29072>) · [Code](<https://github.com/czg1225/PEAR-Go>) · [HF](<https://huggingface.co/papers/2612.29072>)

<details>
<summary>Summary</summary>

PEAR-Go handles separately the two kinds of waste caused by binary success rewards: it uses demonstration trajectories to cut out verifiable "atomic tasks" so that learning signals appear earlier, and it uses a "per-turn thinking budget" that penalizes only thinking beyond the budget, making rollouts shorter. At inference time, it also discards the history of completed subtasks based on gripper actions. As a result, the cost of RL training for using a reasoning model to directly control a robot drops by more than 80% (33k H100 GPU-hours → 3k B200 GPU-hours), reasoning tokens are reduced by about 80%, and the LIBERO success rate even rises from 73.4% to 76.5%.

</details>

**DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29037_slides.en.pdf?v=e48c6daaf7be908f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.29037_slides.pdf?v=1c95f3a34f98356b>) · [arXiv](<https://arxiv.org/abs/2612.29037>) · [Code](<https://github.com/iPPLab/DirectAct>) · [HF](<https://huggingface.co/papers/2612.29037>)

<details>
<summary>Summary</summary>

\*\*DirectAct does not change the network architecture of the flow-matching action expert in a WAM/VLA. It only zeroes out the action content embedding and switches the supervision target from the "velocity field" to "the demonstrated action chunk itself", which lets the model directly output the entire action chunk in a single forward pass. On RoboTwin, LIBERO, and four real-world Franka tasks, its success rates are on par with ten-step flow matching (e.g., 91.03% vs 91.26% on RoboTwin), while the action expert is sped up 7.74–9.47x and the full policy is sped up 1.19–1.98x.\*\*

</details>

**Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28983_slides.en.pdf?v=390edb9e3bc3f8b1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28983_slides.pdf?v=c2e4b421e551aeea>) · [arXiv](<https://arxiv.org/abs/2612.28983>) · [Code](<https://github.com/Open-X-Humanoid/Pelican-Sim2.0>) · [HF](<https://huggingface.co/papers/2612.28983>)

<details>
<summary>Summary</summary>

Pelican-Sim 2.0 renders chassis paths and arm actions as video aligned with the frames, and uses a three-stream diffusion model, three-stage training, and keyframe memory to simulate navigation, driving, and mobile manipulation in a unified way. It ranks first on the key metrics of all four benchmarks, but it is fine-tuned separately for each benchmark, and its control calibration is relatively weak.

</details>

**PhyState: From RGB to Physics-Grounded 4D Latent World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28870_slides.en.pdf?v=c8bc9b6f10e77e2a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28870_slides.pdf?v=7032bc16a9b436fa>) · [arXiv](<https://arxiv.org/abs/2612.28870>) · [Code](<https://github.com/yuqunw/PhyState>) · [HF](<https://huggingface.co/papers/2612.28870>)

<details>
<summary>Summary</summary>

\*\*PhyState does not predict pixels: it compresses the features of a pretrained visual encoder (DINOv3 fine-tuned for 4D) into a compact 16×16×32 latent state, uses a diffusion/flow-matching Transformer to roll forward in this space, and then uses a D4RT-style query decoder to read out future 3D point trajectories, velocities, and collisions from the rolled-out latents. Through a systematic comparison of five encoders, the paper also finds two things: perceiving well does not mean predicting well, and latent spaces trained with 4D physical supervision (rather than RGB reconstruction) are better.\*\*

</details>

**ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28817_slides.en.pdf?v=d3a2860ced9d4203>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28817_slides.pdf?v=a0a6b2804d376989>) · [arXiv](<https://arxiv.org/abs/2612.28817>) · [Code](<https://github.com/Tulirous/ARC-AGI-3D>) · [HF](<https://huggingface.co/papers/2612.28817>)

<details>
<summary>Summary</summary>

\*\*ARC-AGI-3D brings ARC-AGI-3-style "discovering the rules while interacting" into 12 physics-based everyday 3D scenes: each of the 48 tasks comes with one standard instruction and one abstract instruction, and the tasks are split into two control tracks, high-level and native. On the high-level track, the best agent system (GPT-6 Astra + VISTA) completes only 45.8% of tasks, versus 88.1% for humans on their first attempt; only 4 of 240 unexpected-event (L4) trials succeeded. The native track has so far only shown, via privileged-state replay, that 48/48 tasks are solvable, and there are no evaluation results yet for any autonomous policy.\*\*

</details>

**RoboForcing: Streaming Action-Conditioned World Models across Embodiments**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28590_slides.en.pdf?v=b17da157970034c4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28590_slides.pdf?v=def3a47dcc55d400>) · [arXiv](<https://arxiv.org/abs/2612.28590>) · [Code](<https://github.com/UNIA0735/roboforcing-code>) · [HF](<https://huggingface.co/papers/2612.28590>)

<details>
<summary>Summary</summary>

RoboForcing unifies human and robot actions using 2D keypoint heatmaps plus camera geometry, trains a 30B MoE video model, and through two-step distillation obtains a streaming world model that uses 4 steps per chunk. Its PSNR exceeds that of the 40-step teacher by 0.45 dB, and its hand keypoint error is about 70% lower than Cosmos3's.

</details>

**A^2-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28528_slides.en.pdf?v=46d755ddf0247a4f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28528_slides.pdf?v=57cafe1d913a0c96>) · [arXiv](<https://arxiv.org/abs/2612.28528>) · [Code](<https://github.com/lijin686686/a2-jepa>) · [HF](<https://huggingface.co/papers/2612.28528>)

<details>
<summary>Summary</summary>

A JEPA world model trained only on expert demonstrations learns "what the expert will do next" (continuation), rather than "what would happen with a different action" (consequences). A²-JEPA adds noise to the expert's actions during data collection and records the actually executed actions (action excitation), and during training adds an inverse dynamics head to predict these executed actions (action inference). The two are complementary: with the same amount of data, and without changing the model or the planner at deployment, it raises the average success rate on goals beyond the expert trajectories (shifted goals) across 7 Meta-World tasks from 23.9% to 71.9%.

</details>

**COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27404_slides.en.pdf?v=8eb3dec8e6b0cabf>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27404_slides.pdf?v=4c22bc67ca267cc7>) · [arXiv](<https://arxiv.org/abs/2612.27404>) · [Code](<https://github.com/worv-ai/COOK-E>) · [HF](<https://huggingface.co/papers/2612.27404>)

<details>
<summary>Summary</summary>

\*\*COOK-E is a human-robot collaboration benchmark containing 5 long-horizon kitchen tasks. It comes with an adaptive simulated human partner driven by a "VLM + rule-based state engine", and it evaluates three capabilities at once (manipulation, planning, and communication) under conditions that account for inference latency. The evaluation results: frontier embodied agents such as GPT-6 Astra, Gemini 4 Argon, and Claude Opus 5.5/Fable 5.2, as well as VLAs such as π0.5 and MolmoAct 2, all made the "human + robot" team slower and more tired than the human working alone, both in simulation and on real robots. The cause is three kinds of problems compounding: imprecise manipulation, insufficient planning, and overly slow inference. The robot's arm gets in the human's way, and it also makes mistakes that the human has to clean up.\*\*

</details>

**Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.26425_slides.en.pdf?v=c282cc2b9f0676f8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.26425_slides.pdf?v=29665a88a6d92dd2>) · [arXiv](<https://arxiv.org/abs/2612.26425>) · [Code](<https://github.com/robbyant-research/TwinTrial>) · [HF](<https://huggingface.co/papers/2612.26425>)

<details>
<summary>Summary</summary>

The authors designed the TwinTrial protocol: each world-model-imagined rollout is paired with a real trial, starting from the same initial frame and scored by the same judge calibrated on real videos. They found that although action-conditioned world models can rank policies correctly (τ=1), about half of the individual verdicts are wrong, and almost all of these are "clean false failures": the real robot succeeded, but the task was not completed in the generated video. This is exactly the opposite of the previous claim that "world models are overly optimistic". Single-rollout trust signals also fail to catch these errors.

</details>

**SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.26210_slides.en.pdf?v=11f1749108e3b93c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.26210_slides.pdf?v=673fba592e22a835>) · [arXiv](<https://arxiv.org/abs/2612.26210>) · [Code](<https://github.com/Visionary-Laboratory/SceneCompiler>) · [HF](<https://huggingface.co/papers/2612.26210>)

<details>
<summary>Summary</summary>

\*\*SceneCompiler no longer feeds an entire long video to the VLM. Based on the question, it selects a small number of keyframes and "compiles", only for the objects the question involves, a 3D scene made of simple geometric primitives that can be executed in Blender. It then renders a single image from the viewpoint that best shows the relationships among the targets and hands it to the VLM to answer. On the long-video subsets of ReVSI and MMSI-Video-Bench, it is more accurate than direct video QA across all three backbones (GPT, Gemini, and Qwen), with a weighted token cost of only about 1/4 to 2/3 of the highest-scoring direct QA setting. Its accuracy is on par with the strongest agent method, SpatialClaw, while using only about 1/25 of that method's tokens.\*\*

</details>

**ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.24235_slides.en.pdf?v=1ee5b21d3057e572>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.24235_slides.pdf?v=9a35d19ea806923e>) · [arXiv](<https://arxiv.org/abs/2612.24235>) · [Code](<https://github.com/Wrioste/ARISE>) · [HF](<https://huggingface.co/papers/2612.24235>)

<details>
<summary>Summary</summary>

\*\*ARISE adds a VLM "rehearser" between a frozen VLA/WAM policy and the robot controller: before each action chunk is executed, it checks item by item against a "stage-structured skill tree" that self-evolves offline from rollout logs, combines this with 3D point queries to judge whether this TCP trajectory will lead to failure, and then decides whether to execute as usual or modify the trajectory. Without training any model, π0.5 improves from 76.8% to 94.2% on RoboTwin 2.0 Hard, and InternW0-Δ improves from 24.0% to 58.1% on RoboDojo; the same skill tree can also transfer zero-shot to other policies and to a real dual-arm Franka.\*\*

</details>

**Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.23820_slides.en.pdf?v=6e57f94687370018>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.23820_slides.pdf?v=cccae18ee42a34ad>) · [arXiv](<https://arxiv.org/abs/2612.23820>) · [Code](<https://github.com/xjh19971/RotSTHN>) · [HF](<https://huggingface.co/papers/2612.23820>)

<details>
<summary>Summary</summary>

This paper proposes RotSTHN, a rotation-aware thermal-to-satellite-image homography estimator. It is trained only within a ±45° range; at inference time, it rotates the satellite image to 4 candidate headings, takes the match with the lowest uncertainty, and passes it through a three-layer check of "uncertainty gate + χ² innovation gate + reacquisition" before feeding it into a Kalman filter. In this way, for GNSS-free, day-and-night thermal localization of UAVs, it can tolerate heading errors of ±180° (arbitrary), never losing track in closed-loop replay; at ±180°, its average state error is 51–93% lower than the best existing method.

</details>

**ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.21677_slides.en.pdf?v=76a387308cdf31a7>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.21677_slides.pdf?v=dc670a7e51a5a158>) · [arXiv](<https://arxiv.org/abs/2612.21677>) · [Code](<https://github.com/Lydia-yang/ActAlign>) · [HF](<https://huggingface.co/papers/2612.21677>)

<details>
<summary>Summary</summary>

ActAlign adds an auxiliary branch used only during training: the VLM's CLS representation is linearly projected and fed into an action decoder \*\*shared\*\* with the diffusion action head, which regresses to reconstruct the ground-truth action trajectory. Without requiring any extra annotations, this pushes the VLM's originally "object-centric" representation toward a representation that "can distinguish actions". On LIBERO-Plus, the average OOD success rate rises from 74.1 to 78.4. The gains are most pronounced for action-related distribution shifts such as the robot's initial state and camera viewpoint. There is no additional overhead at inference time.

</details>

**Rethinking Exploration in Online RL with Diffusion-Based Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17766_slides.en.pdf?v=4924341c8fe6f726>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17766_slides.pdf?v=a8a4b5ccc8ecfba5>) · [arXiv](<https://arxiv.org/abs/2612.17766>) · [Code](<https://github.com/zeeshank95/PACE-GRPO>) · [HF](<https://huggingface.co/papers/2612.17766>)

<details>
<summary>Summary</summary>

PACE-GRPO argues that the bottleneck in RL for diffusion robot policies is exploration: denoising is kept deterministic, and a persistent offset is added to the output actions only within short windows. Combined with GRPO updates, it significantly outperforms existing RL methods on three simulation benchmarks and on real robots.

</details>

**Dataset as Policy: Generalizing Dexterity through Agentic Composition**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14378_slides.en.pdf?v=4207e7bd0b94aca9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14378_slides.pdf?v=3e98bdd72db6c0f3>) · [arXiv](<https://arxiv.org/abs/2612.14378>) · Code · [HF](<https://huggingface.co/papers/2612.14378>)

<details>
<summary>Summary</summary>

\*\*DaP splits a 300-hour dexterous-hand teleoperation dataset by "contact changes" into about 210,000 reusable "contact segments" (grasp / manipulate / release), linked into a graph connected by the hand's object-holding state. It then has a coding agent (Claude Opus 5.5) plan paths on the graph, adapt segments to new objects using stereo vision and fingertip tactile sensing, and write on its own the actions that are not in the data. In this way, without training a policy or collecting new demonstrations, it completes tasks on a real robot with unseen objects, unseen lighting, and new long-horizon tasks, with an 80% success rate (versus 18% for code-as-policy without segments and 0% for π0.5 fine-tuned on the same data). Its successful executions can in turn serve as training data to teach a VLA new tasks.\*\*

</details>

**Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06836_slides.en.pdf?v=350068b91de41666>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06836_slides.pdf?v=7199dddb84d0b508>) · [arXiv](<https://arxiv.org/abs/2612.06836>) · [Code](<https://github.com/xieshuaiyang02/Phi-WAM>) · [HF](<https://huggingface.co/papers/2612.06836>)

<details>
<summary>Summary</summary>

Φ-WAM builds on UniVLA by adding a latent-space world model that "predicts only control-relevant changes": the VLM first predicts 4 discrete control-relevant transition tokens, from which a frozen forward dynamics model infers the future representation at the end of the action chunk in DINO feature space; then a residual gate, supervised by "student/teacher prediction consistency", merges this prediction into the current observation features according to its reliability. It achieves an average of 98.5% on LIBERO, 55.0% zero-shot on LIBERO-Plus Long (15.1 points higher than UniVLA), and an average of 75.6% on real robots (20 points higher than the strongest baseline, VLA-JEPA).

</details>

### December 15, 2026

**Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22942_slides.en.pdf?v=2dafd066d9479c9e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22942_slides.pdf?v=239b1467bead4611>) · [arXiv](<https://arxiv.org/abs/2612.22942>) · [Code](<https://github.com/cvlab-kaist/TAM>) · [HF](<https://huggingface.co/papers/2612.22942>)

<details>
<summary>Summary</summary>

\*\*TAM turns a pretrained 3D point tracker based on a video diffusion Transformer (TrackCraft3R) into a "predictor": given only a single RGB-D frame and an instruction, it predicts, in a single forward pass, dense 3D motion latents "anchored to the initial scene", then reads out these latents at task-relevant points and decodes them into a full sequence of robot poses and gripper commands. Trained on only 40,000 synthetic samples, it transfers zero-shot to a real robot (occlusion, distractors, pouring), and with 10 demonstrations it learns new tasks and adapts to new layouts on which all baselines fail.\*\*

</details>

**Direct Text-Driven Humanoid Control as Motion Diffusion**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22772_slides.en.pdf?v=7c8bbb8b41276f74>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22772_slides.pdf?v=6cc68d77e5c4206d>) · [arXiv](<https://arxiv.org/abs/2612.22772>) · [Code](<https://github.com/neu-3dvi/DIRECT>) · [HF](<https://huggingface.co/papers/2612.22772>)

<details>
<summary>Summary</summary>

DIRECT combines a "denoising Transformer + closed-loop proprioceptive action head + differentiable world model" into an x0-prediction motion diffusion denoiser, so that a text-driven humanoid controller is trained directly in \*\*motion space\*\* (rather than action space). This requires neither a separate tracking policy nor teacher action demonstrations. It further uses frozen TMR representations for perception/alignment supervision and Motion RDM for teacher-free one-step generation post-training. In the end, using only about 1/1200 of the compute on a single GPU, it surpasses the two-stage KIMODO+SONIC approach and the action-space UniPhys approach on BONES-SEED, can be deployed zero-shot on a real Unitree G1, and the same set of weights can also be used directly for motion tracking.

</details>

**ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22746_slides.en.pdf?v=bd3bc3e94cccf8d4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22746_slides.pdf?v=0aa2ebc8d65a74a6>) · [arXiv](<https://arxiv.org/abs/2612.22746>) · [Code](<https://github.com/AFARI-Research/ReWAM>) · [HF](<https://huggingface.co/papers/2612.22746>)

<details>
<summary>Summary</summary>

ReWAM compares 9 world representations under a unified architecture and finds that self-supervised foundation features are the most beneficial for action recovery, world consistency, and planning; its "execute first, then imagine" approach uses world supervision only during training and outputs only actions at inference, achieving 91.6 PDMS on NAVSIM at 59 milliseconds.

</details>

**ScaleMore: Scaling Object Motion Representations for Robotic Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22658_slides.en.pdf?v=9efed97ee0be4bff>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.22658_slides.pdf?v=dc9f7bfe2b26d69c>) · [arXiv](<https://arxiv.org/abs/2612.22658>) · Code · [HF](<https://huggingface.co/papers/2612.22658>)

<details>
<summary>Summary</summary>

Instead of having a world action model generate pixels, ScaleMore learns an "object-centric" motion latent code, centered on the manipulated object, in the spatiotemporal feature space of a 3D foundation model. It uses this to pretrain a motion expert on 549,000 human/robot/simulation videos that require no action annotations, and the pretraining loss decreases log-linearly with compute and model scale. The motion expert is then connected to pi0.5 via bidirectional attention for joint post-training. The results are SOTA or near-SOTA on RoboTwin 2.0, LIBERO(-Plus/PRO), RoboCasa24, and real-robot tasks, with especially pronounced gains in out-of-domain generalization.

</details>

**AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.21728_slides.en.pdf?v=492a86802987e84d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.21728_slides.pdf?v=179f4dda1e31bdce>) · [arXiv](<https://arxiv.org/abs/2612.21728>) · Code · [HF](<https://huggingface.co/papers/2612.21728>)

<details>
<summary>Summary</summary>

\*\*When training a world action model (WAM), AuxGeoWAM attaches an additional Geometry DiT that reads the video features and denoises XYZ point maps for the current frame and future frames. The attention is one-directional: the geometry branch can read the video, but the video and actions cannot read the geometry. As a result, the geometry loss shapes the backbone's visual features only through gradients, and at inference time the entire branch is removed, so deployment requires neither depth nor any change to the original inference pipeline. Experimental results: 99.25% on LIBERO, 93.17% on RoboTwin 2.0, 6.35 points higher than Fast-WAM-Joint on LIBERO-Plus, and a 75% success rate on four real-robot pick-and-place tasks, 22.5 points higher than the strongest baseline.\*\*

</details>

**Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20272_slides.en.pdf?v=5ab093e06a280953>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20272_slides.pdf?v=abc4ce6b00e29e47>) · [arXiv](<https://arxiv.org/abs/2612.20272>) · [Code](<https://github.com/DanHrmti/TeLAWM>) · [HF](<https://huggingface.co/papers/2612.20272>)

<details>
<summary>Summary</summary>

The authors train a latent action world model that "spans K steps" (Te-LAWM): using a beta-VAE objective, it simultaneously learns temporally abstract latent actions, multi-step forward dynamics, and a state-conditioned latent action prior (i.e., a policy). At the high level, the model autoregressively imagines subgoals several steps away and hands them to a shared IQL low-level policy for execution. On OGBench offline goal-conditioned RL, it overall matches or exceeds the baselines, with the largest advantage on long-horizon maze tasks that require "stitching" across trajectories (pointmaze-large-stitch 84% vs. 35% for the second best).

</details>

**Self-Shot In-Context Learning for Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20074_slides.en.pdf?v=b0b29b942b4f5c3e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.20074_slides.pdf?v=fbc6fa67aa0f4d81>) · [arXiv](<https://arxiv.org/abs/2612.20074>) · [Code](<https://github.com/ai-nuts/self-shot-code>) · [HF](<https://huggingface.co/papers/2612.20074>)

<details>
<summary>Summary</summary>

\*\*Self-Shot lets "robot-use agents", in which a general-purpose large model directly outputs low-level actions, take their own past episodes during deployment (including failed ones), slice them by gripper interactions, have the same model judge from before/after images which steps succeeded, and assemble them into a "self-demonstration" placed in context, which is subsequently replaced or invalidated based on later performance. The whole process requires no expert demonstrations, no environment rewards/success signals, and no weight updates: across all 42 RoboDojo tasks it raises zero-shot RoboICL from 40.9 to 53.8, and on tasks that have expert demonstrations it already approaches the one-shot level.\*\*

</details>

**Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19892_slides.en.pdf?v=224afc3fab9a7949>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19892_slides.pdf?v=4c9f32808c1db9ae>) · [arXiv](<https://arxiv.org/abs/2612.19892>) · [Code](<https://github.com/RenMing-Huang/EgoMINT>) · [HF](<https://huggingface.co/papers/2612.19892>)

<details>
<summary>Summary</summary>

Ego-MINT uses a coarse-to-fine, multi-scale behavior token vocabulary "shared between video and action" to unify about 11,000 hours of robot trajectories, human videos with estimated hand poses, and unlabeled egocentric videos: the VLA first autoregressively predicts behavior-intent tokens, and then a flow-matching action expert grounds the tokens into continuous robot actions. It outperforms pi0.5 and GR00T on LIBERO / RoboTwin / RoboCasa365; on real robots, human videos can partially replace robot demonstrations.

</details>

**ArcheOne-3D: Grounding Any 3D Object in the Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19038_slides.en.pdf?v=84776733c1ff1369>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19038_slides.pdf?v=e367c75079c92dad>) · [arXiv](<https://arxiv.org/abs/2612.19038>) · [Code](<https://github.com/ArcheOne-AI/ArcheOne-3D>) · [HF](<https://huggingface.co/papers/2612.19038>)

<details>
<summary>Summary</summary>

The authors first build a monocular 3D grounding dataset with 858K images and 8.50M instructions, then perform full-parameter fine-tuning on Qwen3.5-4B to obtain ArcheOne-3D: it takes an image and a natural-language instruction (a depth map is optional) and, \*\*without any intermediate 2D step, directly outputs the metric 3D box of the referred object in the camera coordinate frame as text JSON\*\*. Across 7 categories of instruction tasks, it outperforms specialized 3D detectors and spatially aware MLLMs; using it to initialize a VLA raises the RoboTwin2.0 success rate by 4.2 percentage points.

</details>

**LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18693_slides.en.pdf?v=ae19bf09a962da1e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18693_slides.pdf?v=747b90ce363dd8d7>) · [arXiv](<https://arxiv.org/abs/2612.18693>) · [Code](<https://github.com/YoungbeomYoo/LiveSpace>) · [HF](<https://huggingface.co/papers/2612.18693>)

<details>
<summary>Summary</summary>

\*\*LiveSpace does not train any model. As the video streams in, it uses off-the-shelf depth/pose estimation, detection, captioning, and embedding models to update, every second, a spatial memory consisting of "persistent 3D objects + camera trajectory + temporal index". When a question is asked, it follows a three-step "plan -&gt; retrieve -&gt; answer" process, selecting and reading out only the temporal segments and spatial memory needed for that question, and hands them to a frozen Qwen3.5-9B. Within a 12k-token input limit, it is 5.5 points higher than 32-frame uniform sampling on UCS-Bench (41.3 -&gt; 46.8) and 7.9 points higher on OVO-S-Bench (46.00 -&gt; 53.88), producing an answer in about 1 second on average.\*\*

</details>

**CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18192_slides.en.pdf?v=d90fe4670c3b182b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18192_slides.pdf?v=132a63bc236bce05>) · [arXiv](<https://arxiv.org/abs/2612.18192>) · [Code](<https://github.com/PKU-VaLuE-Lab/CoGrow>) · [HF](<https://huggingface.co/papers/2612.18192>)

<details>
<summary>Summary</summary>

\*\*CoGrow places a "VLM-written skill tree (planner)" and an "RL-trained low-level policy (controller)" in the same closed loop so that they evolve together. Concretely: it first identifies the bottleneck skill that is blocking the whole task, then trains that skill's controller in a targeted way with PPO, starting from the skill's real entry states; if training stalls and failures persist, it has the VLM decompose the skill into sequential sub-skills (SeqAnd) or conditional branches (Xor). In this way, skill granularity automatically adjusts to the controller's capability. The paper reports improvements of 9.3%, 76.9%, and 21.4% over the strongest baseline on Minecraft, Craftax, and RoboCasa, respectively.\*\*

</details>

**PhysHow: Grounding Procedural Knowledge into Physical Experience**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17324_slides.en.pdf?v=e611d39b03d303f8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17324_slides.pdf?v=0cc3123cc467ca6c>) · [arXiv](<https://arxiv.org/abs/2612.17324>) · [Code](<https://github.com/PhysHow/PhysHow>) · [HF](<https://huggingface.co/papers/2612.17324>)

<details>
<summary>Summary</summary>

\*\*PhysHow has coding agents "compile" textual how-to guides such as those from wikiHow into MuJoCo simulation environments (scene distributions, goal predicates, safety constraints, physical transition rules, and closed-loop expert policies), and then automatically validates them with a "physical fail-to-pass" check: the goal must not be satisfied when the robot does not move, and the expert must succeed in every sampled scene. With this pipeline, the authors produced 500 verifiable environments (PhysHow-Studio) without manual inspection, with a physical validity rate above 90%; the experience and expert demonstrations gathered in these environments improve agent policies' performance on unseen tasks and on real robots, and also improve VLA policies.\*\*

</details>

**How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06975_slides.en.pdf?v=0e1c2ee089df8723>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06975_slides.pdf?v=fd9053cc64c80049>) · [arXiv](<https://arxiv.org/abs/2612.06975>) · Code · [HF](<https://huggingface.co/papers/2612.06975>)

<details>
<summary>Summary</summary>

When compressing the visual KV cache of VLN agents, "which entries to delete" and "at what bit precision to store the remaining ones" should be decided by different signals: deleting an entry may be very costly, while storing it at low precision may be almost lossless. Based on this, the authors propose the training-free OpKV: attention determines which entries to keep, and the attention-output reconstruction error determines the precision. Across three VLN frameworks and two benchmarks, at a nominal visual KV compression of about 18x, success rates remain at 95.67%-101.97% of the native ones.

</details>

### December 14, 2026

**Action-Conditioned Video World Model as a Generalist Robotic Data Platform**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18985_slides.en.pdf?v=706b9053ee230ee8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18985_slides.pdf?v=1e7feb65abe9f4c2>) · [arXiv](<https://arxiv.org/abs/2612.18985>) · [Code](<https://github.com/WayneJin0918/Echo-RoboWorld>) · [HF](<https://huggingface.co/papers/2612.18985>)

<details>
<summary>Summary</summary>

Echo-RoboWorld fine-tunes the MiniMax H3 video generation model to the robot's head-camera viewpoint, taking as input the dual-arm end-effector (EEF) targets projected into the image. Based on the known actions in real or simulated demonstrations, it regenerates a head-camera video, then packages it together with the original commanded actions into a traceable "H-pack" that is not labeled with task success or failure. The paper uses these data for two purposes: first, world-action pretraining, where after enlarging the data pool the held-out action loss decreases monotonically (0.0256→0.0078); second, RoboTwin policy fine-tuning, where replacing 20% of the head-view data yields clean Elo +52. This suggests that a single world model can supply data for both pretraining and fine-tuning, but the current evidence consists only of proxy metrics plus small-scale, single-seed pilots.

</details>

**Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18627_slides.en.pdf?v=5309ef0859b985af>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18627_slides.pdf?v=91c28c95f09ae192>) · [arXiv](<https://arxiv.org/abs/2612.18627>) · [Code](<https://github.com/RLinf/RPent>) · [HF](<https://huggingface.co/papers/2612.18627>)

<details>
<summary>Summary</summary>

The authors first used GPT-6 Astra to survey "through what interface a VLM controls a robot," finding that an interface that is too weak introduces bias, while one that is too elaborate amplifies variance when training on small data; from this they settled on a "minimal-complete interface" with only 5 primitives. On this interface, using only about 6.6k simulated closed-loop trajectories and no CoT, they performed LoRA SFT on the open-source Qwen3.8-27B, paired with their in-house inference/cloud-edge system RUAInfer. The resulting Lento averages 52.44% across 10 simulation splits (GPT-6 Astra: 54.40%), transfers zero-shot to 3 real robots, and, with network overhead removed, achieves a single-step end-to-end latency of 0.89 s, more than 10x faster than Astra.

</details>

**Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18396_slides.en.pdf?v=08fa929d61063a49>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18396_slides.pdf?v=46f763bf95a815db>) · [arXiv](<https://arxiv.org/abs/2612.18396>) · [Code](<https://github.com/shengyin1224/sigma0-humanoid>) · [HF](<https://huggingface.co/papers/2612.18396>)

<details>
<summary>Summary</summary>

\*\*Σ-0 no longer uses "commands issued by the controller" or "poses from the capture hardware" as action labels; instead, it uniformly uses the "actually achieved geometry" in demonstrations (head, pelvis, and both wrist poses + 10 fingertip positions) as labels. Combined with scene-space fingertip supervision, weighting of the grasp/release phases, and continuous chunk execution that advances according to actual progress, this allows teleoperation from different controllers, human wearable capture, and public datasets to be mixed for training, with execution handed to a fixed whole-body controller. On Unitree G1, OOD success rate improves from 8.3% to 61.7%; trained only on public data and deployed zero-shot, it achieves success rates of 65–100% across 5 tasks.\*\*

</details>

**Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18043_slides.en.pdf?v=29e32cef6ac57a79>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18043_slides.pdf?v=b61c8fa63bcd4e0f>) · [arXiv](<https://arxiv.org/abs/2612.18043>) · Code · [HF](<https://huggingface.co/papers/2612.18043>)

<details>
<summary>Summary</summary>

RePract freezes a nominal assembly program and uses a laser profiler to measure contact failures in real deployment that "look assembled but are actually skewed/not fully seated." Based on these, it selects simulation models that can reproduce these failure categories, generates recovery practice states, and has multiple coding agents rewrite the recovery program; it then updates the practice generator itself according to "what was learned in simulation" and "how much the real failure rate dropped," forming a two-level self-improvement loop of "practice to recover, learn to practice." Ultimately, the sim-to-sim success rate across six precision assembly tasks reaches 71.7% (strongest baseline: 52.3%), and on the real robot, after one round of practice, two tasks reach 8/10 and 10/10, respectively.

</details>

**Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17541_slides.en.pdf?v=aede9c40b3b4db55>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17541_slides.pdf?v=b2f9a65c88895060>) · [arXiv](<https://arxiv.org/abs/2612.17541>) · [Code](<https://github.com/worv-ai/collaparte>) · [HF](<https://huggingface.co/papers/2612.17541>)

<details>
<summary>Summary</summary>

CollaParte changes only the timing of the partner arm and finds that imitation policies such as π0.5 know what to do but not when to do it: under long pauses, success rate falls from 46% to 10%. The authors attribute this to action leakage caused by action chunking and propose three Fermata remedies, which raise success rate to 27–34%, and on the real robot from 22% to 50%.

</details>

**Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17323_slides.en.pdf?v=ec8a271d109955e3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17323_slides.pdf?v=46903ba1a1605bb8>) · [arXiv](<https://arxiv.org/abs/2612.17323>) · Code · [HF](<https://huggingface.co/papers/2612.17323>)

<details>
<summary>Summary</summary>

The paper splits video spatial question answering into two steps: first, a VLM identifies the objects involved in the question and outputs oriented 3D boxes in each frame's camera coordinate frame, and these boxes are then aligned and fused into a single coordinate frame using camera poses estimated by VGGT; next, the VLM reads these boxes and computes the answer step by step following rule-generated computation steps (CoT). Based on Qwen3.5-9B and using only about 24,000 SFT samples, the authors achieve 67.4 on the debiased ReVSI benchmark, 6.5 points higher than a strong baseline (Gemini 3 Pro, 60.9) and 13.1 points higher than a same-backbone baseline fine-tuned only on final answers. Its scores on VSI-Bench and ReVSI are nearly identical (delta = +0.6), whereas many spatially specialized models drop 10-22 points on ReVSI.

</details>

**From My Robot to Yours: Turning Local Experience into Transferable Robot Skills**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17072_slides.en.pdf?v=45bcfaa7a4af72d2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17072_slides.pdf?v=36d4c077ea029f75>) · [arXiv](<https://arxiv.org/abs/2612.17072>) · Code · [HF](<https://huggingface.co/papers/2612.17072>)

<details>
<summary>Summary</summary>

\*\*OpenSauce lets coding agents distill the experience accumulated while getting a task working on one robot into platform-agnostic "task skills" (like recipes). A coding agent in another lab then uses an "environment MCP" that describes its local platform (like a kitchen) to rewrite the skill into a program that runs directly on its own robot. The entire process collects no demonstration data and trains no models. Across three types of transfer (sim-to-sim, sim-to-real, and real-to-real), test success rates rise from about 30–41% to 89–94%, and adaptation time drops by 33–47%. On cross-platform transfer, at an API cost of $0.88 it beats π0.5 / FastWAM, which required about $192 of GPU training.\*\*

</details>

**DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15199_slides.en.pdf?v=83acbf8ce8c6a04b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15199_slides.pdf?v=e9cbcb4c1618530b>) · [arXiv](<https://arxiv.org/abs/2612.15199>) · Code · [HF](<https://huggingface.co/papers/2612.15199>)

<details>
<summary>Summary</summary>

\*\*DejaWorld lets action-conditioned video world models stop hard-coding "what a given numerical action looks like in the image" into their parameters. Instead, using a selector learned from the generator's own denoising loss, it retrieves relevant video–action clips from a continually growing "experience bank" as context, and then interprets actions based on them. This allows a single model to be trained jointly on heterogeneous robot data and to adapt to unseen settings without updating parameters or recording calibration sequences. More experience yields more accurate predictions (average PSNR across three datasets rises from 26.48 to 27.79 dB), and it can also raise the success rate of GPT-style VLM policies on LIBERO from 43% to 51%.\*\*

</details>

**Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13193_slides.en.pdf?v=f9f82f05e7f77a45>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13193_slides.pdf?v=a10a72d410b0f3ab>) · [arXiv](<https://arxiv.org/abs/2612.13193>) · [Code](<https://github.com/robota-ai/robota>) · [HF](<https://huggingface.co/papers/2612.13193>)

<details>
<summary>Summary</summary>

Robota-RSI freezes model weights and has coding agents evolve the robot harness based on execution feedback. Through three stages (pre-training, consolidation, and post-training), it raises Opus 5.5's success rate on RoboDojo from 9.1% to 49.4%, reduces execution cost, and transfers directly to other models and platforms.

</details>

**SuperArt: Articulated Object Decomposition with Consistent Superquadrics**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10413_slides.en.pdf?v=88290ddb61156fee>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10413_slides.pdf?v=df73eda8b9d607cb>) · [arXiv](<https://arxiv.org/abs/2612.10413>) · Code · [HF](<https://huggingface.co/papers/2612.10413>)

<details>
<summary>Summary</summary>

SuperArt takes as input unordered point clouds of the same articulated object in several joint states and, using a feedforward network plus about 2 seconds of test-time optimization, predicts in a single pass a superquadric decomposition shared across all states, a motion grouping indicating "which superquadrics move together," and screw joint parameters for each group. On PartNet-Mobility, its cross-state reconstruction consistency and joint estimation are clearly better than those of per-state decomposition methods and non-primitive articulation estimation methods.

</details>

**JEV-WAM: In-Context Learning from Human Ego Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09104_slides.en.pdf?v=3cb1c19b5499b7c5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09104_slides.pdf?v=8a05df3b7b3641ef>) · [arXiv](<https://arxiv.org/abs/2612.09104>) · [Code](<https://github.com/primorLee/JEV-WAM>) · [HF](<https://huggingface.co/papers/2612.09104>)

<details>
<summary>Summary</summary>

JEV-WAM encodes both human hands and robot end effectors as the same kind of "virtual parallel gripper" pose/opening sequence (EGO), thereby bridging embodiment differences in action space rather than pixel space. At the semantic level, an EGO-aligned VLM (JEV) selects, in closed loop, "which segment to imitate next"; at the physical level, a world action model (WAM) first predicts future frames and then decodes actions. Trained only on robot trajectory pairs, the whole system can zero-shot follow an uncalibrated bare-hand video to complete tasks: it retains a 90% success rate on a real robot, and on RoboTwin 2.0 it is 15-16 percentage points higher than the strongest demonstration-conditioned baseline.

</details>

**Not Where You Think: Which Steps Matter to Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03212_slides.en.pdf?v=1ef8afedaa84afc7>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03212_slides.pdf?v=d2649158f3ea005f>) · [arXiv](<https://arxiv.org/abs/2612.03212>) · [Code](<https://github.com/FlowerNeverFade/Not-Where-You-Think>) · [HF](<https://huggingface.co/papers/2612.03212>)

<details>
<summary>Summary</summary>

For closed-loop VLAs and world action models (WAMs), the most critical step is not the moment of grasp contact but the approach phase about 0.5–1 seconds before contact: pushing the hand laterally by about 4 cm at this point drops success rate by 34.1 pp, whereas pushing at the moment of grasp drops it by only 13.6 pp. There are two reasons: first, closed-loop correction is slow, recovering at most about 3.9% of the offset per step; second, the gripper "closes once it looks close enough" rather than waiting for the hand to be aligned. Thus, how costly an error is depends on how much deviation remains when the gripper closes, not on which "contact event" it falls on.

</details>

### December 11, 2026

**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.en.pdf?v=223e9a4593a5994a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.pdf?v=a38745f46eecfdd9>) · [arXiv](<https://arxiv.org/abs/2612.17172>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2612.17172>)

<details>
<summary>Summary</summary>

\*\*PyRUA-Coder 1.0 no longer has the model write thousands of tokens of chain-of-thought before each action; instead, it directly writes Python code as the action, with only line-by-line "residual context comments" (RCR) embedded in the code. As a result, an open-source 27B model trained only in simulation (Qwen3.8-27B, SFT distillation + binary-reward GRPO) outperforms PEAR, a reasoning-based EEF agent of the same size, on all 5 simulation benchmarks, using 18-45x fewer tokens at about 1 second per turn (single RTX 4090 GPU); it reaches 57.1% on the unseen RoboTwin 2.0 (3.8 times the strongest VLA/WAM), and can zero-shot control an unseen real dual-arm Franka in real time.\*\*

</details>

**Real-Time VLAs with World Model Foresight**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17132_slides.en.pdf?v=954c1c3691997631>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17132_slides.pdf?v=8d1d154aed04d0c7>) · [arXiv](<https://arxiv.org/abs/2612.17132>) · [Code](<https://github.com/ky-ji/WM4VLA>) · [HF](<https://huggingface.co/papers/2612.17132>)

<details>
<summary>Summary</summary>

An asynchronously executed VLA uses the stale frame from "when inference starts" to plan actions for "when execution starts". WM4VLA places a world model in series before the VLA: given the current frame and the action prefix already committed for execution, it directly predicts the RGB frame at the moment the action chunk begins executing, and the VLA then plans based on this predicted image. The world model starts from Cosmos-Predict2.5-2B and is brought down, via a combination of acceleration techniques, to 31.3 ms per call on an RTX 4090 (originally 4.18 s). On Kinetix, Meta-World MT50, and a real-robot conveyor-belt ball-grasping task, it withstands latency better than real-time asynchronous methods such as RTC, VLASH, and REMAC.

</details>

**MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.16918_slides.en.pdf?v=c444e34890d16be4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.16918_slides.pdf?v=17e2d2e953f11040>) · [arXiv](<https://arxiv.org/abs/2612.16918>) · [Code](<https://github.com/Weiyu0726/MiDiVLA>) · [HF](<https://huggingface.co/papers/2612.16918>)

<details>
<summary>Summary</summary>

MiDiVLA uses multi-scale residual quantization to build a hierarchy for "video latent actions": a "degradation constraint" compresses action information into the coarsest first scale (9 tokens), and a "temporal composition" constraint then turns it into additive, reusable dynamics, while fine-grained appearance details are left to the finer scales; only the first-scale tokens are used as pseudo-labels for VLA pretraining. With pretraining on EgoDex, the average success rate on SimplerEnv rises from 52.1% (LAPA) to 64.6%, and on a real Franka robot from 38.7% to 61.7%.

</details>

**Flow Model Post-Training as Representation Distribution Matching**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.16508_slides.en.pdf?v=cf7f1f9d4106f59d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.16508_slides.pdf?v=c32fb6fa87f937ab>) · [arXiv](<https://arxiv.org/abs/2612.16508>) · [Code](<https://github.com/vita-epfl/FlowRDM>) · [HF](<https://huggingface.co/papers/2612.16508>)

<details>
<summary>Summary</summary>

\*\*FlowRDM treats reward post-training of flow models as "representation distribution matching": a group of samples sharing the same prompt or the same state is reweighted by reward to obtain a target distribution; in a fixed feature space, the gradient of the MMD witness function is used to compute, for each sample, a displacement direction that "moves toward nearby high-reward samples and away from nearby low-reward samples," and this direction is then written into the regression target of the velocity field. The whole process requires neither a differentiable reward nor the sampler's likelihood. The same framework matches or exceeds DiffusionART, DiffusionNFT, Flow-GRPO, FPO++, and PPO on text-to-image, text-to-video, world models, closed-loop autonomous driving, robotic manipulation, and humanoid motion tracking.\*\*

</details>

**FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15683_slides.en.pdf?v=be5a704b575d47db>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15683_slides.pdf?v=b8ece97ce1e89ac4>) · [arXiv](<https://arxiv.org/abs/2612.15683>) · Code · [HF](<https://huggingface.co/papers/2612.15683>)

<details>
<summary>Summary</summary>

Using only 4 synchronized stereo cameras, with no markers and no worn sensors, FORM-HOI fuses per-view predictions from vision foundation models such as FoundationStereo, SAM3D-Body, and FoundationPose into whole-body motion and metric-scale 6-DoF object trajectories, annotating almost fully automatically a 4D human-object interaction dataset of 43.6 hours, 50 subjects, and 96 objects. Annotation accuracy reaches the centimeter level, and the interactions are also transferred to a Unitree G1 humanoid robot and successfully run in physics simulation. Training with it improves HOI reconstruction, motion prediction, and humanoid robot policy learning.

</details>

**Steer-S1: Scaling World-Action Models via Steerability Pretraining**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15277_slides.en.pdf?v=d82e976496b56430>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15277_slides.pdf?v=1575c7a86bb66d7a>) · [arXiv](<https://arxiv.org/abs/2612.15277>) · [Code](<https://github.com/hanyangyu1021/Steer-S1>) · [HF](<https://huggingface.co/papers/2612.15277>)

<details>
<summary>Summary</summary>

\*\*Steer-S1 performs "steerability pretraining" on the 6,500-hour SteerData, enabling a world-action model (WAM) both to carry out tasks on its own and to understand instructions given by a VLM in the form of "subtask text + target box + 2D trajectory." The VLM is responsible for "what to do, on which object, and roughly how to move," while Steer-S1 handles fine-grained execution. As a result, it outperforms pure VLAs/WAMs on RoboTwin, RoboDojo, and real robots, and also outperforms direct VLM control, while reducing VLM token consumption by more than 96% and shortening per-episode time by up to 22x.\*\*

</details>

**MobileRUA: An Agent Framework for Household Mobile Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14377_slides.en.pdf?v=d890f2d9e574649f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14377_slides.pdf?v=643ff6f50e5265ba>) · [arXiv](<https://arxiv.org/abs/2612.14377>) · [Code](<https://github.com/kaname-madoka18/MobileRUA>) · [HF](<https://huggingface.co/papers/2612.14377>)

<details>
<summary>Summary</summary>

MobileRUA lets a general-purpose multimodal large model (GPT-6.2-sol) directly serve as the "brain" of a household mobile manipulation robot. It gives the model three things: first, spatial prompts, including the reachable regions of the left and right arms overlaid on the head camera image, a top-down TSDF map built by online SLAM, and grasp previews; second, textual task priors distilled offline; and third, action primitives at two switchable levels, "goal level + motion level". Without per-task training or per-task routing, it achieves a Q-score of 0.5485 and a 42% success rate on the 100 tasks of BEHAVIOR-1K (compared with 0.4572 / 26% for RoboHarness V2, a comparable general-purpose agent), and an average of 70.5 across five dimensions on RobotAgentBench, ranking first.

</details>

**VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13611_slides.en.pdf?v=8e1fde5890ae6df8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13611_slides.pdf?v=06d7c70b88d93723>) · [arXiv](<https://arxiv.org/abs/2612.13611>) · [Code](<https://github.com/hu-zijing/VAGA>) · [HF](<https://huggingface.co/papers/2612.13611>)

<details>
<summary>Summary</summary>

\*\*VAGA first localizes the boundaries of action events using purely visual signals: optical flow tracks the background to infer body and arm motion, and CoTracker tracks finger keypoints. It then has a VLM aggregate fine-grained "action events" into subtasks based on the keyframes and motion labels at these boundaries, rather than having the VLM guess boundaries on its own from uniformly sampled frames. As a result, on the 150-episode human-annotated VAGA-Bench, mIoU rises from 54.3% for the strongest baseline to 64.5%, and the high-level policy + π0.5 VLA and the world model trained with these annotations are also slightly better than with other annotation methods.\*\*

</details>

**OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09231_slides.en.pdf?v=fbcd851eea3fb7b8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09231_slides.pdf?v=97092f0a95041de9>) · [arXiv](<https://arxiv.org/abs/2612.09231>) · [Code](<https://github.com/EPFL-VILAB/omnidimm>) · [HF](<https://huggingface.co/papers/2612.09231>)

<details>
<summary>Summary</summary>

\*\*OmniDiMM extends the 4M series' "everything is a token + multimodal masked modeling" paradigm to 3D: the authors build their own discrete tokenizers for 7 kinds of 3D representations, including NeRF, UDF, voxels, 3DGS, and part features, and jointly train 20 1D/2D/3D modalities with a 1B-parameter encoder-decoder Transformer on about 970,000 Objaverse-XL objects. The resulting single model can convert between any modalities (single-image-to-3D generation, novel view synthesis, NeRF→UDF, texture mapping, retrieval); when the encoder is transferred to embodied tasks such as dexterous grasping and NOCS pose estimation, it also performs well.\*\*

</details>

### December 10, 2026

**Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15352_slides.en.pdf?v=b7cf3a3d25dd18cc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.15352_slides.pdf?v=cf823947ee6835df>) · [arXiv](<https://arxiv.org/abs/2612.15352>) · [Code](<https://github.com/tapeo-ai/robot-daily-exam>) · [HF](<https://huggingface.co/papers/2612.15352>)

<details>
<summary>Summary</summary>

\*\*RDE places large-model agents that control robots by directly writing code into 6 simulated workplaces (home, office, hospital, library, restaurant, supermarket), working continuously for 10 workdays. Scenes are not reset within a day, there are stateful simulated users, rules are hidden and left unstated, and scoring relies on physical ground truth. Results show: when given only low-level motor interfaces, only two models, GPT-6.2 Astra and Sol, reach about 31%, while all others score below 7%; top models can gradually improve by relying on notes and control scripts accumulated across days; using simulated users as judges systematically overestimates completion rates.\*\*

</details>

**SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14607_slides.en.pdf?v=aa827650cd6aa445>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14607_slides.pdf?v=c533466e21081099>) · [arXiv](<https://arxiv.org/abs/2612.14607>) · [Code](<https://github.com/xkqin/SpatialRT>) · [HF](<https://huggingface.co/papers/2612.14607>)

<details>
<summary>Summary</summary>

\*\*SpatialRT completely decouples physics from rendering: the static scene, together with global illumination, is baked only once within a few seconds and stored as a read-only GPU cache shared by all parallel environments (360° RGB-depth probes + ESDF); at each step, only the dynamic parts such as robots and objects are rasterized in CUDA registers and then composited with the static view according to depth. As a result, photorealistic visual simulation reaches 65,535 concurrent environments and about 1.01 million FPS on a single GPU, 208-2,466 times faster than UE5, MuJoCo, and Isaac Sim on complex scenes; trained policies can be deployed zero-shot to native UE 5.8.2.\*\*

</details>

**Bind-and-Reconstruct Post-Training for VLA In-Context Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14355_slides.en.pdf?v=2bc83dff9e66a618>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14355_slides.pdf?v=3bdd6c2a448c9184>) · [arXiv](<https://arxiv.org/abs/2612.14355>) · [Code](<https://github.com/nerfies/nerfies.github.io>) · [HF](<https://huggingface.co/papers/2612.14355>)

<details>
<summary>Summary</summary>

Existing VLA in-context learning methods basically just copy demonstration actions; BRIDGE uses DemoBind to bind demonstration actions to their observations and instructions, and uses DARE to have the shared action head reconstruct demonstration actions by reading only the context preceding the actions, so that the model truly exploits multimodal demonstrations; the success rate on unseen LIBERO tasks rises from 40.1% to 61.5%.

</details>

**FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14271_slides.en.pdf?v=188791caea0c2327>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14271_slides.pdf?v=1bab0d2401e0ec20>) · [arXiv](<https://arxiv.org/abs/2612.14271>) · [Code](<https://github.com/FreeGround/FreeGround>) · [HF](<https://huggingface.co/papers/2612.14271>)

<details>
<summary>Summary</summary>

\*\*FreeGround reframes language grounding from "identifying which object is being referred to" to "predicting where in 3D space the query holds": a multimodal large model outputs a grounding token, which is decoded into a 3D Gaussian mixture density anchored on pixel rays and estimated depth. Using only multi-view RGB, a single model handles free-space/surface grounding, 3D object referring, and 2D pointing. On 3D free-space grounding, it beats frontier agents equipped with tools by 22 points; on ScanRefer, it reaches 63.5 Acc@0.25, a new SOTA among pure-RGB methods that do not use object proposals.\*\*

</details>

**Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14234_slides.en.pdf?v=92fdfec7b33b34d3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14234_slides.pdf?v=9e589573af1a517b>) · [arXiv](<https://arxiv.org/abs/2612.14234>) · [Code](<https://github.com/Lifelong-Robot-Learning/LIBERO>) · [HF](<https://huggingface.co/papers/2612.14234>)

<details>
<summary>Summary</summary>

Frozen VLAs such as π0.5 actually "understand" instructions (the target object is linearly decodable from image tokens), but this signal is too weak to overcome training priors during closed-loop execution. At each step, the authors amplify the difference "true instruction − neutral instruction" in the image K/V to a fixed norm (r=0.45) and write it back into the image keys/values read by the action expert. The whole process requires zero training, no masks, and no competing instructions. In a two-cup color scenario, the rate of selecting the correct cup rises from 50.8% to 94.2%; the LIBERO-CF success rate doubles (11.4%→22.8%); the cost is an average drop of 4.05 points on the original LIBERO.

</details>

**RobotDLSS: Sim-to-Real Rendering from Reference Images**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14021_slides.en.pdf?v=3155a2db4d06bb57>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.14021_slides.pdf?v=9eb07e3136939b4d>) · [arXiv](<https://arxiv.org/abs/2612.14021>) · [Code](<https://github.com/allenai/RobotDLSS>) · [HF](<https://huggingface.co/papers/2612.14021>)

<details>
<summary>Summary</summary>

RobotDLSS redefines "sim-to-real rendering" as \*\*rendering conditioned on a small number of reference photos\*\*: it first uses a non-diffusion Transformer backbone to "retrieve" the appearance from the reference images and paste it onto the simulation geometry, then uses LoRA-fine-tuned FLUX.2 to generate in a single step, outputting photorealistic video pixel-aligned with the simulation frames (14.5 FPS on a single H100). Policies trained on purely simulated data re-rendered with it achieve clearly higher real-robot success rates than "ray tracing + random texture replacement"; when used for simulation evaluation, the bias of systematically underestimating real-robot success rates drops from −11.2 percentage points to −3.4.

</details>

**Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13810_slides.en.pdf?v=8ba9be3968fb5d18>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.13810_slides.pdf?v=5236103d27c5edfb>) · [arXiv](<https://arxiv.org/abs/2612.13810>) · [Code](<https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0>) · [HF](<https://huggingface.co/papers/2612.13810>)

<details>
<summary>Summary</summary>

\*\*Apexio means the robot's "brain" does not need to stay on all the time: an always-on 15 Hz perception-action core (PerAction) outputs actions while predicting "what the world will look like after this action is executed." Only when the prediction does not match reality, or when a subgoal is close to completion, is the large model woken up to plan. The planning result is encoded into goal tokens cached outside the control loop, so the control loop's latency is unaffected by the size of the large model. In a real-world continuous tea-room attendance task, its success rate matches that of polling the large model every 5 seconds (95%), but the large model's input tokens are reduced by 74%; action latency is 7.8-28.1 ms, faster than all compared VLAs/WAMs.\*\*

</details>

**Exploring Visual Representations for World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.12528_slides.en.pdf?v=bed6c712a0042ade>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.12528_slides.pdf?v=a7d91027c1139a50>) · [arXiv](<https://arxiv.org/abs/2612.12528>) · [Code](<https://github.com/robbyant-research/VR4WAM>) · [HF](<https://huggingface.co/papers/2612.12528>)

<details>
<summary>Summary</summary>

Through controlled comparisons of more than 100 world-action models with the same architecture trained from scratch, the authors find that a world-action model should not copy the "reconstruction-type" VAE latents of video generators as its state, but should instead use "representation-type" latents such as V-JEPA 2.1, and should use a second visual space only as a training target (Feature Forcing), not as an input. This yields the best generalization; after pretraining on 24,000 hours of data, it surpasses previously reported methods on RoboTwin, RoboCasa, LIBERO-Plus, and RoboDojo (restricted to memoryless policies).

</details>

**Behavioral Hijacking of World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04135_slides.en.pdf?v=0b1840cb300ba2e8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04135_slides.pdf?v=1f2f2245e5963286>) · [arXiv](<https://arxiv.org/abs/2612.04135>) · [Code](<https://github.com/OnionGreen123/SPiCA-prerelease>) · [HF](<https://huggingface.co/papers/2612.04135>)

<details>
<summary>Summary</summary>

By modifying only a single initial observation image (nearly imperceptible to the human eye, PSNR≈48 dB on ViDAR), without touching the model weights or the instruction or action sequence, one can make a video-generative world model "draw" a different behavior specified by the attacker (e.g., turning "left arm lifts red bottle" into "right arm lifts blue bottle"), and this behavior can be carried through an inverse dynamics model (IDM) into robot execution. The authors' proposed two-stage attack, SPiCA, achieves a 76.9% video target success rate and a 71.8% execution success rate on robot manipulation, and 89.7% on game world models, while its perturbations are actually more than an order of magnitude smaller than those of the strongest baseline, VPH.

</details>

**Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00978_slides.en.pdf?v=b15657d864d2961f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00978_slides.pdf?v=a8cea7a5523ea3c7>) · [arXiv](<https://arxiv.org/abs/2612.00978>) · [Code](<https://github.com/kairos-agi/kairos32>) · [HF](<https://huggingface.co/papers/2612.00978>)

<details>
<summary>Summary</summary>

Kairos 3.2 argues that the executor must be reliably invokable by instructions at multiple granularities; it pretrains on 200,000 hours with dual supervision from instruction trees and latent actions plus unified physical actions, raising real-robot few-shot success rate to 75.0%, and after being connected to an Agent it achieves SOTA on three benchmarks.

</details>

**Metric-VLA: Closing the Loop Between 3D Object Pose and Action**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37830_slides.en.pdf?v=42657f6aaec4a6ef>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37830_slides.pdf?v=85619ffb4c4e5816>) · [arXiv](<https://arxiv.org/abs/2611.37830>) · [Code](<https://github.com/colin-de/Metric-VLA>) · [HF](<https://huggingface.co/papers/2611.37830>)

<details>
<summary>Summary</summary>

\*\*Metric-VLA first parses a language instruction into the 3D target pose of the manipulated object, then encodes "the object's current pose" and "how far it still is from the target" into two continuous tokens fed to the action expert of π0.5. After each action chunk is executed, the two tokens are updated using a CAD-model-free visual-kinematic fusion tracker, forming a closed loop. This lets the VLA execute quantitative instructions such as "move the bottle 10 cm to the right" or "rotate 75° counterclockwise": in simulation, success rate rises from 17.4% for the strongest baseline to 71.3%, and on real robots from 24.0% for π0.5 to 72.7%.\*\*

</details>

### December 9, 2026

**One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.12068_slides.en.pdf?v=220c7ee9759e0bbb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.12068_slides.pdf?v=86570858a2066e5e>) · [arXiv](<https://arxiv.org/abs/2612.12068>) · [Code](<https://github.com/rvp-group/one-vio>) · [HF](<https://huggingface.co/papers/2612.12068>)

<details>
<summary>Summary</summary>

One-VIO uses a unified fisheye model, real lens distortion priors, and a gyroscope focal-length constraint to self-calibrate online without intrinsics or extrinsics. Under any lens, it tracks 101 of 109 held-out sequences without calibration, far exceeding competitors' 41, with accuracy comparable to systems using official calibration.

</details>

**VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11416_slides.en.pdf?v=2e877e85a91ee2f1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11416_slides.pdf?v=1776c086716005cd>) · [arXiv](<https://arxiv.org/abs/2612.11416>) · [Code](<https://github.com/om-ai-lab/VLX-Decide>) · [HF](<https://huggingface.co/papers/2612.11416>)

<details>
<summary>Summary</summary>

\*\*VLX-Decide abstracts an agent's various actions into a single problem: "Given an observation and an instruction, which one should be chosen from an externally provided set of candidates?" Candidates can be text answers, boxes, points, GUI elements, video clips, or trajectories. The model performs only one forward pass to output a probability distribution over the candidates, scoring them with a mixed readout (MoR) of "answer-code readout + gated candidate-content matching". The model is trained on 24 multimodal datasets plus 2.5 million text decisions, and the training recipe is iterated through a "recursive self-improvement" (RSI) loop. In the end, on the authors' self-built MADI benchmark, the 2B/27B models score 80.4/85.9 respectively, surpassing all 29 baselines. However, MADI shares the same source as the training data, making it an in-distribution test.\*\*

</details>

**DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09718_slides.en.pdf?v=bda8b8e6c7807d0c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.09718_slides.pdf?v=cd51197a1f48bcab>) · [arXiv](<https://arxiv.org/abs/2612.09718>) · [Code](<https://github.com/zhaorw02/DexWAM>) · [HF](<https://huggingface.co/papers/2612.09718>)

<details>
<summary>Summary</summary>

DexWAM first cleans about 50,000 hours of egocentric human manipulation video, retargets it into joint actions for the Wuji2 dexterous hand, and pairs it with hierarchical language annotations; it then uses this data to pretrain a "world action model" (WAM) consisting of a Wan2.2-5B video expert plus an action DiT. Head camera motion is explicitly included in the action space; the robot post-training stage uses per-view encoding, 50% wrist-view dropout, and training-time RTC. In the end, using only 150 (or even 50) teleoperation demonstrations per task, it comprehensively outperforms π0.5 and OpenWAM-α on real-world bimanual dexterous-hand tasks, and keeps improving as the scale of human data grows.

</details>

**A Simple World Action Model**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07966_slides.en.pdf?v=878fa2745cbec9d3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07966_slides.pdf?v=874c76f73db10b3f>) · [arXiv](<https://arxiv.org/abs/2612.07966>) · [Code](<https://github.com/adobe-research/ASimpleWAM>) · [HF](<https://huggingface.co/papers/2612.07966>)

<details>
<summary>Summary</summary>

\*\*In the setting of "seen tasks, predicting the next action chunk", as long as the visual features are good, there is no need to fine-tune the visual backbone, imagine future frames, or perform iterative denoising: FAR directly regresses multi-layer features from a frozen general-purpose visual encoder (I-JEPA / DINOv3, etc.) into action chunks with L1 loss, producing results in a single forward pass. It achieves 98.50% on LIBERO and 93.00% on RoboTwin 2.0, on par with the strongest WAMs; it is about 5x faster, and about 5.7 ms on an H100 after acceleration. In real-world conveyor-belt grasping, thanks to its low latency, it clearly outperforms FastWAM and π0.5.\*\*

</details>

**LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07734_slides.en.pdf?v=1be8ee094d5612c0>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07734_slides.pdf?v=0120b8678fa934b5>) · [arXiv](<https://arxiv.org/abs/2612.07734>) · [Code](<https://github.com/aitu-tech/LiteVA>) · [HF](<https://huggingface.co/papers/2612.07734>)

<details>
<summary>Summary</summary>

LiteVA replaces language instructions with task IDs, and with a 9.54M-parameter vision-action policy achieves a 78.5% success rate on RoboTwin 2.0 (SmolVLA: 30.3%), 67/100 successes on a real robot, and generates a 50-step action chunk in 14.2 milliseconds on Jetson.

</details>

**ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02194_slides.en.pdf?v=6d90b7c9953ab104>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02194_slides.pdf?v=a406aec3779b7374>) · [arXiv](<https://arxiv.org/abs/2612.02194>) · [Code](<https://github.com/aim-uofa/ReDexT>) · [HF](<https://huggingface.co/papers/2612.02194>)

<details>
<summary>Summary</summary>

ReDexT trains \*\*a single residual PPO policy shared by all trajectories\*\*, which adds corrections on top of the dexterous-hand commands given by IK. Training proceeds in two steps: first, temporally correlated noise is added to the successful commands optimized by SPIDER, with the noise gradually increased according to a curriculum (control augmentation); then, IK commands are used to expand the training trajectories from 192 to more candidate trajectories (task expansion). On 256 new trajectories, without any per-trajectory optimization, it achieves a 56.1% zero-shot success rate, higher than per-trajectory-fitted ManipTrans (51.7%) and SPIDER (49.9%). With a further 10k steps of adaptation, it can rise to 81.4%.

</details>

**ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01887_slides.en.pdf?v=5ca20167d1175976>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01887_slides.pdf?v=526aac44862d72da>) · [arXiv](<https://arxiv.org/abs/2612.01887>) · [Code](<https://github.com/ursulalujun/ReViSE>) · [HF](<https://huggingface.co/papers/2612.01887>)

<details>
<summary>Summary</summary>

\*\*Rather than correcting the actions in failed trajectories, ReViSE has a frontier VLM diagnose a VLA's failed rollouts offline and generate corrective VQA about "what to manipulate, how to approach it, and how to interact with it" (boxes, waypoints, contact points, directions, gripper open/close, each paired with natural-language descriptions); these VQA are then co-trained on a shared backbone together with successful trajectories and instruction-relabeled failed trajectories, iterated over multiple rounds. Under LIBERO-PRO task perturbations, it reaches 53.30% after three rounds, 8.40 pp higher than the strongest baseline PLD; its VLM token cost is only 13% of step-by-step GPT intervention while retaining 90.3% of its success rate; on real-robot retail tasks, its success rate is 11.73 pp higher than RFT.\*\*

</details>

### December 8, 2026

**WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11709_slides.en.pdf?v=90aaed545c1ed4b2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11709_slides.pdf?v=423a415902284f55>) · [arXiv](<https://arxiv.org/abs/2612.11709>) · [Code](<https://github.com/PolyU-VCLab/WorldGround3D>) · [HF](<https://huggingface.co/papers/2612.11709>)

<details>
<summary>Summary</summary>

\*\*WorldGround3D uses a VLM engine to rewrite 12 existing 3D detection datasets into 1 million verified referring/reasoning queries, and on this basis trains a model that "reasons in language space and lifts in geometric space": Qwen3.5-2B + LoRA, connected to a 2D-anchored parallel 3D set decoder. Given a single RGB image and any prompt (category, point, box, free text), the model outputs metric 3D boxes for all targets (0, 1, or many) in one shot. On a self-built benchmark it exceeds the strongest baseline by about 14 ODS, and on conventional 3D detection it is also on par with specialized detectors.\*\*

</details>

**Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.en.pdf?v=5ec2750f9f3ea7d1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.pdf?v=833b8c2013c4cddf>) · [arXiv](<https://arxiv.org/abs/2612.11222>) · [Code](<https://github.com/naver-ai/seoul-drive-model>) · [HF](<https://huggingface.co/papers/2612.11222>)

<details>
<summary>Summary</summary>

SDM turns Seoul's real lane-level maps, traffic signal data, and traffic flows into a traffic simulator, in which an LLM server agent writes natural-language "what if..." requests as executable programs, while LLM client agents drive the surrounding vehicles based only on local observations. A video diffusion model conditioned on both the simulation state and street-view imagery then renders the results as realistic street-scene videos from any vehicle at any moment. The paper also proposes Consensus Cache, which makes independently generated viewpoints look like the same world. As a result, a real-city world model no longer stops at "looking like" the city; "how" the traffic moves is also grounded in real data.

</details>

**ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11007_slides.en.pdf?v=580c4dafc0961003>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11007_slides.pdf?v=18f231b6eceeb89d>) · [arXiv](<https://arxiv.org/abs/2612.11007>) · [Code](<https://github.com/DAGroup-PKU/ReEmbody>) · [HF](<https://huggingface.co/papers/2612.11007>)

<details>
<summary>Summary</summary>

ReEmbody first reconstructs the source robot's demonstrations in simulation, then uses manually predefined "task relation contracts" (which relations must be satisfied and in what order), together with contact and timing evidence obtained by replaying the source demonstrations, to guide an LLM agent in writing a controller for the new robot and iteratively revising it based on physical feedback. Execution trajectories that pass the checks are rendered from the target robot's real camera viewpoints and used as policy training data. The entire process requires no task demonstrations collected on the target robot: on two real robots, pi0.5 policies trained only on this data reach average success rates of 78.3-85.0%.

</details>

**JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10944_slides.en.pdf?v=bd5dafd13c74a05c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10944_slides.pdf?v=9a6be49607edb101>) · [arXiv](<https://arxiv.org/abs/2612.10944>) · [Code](<https://github.com/Mengmouxu/JAM>) · [HF](<https://huggingface.co/papers/2612.10944>)

<details>
<summary>Summary</summary>

\*\*JAM compresses the multi-view RGB observations at each time step into a learnable 384-dimensional "scene token," then uses a single causal Transformer as both a world model (given an action, predict the next state) and a language policy (given an instruction, output an action chunk and predict the state change). Trained end-to-end in a JEPA-style joint embedding space, with only 0.09B parameters, no proprioceptive input, and no external embodied pretraining, it achieves a 98.4% average success rate on LIBERO, with 25.7 ms per query (10.1x faster than pi0.5 and 20.1x faster than Fast-WAM).\*\*

</details>

**ManyUp: Multi-View Any Feature Upsampling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10935_slides.en.pdf?v=8a409f21c4b983d2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.10935_slides.pdf?v=6e6288356fd086bc>) · [arXiv](<https://arxiv.org/abs/2612.10935>) · [Code](<https://github.com/cvlab-kaist/ManyUp>) · [HF](<https://huggingface.co/papers/2612.10935>)

<details>
<summary>Summary</summary>

ManyUp uses 3D pointmaps predicted by a geometry model so that each pixel attends to the nearest feature patches across all views, performing upsampling and cross-view alignment of frozen vision foundation model features simultaneously in a single forward pass. It can be applied zero-shot to new models and outperforms existing methods on tasks such as segmentation, grasping, and robot policies.

</details>

**AOPSI: Assisted On-Policy Self-Improvement for World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07980_slides.en.pdf?v=8df1052cb64bf653>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07980_slides.pdf?v=b60e3bf829bcb217>) · [arXiv](<https://arxiv.org/abs/2612.07980>) · Code · [HF](<https://huggingface.co/papers/2612.07980>)

<details>
<summary>Summary</summary>

On dense compound tasks without expert demonstrations, AOPSI iteratively has a world action model (WAM, based on Cosmos Policy) perform its own rollouts. When it fails, a predicate scene graph based on simulator ground truth diagnoses the cause of failure, a simple assistive action is given by rule (e.g., moving the gripper above the target), and the policy then continues from there to complete the task. The collected successful trajectories are then used to train the model. Under the same training budget, compared with the Extended baseline that continues training on RoboCasa, RoboCasa success rate improves by 3.2 points, first-stage success rate on compound tasks improves by 15.6 points, and future-frame PSNR improves by up to 3.56 dB. However, the success rate on full compound tasks is still only about 3%.

</details>

**Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05701_slides.en.pdf?v=38a03f2c3526886b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05701_slides.pdf?v=9f21e3170c088243>) · [arXiv](<https://arxiv.org/abs/2612.05701>) · [Code](<https://github.com/Roban-AI/levels-of-embodied-intelligence>) · [HF](<https://huggingface.co/papers/2612.05701>)

<details>
<summary>Summary</summary>

The paper proposes LoEI, a six-level framework (L0 scripted -&gt; L5 improving learning itself), which separates "how many things a robot can do" (capability breadth) and "whether it can keep getting stronger from its own experience after deployment" (learning autonomy) into two independent dimensions for evaluation. Qualifying for higher levels requires a rigorous set of tests: held-out tasks, repeated measurements across multiple operating periods, matched controls, and recording of human assistance. Auditing 24 public systems against these tests, \*\*none\*\* could provide complete L3 evidence.

</details>

**GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02290_slides.en.pdf?v=8c63380790a6c71c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02290_slides.pdf?v=dffec0e82d0d2f34>) · [arXiv](<https://arxiv.org/abs/2612.02290>) · [Code](<https://github.com/CognitiveAISystems/GigaEvo-Robotics>) · [HF](<https://huggingface.co/papers/2612.02290>)

<details>
<summary>Summary</summary>

GigaEvo-Robotics has a coding agent evolve complete controller programs based on failed rollouts, uses parent-child paired evaluation to prevent regressions, and accumulates a cross-task skill library. It reaches 98.36% on MIKASA and 99.63% on RoboMME, but generalization drops markedly when the kitchen is changed or only demonstrations are given.

</details>

**RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00957_slides.en.pdf?v=339ee4402a18335e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00957_slides.pdf?v=cf94269f8bea7c26>) · [arXiv](<https://arxiv.org/abs/2612.00957>) · [Code](<https://github.com/RoboSimReady/code>) · [HF](<https://huggingface.co/papers/2612.00957>)

<details>
<summary>Summary</summary>

RoboSimReady is a Real2Sim benchmark covering three tracks (rooms, objects, and robot demonstrations), running in two engines, MuJoCo and Isaac Sim, and equipped with an executable evaluation protocol validated with "bad twins." It tests whether simulation assets built by coding agents from videos or photos can load, remain stable, and actually allow a robot to operate within them. The result: even the strongest, Claude Opus 5.5, scores only 43/100; rooms look right in appearance, yet the robot can barely open cabinet doors; replay outcomes are correct, yet grasp locations are mostly wrong.

</details>

**Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39809_slides.en.pdf?v=52d84e00f30ff8a4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39809_slides.pdf?v=abf8771e01b2b6c1>) · [arXiv](<https://arxiv.org/abs/2611.39809>) · Code · [HF](<https://huggingface.co/papers/2611.39809>)

<details>
<summary>Summary</summary>

This is a position-plus-survey paper. The authors propose the \*\*EVA (Embodied Virtual-to-Real Agents)\*\* framework, advocating a path for general-purpose large-model agents that are already highly capable in the software world: first \*\*repeatedly self-improve\*\* in virtual environments built from real data, to the point of being able to "cold-start" into the real world without any real experience, then feed real data back into simulation and continue improving on both the virtual and real sides simultaneously. The paper organizes hundreds of works from around 2026 along three main threads, "environment construction, embodied agents, and recursive self-improvement," and concludes that most of the individual components already exist, but the complete closed loop (especially truly "recursive" improvement, and validating revised virtual worlds on real tasks) remains largely unexplored.

</details>

**Structuring Robotic Harnesses Through Adversarial and Collaborative Play**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37676_slides.en.pdf?v=3b9b6ac2e265fe4b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.37676_slides.pdf?v=e4bde41fc5d4156e>) · [arXiv](<https://arxiv.org/abs/2611.37676>) · [Code](<https://github.com/rally-robot/rally>) · [HF](<https://huggingface.co/papers/2611.37676>)

<details>
<summary>Summary</summary>

RALLY equips an existing "code-as-policy" robot framework (harness, called Bob) with a coach agent, Alice, that can \*\*directly read the policy code\*\*. As an adversary, Alice specifically constructs scene perturbations that make the current code fail; as a teammate, she poses related practice tasks that are "just within reach." Bob revises the code according to these scenarios and tasks, and it is finally frozen for deployment. Results: without modifying any harness, robustness on the LIBERO suites improves by 14-20 percentage points; the success rate of single-task policies on the remaining tasks of the same suite rises from 11.7% to 62.8%; and code refined purely in simulation runs directly on a real Franka, achieving a 92.5% success rate on four new tasks.

</details>

**CarryQ: Temporal Error Compensation for Robot Action Tokenization**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35389_slides.en.pdf?v=0c140950caa6791b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35389_slides.pdf?v=18c3433480aad112>) · [arXiv](<https://arxiv.org/abs/2611.35389>) · [Code](<https://github.com/NEBULIS-Lab/CarryQ>) · [HF](<https://huggingface.co/papers/2611.35389>)

<details>
<summary>Summary</summary>

\*\*During action quantization, the rounding residual from the previous step is added to the next step before quantizing (sigma-delta-style error feedback), so that quantization errors cancel each other out over time rather than accumulating with the same sign. CarryQ does not change the codebook, decoder, or token budget; per-point MSE actually increases by 40%, but cumulative command error drops by 87-95%: replay success rate improves by 9-31 percentage points, simulated 8-bit fine-grained insertion rises from 15.4% to 43.3%, and real-robot charger insertion rises from 6% to 36%.\*\*

</details>

### December 7, 2026

**StereoViT: Stereo Vision Transformer for Robust Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07985_slides.en.pdf?v=aeda38f1efb8063f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07985_slides.pdf?v=2d70321c4bcf27a0>) · [arXiv](<https://arxiv.org/abs/2612.07985>) · [Code](<https://github.com/cvg/stereovit>) · [HF](<https://huggingface.co/papers/2612.07985>)

<details>
<summary>Summary</summary>

StereoViT removes the cost volume, feature warping, and iterative refinement, and instead predicts disparity in a single forward pass using "a depth-pretrained ViT that encodes the left and right images separately + a Transformer decoder with row (epipolar) constrained cross-attention." A single checkpoint ranks first or tied for first on leaderboards including KITTI, ETH3D, Middlebury, and Spring, and is noticeably faster. Its frozen intermediate features, used directly for Diffusion Policy, achieve success rates that greatly exceed various monocular, stereo, and explicit 3D input baselines in both domain-randomized simulation and novel real-robot scenes.

</details>

**Denoising Predictive Coding: End-to-End Generative World Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07941_slides.en.pdf?v=2cdb9ac75a4a462f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07941_slides.pdf?v=4fd768ab3f6cc5e0>) · [arXiv](<https://arxiv.org/abs/2612.07941>) · [Code](<https://github.com/kdwonn/DPC>) · [HF](<https://huggingface.co/papers/2612.07941>)

<details>
<summary>Summary</summary>

\*\*DPC changes only one gradient: in a teacher-forcing video diffusion model, it applies stop-gradient to "the noised future-frame inputs," so that the denoising loss can only backpropagate to the encoder through "the clean history frames." Without adding any new loss, this turns a video generative world model into a stochastic JEPA, and the encoder can be trained end to end without collapse. On this basis, DPC-WAM, trained from scratch with only 1.5B total parameters, performs on par with 5B-14B VLAs/WAMs on robot manipulation tasks.\*\*

</details>

**Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07087_slides.en.pdf?v=0b346cd61490a617>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07087_slides.pdf?v=4c30b7a6feb654c3>) · [arXiv](<https://arxiv.org/abs/2612.07087>) · [Code](<https://github.com/robbyant-research/VLD-WAM>) · [HF](<https://huggingface.co/papers/2612.07087>)

<details>
<summary>Summary</summary>

VLD-WAM no longer has the world-action model (WAM) "generate" future frames. It uses a frozen visual teacher to extract features, takes "future-frame features minus current-frame features" (visual latent dynamics, VLD) as an auxiliary target predicted in a single forward pass within a MoT policy, and then lets the action stream read this representation through attention to learn actions. This both eliminates the overhead of visual denoising and reaches or approaches SOTA on RoboCasa-GR1 (82.2%), Simpler-Env (77.1/74.0), LIBERO (98.4%), LIBERO-Plus (85.7%), and RoboTwin 2.0 C2R (27.9%).

</details>

**BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07080_slides.en.pdf?v=33f38b684804070a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.07080_slides.pdf?v=04894e67607783be>) · [arXiv](<https://arxiv.org/abs/2612.07080>) · [Code](<https://github.com/Embodion/BennuFork>) · [HF](<https://huggingface.co/papers/2612.07080>)

<details>
<summary>Summary</summary>

The authors have coding agents write robot controllers for each task during the development phase. When a task line gets stuck, several new sessions (Sprouts) are forked from the frozen code, carrying task instructions to "challenge the original conclusions," and a pre-hardcoded paired interleaved test gate (Graft) is then used to select the changes that are truly effective. The resulting pure-code policy, BennuFork, calls no LLM/VLM at inference time, and in a seed-2 self-test across all 54 task variants of RoboDojo it scores 86.4 points with an 81.0% success rate, higher than the official leaderboard leader (74.2 / 68.9%).

</details>

**Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06252_slides.en.pdf?v=b39eb7fd2141baec>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06252_slides.pdf?v=22918ba662146703>) · [arXiv](<https://arxiv.org/abs/2612.06252>) · Code · [HF](<https://huggingface.co/papers/2612.06252>)

<details>
<summary>Summary</summary>

\*\*Privileged scripts (teachers) achieve success rates close to 100%, yet policies (students) trained on the demonstrations they generate often reach only a few tens of percent. The authors have a Claude Opus 5.5 coding agent act as a "robot learning engineer," fully automatically looping through "write/modify privileged code -&gt; collect data -&gt; train -&gt; evaluate and analyze failures -&gt; revise the code, data, and training recipe again." Across 25 tasks and 9 benchmarks, the average success rate of single-task policies rises from 31.3% with the initial data (39.7% with official data + official recipe) to 98.0%, essentially matching the teacher's 99.1%; on two real-robot tasks with zero-shot transfer, they succeed 20/20 and 19/20, respectively.\*\*

</details>

**What Transfers to Action: Linking VLM Capabilities to VLA Performance**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05699_slides.en.pdf?v=349c791298af27ac>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05699_slides.pdf?v=2e9878755e03397d>) · [arXiv](<https://arxiv.org/abs/2612.05699>) · Code · [HF](<https://huggingface.co/papers/2612.05699>)

<details>
<summary>Summary</summary>

The authors built a manipulation-oriented VLM capability benchmark (VLM-VLA-Bench, with 11,376 multiple-choice questions, 10 tasks, and four input types: single-view, multi-view, temporal, and multi-view temporal), then trained 10 VLA policies from 5 backbones under the same training recipe and evaluated them in closed loop on 50 RoboTwin tasks. The results show that the higher a backbone scores on the VQA subset "matching the policy's input type," the higher the VLA closed-loop success rate generally is (Spearman rho of 0.8-0.9). Activation patching and channel alignment experiments also provide some evidence that the VLM's relevant representations continue to influence action prediction after fine-tuning. However, the sample includes only 5 backbones, the correlation is not statistically significant, and the mechanistic evidence has weak effects, so it can only be considered "partial support."

</details>

**Robots Should Not Start Over**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05284_slides.en.pdf?v=96898523a9210527>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05284_slides.pdf?v=a9ad30a59b26ae39>) · [arXiv](<https://arxiv.org/abs/2612.05284>) · [Code](<https://github.com/robbyant-research/Agentic-SnowBall>) · [HF](<https://huggingface.co/papers/2612.05284>)

<details>
<summary>Summary</summary>

\*\*SnowBall equips a frozen VLM robot controller with a "memory agent." It organizes past execution records into a three-tier experience library: raw evidence, cases with applicability conditions, and reusable knowledge. The VLM first checks the applicability conditions before reusing experience, and the execution results in turn revise the experience, forming a snowballing closed loop of "experience guides execution, execution corrects experience." The whole process does not change the model weights, and the robot does not have to start from scratch each time it encounters a new task.\*\*

</details>

**PAT: A Local Physical Agent That Teaches Its Own VLA**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04896_slides.en.pdf?v=64a085928bc63435>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04896_slides.pdf?v=44be81fdb6ba1cde>) · [arXiv](<https://arxiv.org/abs/2612.04896>) · [Code](<https://github.com/LukeLIN-web/PAT>) · [HF](<https://huggingface.co/papers/2612.04896>)

<details>
<summary>Summary</summary>

\*\*PAT moves the hierarchical robot agent of "VLM orchestrator + VLA executor" entirely onto local hardware: it first distills a GPT-5.5 orchestrator into Qwen3.8-27B, then has the agent run a frozen pi0.5 on automatically generated tasks, keeping only trajectories that "succeeded and never called a tool throughout," and fine-tunes the VLA using the subgoals the orchestrator sent to the VLA as language labels (executor bootstrapping). The entire process requires no new expert demonstrations, value functions, or cloud APIs, and at deployment the VLA and orchestrator cooperate better.\*\*

</details>

**Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01730_slides.en.pdf?v=2d1703e219a4aa69>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01730_slides.pdf?v=e527f6680935eb86>) · [arXiv](<https://arxiv.org/abs/2612.01730>) · [Code](<https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1>) · [HF](<https://huggingface.co/papers/2612.01730>)

<details>
<summary>Summary</summary>

The Xiaomi Robotics team built U1, a 34B autoregressive model, on top of Emu3.5. It directly takes three RGB image streams, "head + both wrists," and a language instruction as input, and outputs three edited image streams, supporting five types of editing in a single interface (transfer, replace, add, remove, and move) while keeping the three views consistent. During training, it is jointly trained with the task of "generating three-view scenes from proprioceptive states," and then undergoes GRPO reinforcement learning with VLM scoring. After using demonstration data it edited offline to augment the XR-1 policy, the real-robot OOD success rate rose from 11.1% to 82.2%, and the simulation OOD success rate rose from 4.4% to 16.3%.

</details>

**GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40739_slides.en.pdf?v=b1a83488af3b32c3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40739_slides.pdf?v=c95c525cdc3c2117>) · [arXiv](<https://arxiv.org/abs/2611.40739>) · [Code](<https://github.com/open-gigaai/giga-world-policy>) · [HF](<https://huggingface.co/papers/2611.40739>)

<details>
<summary>Summary</summary>

\*\*GigaWorld-Policy-0.6 processes about 7,830 hours of first-person human manipulation video into action labels of "arm end-effector trajectories + retargeting to dexterous-hand joints," places them into a unified 94-dimensional action space, and trains a world-action model (WAM) together with robot and simulation data; then, through multi-speed training with "synchronized frame skipping of actions and video," plus online speed selection based on candidate actions, the dexterous-hand policy both learns more and executes faster. The paper reports that it ranks first on Bench2Dex, HandsOn, and four real-robot tasks, with execution speed reaching up to about 2x.\*\*

</details>

**Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39249_slides.en.pdf?v=4e1e2e1f692c1563>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.39249_slides.pdf?v=02536d8da76f64e0>) · [arXiv](<https://arxiv.org/abs/2611.39249>) · [Code](<https://github.com/berkegokmen1/contrastive-direction-steering>) · [HF](<https://huggingface.co/papers/2611.39249>)

<details>
<summary>Summary</summary>

\*\*CDS (Contrastive Direction Steering) first uses label-free contrastive learning to learn a set of "steering directions" from existing demonstration data. At inference time, at each denoising step of a frozen diffusion/flow-matching robot policy, it adds these directions to the action tokens, and then adjusts the strength of each direction according to a 3D target point given by a human or a VLM. This can change the policy from "reaching for a familiar wrong object" to "reaching for the specified object," without changing weights or collecting additional data. On hard LIBERO tasks, the success rate is 3.7-7.8x that of the base policy; on a real Franka robot, the score rises from 32% to 79%.\*\*

</details>

**InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38824_slides.en.pdf?v=bf08a7b90be3fa9f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38824_slides.pdf?v=fffe5e8d420eedce>) · [arXiv](<https://arxiv.org/abs/2611.38824>) · Code · [HF](<https://huggingface.co/papers/2611.38824>)

<details>
<summary>Summary</summary>

InterMo interleaves both parties' speech and its own already-generated motion history, aligned in time, into a single causal token sequence, uses shared self-attention so they update each other at every step, and is then trained with "history mixed with its own predictions + dynamics supervision on the decoded motion." This lets it listen and, in real time, generate upper-body gestures in conversation that "move when it should move and stop when it should stop" (one step every 80 ms, taking 14.6 ms). On a 1,614 h benchmark it achieves an overall score of 89.4, versus 75.7 for the strongest baseline. The same generator, without any robot-specific training, can directly drive two humanoid robots.

</details>

**ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38651_slides.en.pdf?v=782a6a8c68fbd018>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38651_slides.pdf?v=0241349a3e91ed6b>) · [arXiv](<https://arxiv.org/abs/2611.38651>) · Code · [HF](<https://huggingface.co/papers/2611.38651>)

<details>
<summary>Summary</summary>

ExecHMR first has a fixed whole-body tracking controller execute the training motions in closed-loop simulation, recording the joint set-points it actually issues as labels; it then uses a shared temporal Transformer to learn two things simultaneously in the same training stage: recovering human motion from monocular video, and predicting the set-points the robot should issue between adjacent frames. Bidirectional kinematic alignment between the two branches is performed using "label-relative residuals." As a result, the humanoid robot's execution success rate rises from 79.7% for the strongest baseline, GENMO, to 86.0%, with the largest improvement on fast motions; human reconstruction accuracy is also on par or slightly better.

</details>

**GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38624_slides.en.pdf?v=7d8080b51c27c8db>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38624_slides.pdf?v=8e7e59bae35a86d9>) · [arXiv](<https://arxiv.org/abs/2611.38624>) · Code · [HF](<https://huggingface.co/papers/2611.38624>)

<details>
<summary>Summary</summary>

GC-Motion makes two changes on top of a FloodDiffusion-style rolling-window diffusion forcing framework: during training, it decides what to supervise based on "the time span covered by the text description" (aligned fine-grained text is supervised token by token, while whole-sequence or category labels are used only for whole-window denoising); during decoding, it synthesizes root displacement using predicted foot contacts and foot kinematics. This allows it to absorb 1,086 h of mixed-annotation data without heading drift, reduces the median support-foot velocity of the raw output from 5.08 to 1.44 cm/s, and enables real-time onboard execution on a full-size humanoid robot.

</details>

**Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36923_slides.en.pdf?v=608508f001f1cf50>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36923_slides.pdf?v=838c20adbce7e9a3>) · [arXiv](<https://arxiv.org/abs/2611.36923>) · [Code](<https://github.com/lee-su-yun/DiVE>) · [HF](<https://huggingface.co/papers/2611.36923>)

<details>
<summary>Summary</summary>

\*\*DiVE decomposes "where in the scene is still not clearly seen" into two learned voxel maps: one for what "can be seen clearly by changing viewpoint," and one for what "can only be seen clearly by pushing." After both maps are converted to the same "expected visibility change" scale, the robot can directly compare whether to "look" or to "push," and then select a specific action from candidates of the same type with a single forward pass. In extremely occluded shelf scenes, its reconstruction is better than the SOTA CNABU, it is 13.2x faster per step, and after zero-shot transfer to a real robot it recovers 79.2% of the initially occluded objects.\*\*

</details>

### December 4, 2026

**SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06090_slides.en.pdf?v=ffab64c2da278456>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.06090_slides.pdf?v=b3e92d3d1e3c5fa1>) · [arXiv](<https://arxiv.org/abs/2612.06090>) · [Code](<https://github.com/Sage-PhysicalAI/SageVLA-A-series>) · [HF](<https://huggingface.co/papers/2612.06090>)

<details>
<summary>Summary</summary>

SageVLA-A2 unifies long visual history, structured text reasoning, future images, and discrete actions into a single 4B autoregressive VLM trained jointly, paired with a lightweight flow-matching action expert. A single checkpoint, without task-specific fine-tuning, can zero-shot complete new multi-step tasks on seen robots, with an average score of 80.7%.

</details>

**ABot-World-0.5: Reliable Physical Intelligence via Scaling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05986_slides.en.pdf?v=7ab50a6d53f63d7e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05986_slides.pdf?v=9931d4b05dd8784c>) · [arXiv](<https://arxiv.org/abs/2612.05986>) · [Code](<https://github.com/amap-cvlab/ABot-World>) · [HF](<https://huggingface.co/papers/2612.05986>)

<details>
<summary>Summary</summary>

ABot-World-0.5 centers on the "causal chain," combining PhysTracer data, EventAlign audio-video training, physics-oriented self-improvement, and real-time distillation. Scaling data from 150K to 1.2M doubles the physics score; local contact is filled in by data, while multi-agent behavior and long-term memory depend on model capacity.

</details>

**RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05501_slides.en.pdf?v=ea32b01b870a09a4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05501_slides.pdf?v=5be7a4953901c423>) · [arXiv](<https://arxiv.org/abs/2612.05501>) · [Code](<https://github.com/RadGB/RadGB>) · [HF](<https://huggingface.co/papers/2612.05501>)

<details>
<summary>Summary</summary>

Building on the pretrained video diffusion model SANA-Video, RadGB encodes millimeter-wave radar as BEV "images" and uses a single DiT to \*\*jointly generate\*\* front-camera video and radar point cloud sequences from 3D boxes, ego trajectory, text, and camera frames (in any combination, all optional). Because the radar is directly constrained by the scene description rather than inferred from the camera, the generated radar remains usable under night, dusk, and glare conditions: a fusion detector trained on real data retains 70% of its real-data mAP in these scenes, whereas a "video-to-radar" cascaded baseline retains only 29%.

</details>

**AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05439_slides.en.pdf?v=8e07551be7c510d5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05439_slides.pdf?v=2fce7b7459ddf36b>) · [arXiv](<https://arxiv.org/abs/2612.05439>) · [Code](<https://github.com/rileyluolan/AirViewCars>) · [HF](<https://huggingface.co/papers/2612.05439>)

<details>
<summary>Summary</summary>

The authors build AirViewCars: drone footage of 1,998 parked vehicles, covering 315 car models and 138,897 cropped images, each annotated with a metric camera position in the vehicle's coordinate frame. They first analyze which aerial viewpoints are useful for recognizing car models, then propose an active recognition framework of "shared recognizer + reinforcement-learning viewpoint selection + brand-specific switching of expert policies." In replay evaluation, the framework sees only the coordinates of candidate camera positions, not the images, when deciding where to capture next. It clearly outperforms random capture when very few views are available, reaching about 74% car-model accuracy with 16 images.

</details>

**WBench-Long: Benchmarking Interactive World Models from Minute to Hour**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05396_slides.en.pdf?v=6abb934f4dbd1b5d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05396_slides.pdf?v=92832c3e647f85bc>) · [arXiv](<https://arxiv.org/abs/2612.05396>) · [Code](<https://github.com/meituan-longcat/WBench-Long>) · [HF](<https://huggingface.co/papers/2612.05396>)

<details>
<summary>Summary</summary>

WBench-Long is a first-person navigation benchmark with durations from 1 minute to 1 hour, containing 840 sessions across 120 scenes. It uses three things to make long-horizon evaluation trustworthy: equal-duration inverse-action scripts, local pose estimation in 10-second segments, and a revisit metric with "departure gating + valid-frame gating + off-view control." The authors evaluate 17 open-source interactive world models and find three kinds of problems invisible to minute-level evaluation: nearly half the models hit their native length limit within a few minutes, and after a restart the old scene is basically unrecoverable; among the 9 models that can generate continuously for an hour, 6 show significantly rising turning error in later stages; and spatial memory in all models decays rapidly with the revisit interval, with the strongest, WorldCrafter, achieving an 82.5% revisit success rate within 2 minutes but only 19.4% beyond 10 minutes.

</details>

**SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05210_slides.en.pdf?v=de64501130cc846a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05210_slides.pdf?v=f506e8839f018e94>) · [arXiv](<https://arxiv.org/abs/2612.05210>) · Code · [HF](<https://huggingface.co/papers/2612.05210>)

<details>
<summary>Summary</summary>

SpecWAM adds a single-block draft network with only 3.3M LoRA parameters outside a frozen world action model (WAM): it reads the teacher's cached video KV and outputs an entire action chunk in one forward pass. The draft is then given light noise (sigma=0.2) and heavy noise (sigma=0.8) separately, and each takes one step within the same batched teacher call: if the score is low, the "light correction" version is executed; if the score is high, the "redraw" version is executed. This way each request needs only 1 teacher call, while the success rate matches the 10-step teacher; training takes less than 1 GPU-hour, and combined with a bit-exact execution engine, end-to-end speedup reaches up to 23.7x.

</details>

**From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05163_slides.en.pdf?v=b17ecc5c5aea4907>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05163_slides.pdf?v=48242f5d3dd4e3b3>) · [arXiv](<https://arxiv.org/abs/2612.05163>) · Code · [HF](<https://huggingface.co/papers/2612.05163>)

<details>
<summary>Summary</summary>

EviPilot lets a VLM call perception and geometry tools by writing code in a persistent Python workspace. It is first given a cold-start SFT on teacher trajectories and then trained with GRPO, and the training data consists only of static visual question answering (fixed input images, verifiable answers). The learned evidence-use strategy of "when to gather evidence, how to compose tools, and how to fix errors" transfers to closed-loop embodied execution without any simulator rollouts at all: the average score across 12 visual benchmarks goes from 61.05 to 73.44, VIGIL Score from 30.2 to 50.5, EB-ALF success rate from 50.7 to 70.7, and EB-HAB from 46.0 to 63.7.

</details>

**InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04415_slides.en.pdf?v=4ce35223054a6822>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.04415_slides.pdf?v=083960a9b8c52c8f>) · [arXiv](<https://arxiv.org/abs/2612.04415>) · [Code](<https://github.com/InSync-robotics/InSync>) · [HF](<https://huggingface.co/papers/2612.04415>)

<details>
<summary>Summary</summary>

\*\*InSync adds, on top of GRPO, a rule-based "world-state verifier" used only during training. It identifies, turn by turn, instructions issued by the VLM planner that contradict the true world state (such as "pick up" when already holding something, or "put down" when the hand is empty), and assigns the penalty only to the turn where the error occurred. The resulting 4B planner is clearly stronger than GRPO/GiGPO across three kinds of low-level executors, symbolic skills, VLA (pi0.5), and WAM (Cosmos3), and transfers zero-shot to unseen environments, tasks, and low-level policies.\*\*

</details>

**Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-Ω**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03699_slides.en.pdf?v=3cacbeec7f3827f2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03699_slides.pdf?v=55535a8fd1a705f7>) · [arXiv](<https://arxiv.org/abs/2612.03699>) · [Code](<https://github.com/shamangary/lpegs>) · [HF](<https://huggingface.co/papers/2612.03699>)

<details>
<summary>Summary</summary>

The VGGT-Ω backbone is frozen and only about 0.2M parameters are trained (0.018% of the backbone): first, SE-style channel amplification/suppression is applied to each token; then the token differences between the two images are pooled; finally, a scalar scoring head outputs the similarity, trained with InfoNCE. The resulting LPEGS is insensitive to viewpoint and lighting, but sensitive to changes in robot/object state. On DROID, zero-shot cross-view state retrieval reaches a Recall@1 of 40.85%, versus 14.15% for RoMa-Ω (about 2.9 times higher); it can also identify failures in videos generated by Cosmos 3 where "the background is correct but the robot arm falls apart."

</details>

**Complete3D: Unified 3D Scene Reconstruction and Completion**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03578_slides.en.pdf?v=2244bc61952e32ca>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03578_slides.pdf?v=d1d41703a13d4a82>) · [arXiv](<https://arxiv.org/abs/2612.03578>) · [Code](<https://github.com/Ziruiwang409/Complete3D>) · [HF](<https://huggingface.co/papers/2612.03578>)

<details>
<summary>Summary</summary>

Complete3D adds three things to the generative scene reconstruction model GenRecon (based on TRELLIS.2): it uses point clouds and observation rays to distinguish "seen surfaces / seen empty space / unseen regions" as conditioning; it applies a "fidelity" loss only in observed regions and in the decoded space; and it uses a teacher model with more observations to produce pseudo-labels for real scans. In this way, the model completes missing parts without altering observed geometry. With 8 views, CD in observed regions drops by 22.6% on ScanNet++ and by 44.4% on Replica; recall in unobserved regions improves by about 7 percentage points on each. The reconstructed scenes can be used directly for point-goal navigation simulation.

</details>

**USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03411_slides.en.pdf?v=5b51bcb98ffb0eb5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03411_slides.pdf?v=d4dd804aeb841ad8>) · [arXiv](<https://arxiv.org/abs/2612.03411>) · [Code](<https://github.com/NVlabs/USDCraft>) · [HF](<https://huggingface.co/papers/2612.03411>)

<details>
<summary>Summary</summary>

USDCraft v2 has a coding agent write "physics-typed" part programs: each part is labeled as a rigid body, rod, shell, or volume, and the coupling between parts is written out explicitly. It also uses a self-improvement loop that writes failure fixes discovered in simulation back into the harness shared by all objects (stability rules, simulation-free checks, in-simulation checks), rather than fixing only the current asset. The result is that, without running any simulation during generation, it produces Isaac Sim assets of everyday mixed-material objects: on DailyAct's deformable objects the action success rate is 90.0% (the previous best method reached 50.1%), and policies trained on these assets transfer to real robots with zero real-world data, achieving success rates of 65%-85%.

</details>

**Rethinking Active Perception with Passive VLMs**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03306_slides.en.pdf?v=6aeb215fc9f5e729>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03306_slides.pdf?v=657f77b255fbe6fc>) · [arXiv](<https://arxiv.org/abs/2612.03306>) · [Code](<https://github.com/Leesangoh/rethinking-active-perception-code>) · [HF](<https://huggingface.co/papers/2612.03306>)

<details>
<summary>Summary</summary>

Without any active-perception training and without attaching an external exploration module, the authors let a frozen VLM choose cameras and interaction actions on its own. The approach requires it, at each step, to write out "what evidence is missing," predict "what this action will let me see," and then "review against the actual view." With extended reasoning, this lets Qwen3.8-27B reach 72.8% macro-average accuracy on the 17 tasks of ESI-Bench, only 0.7 points short of the 73.5% the same model achieves when given oracle viewpoints, and on held-out scenes it beats the strongest of five specially designed exploration baselines by 11.2 points. In other words, the premise that "VLMs can see but cannot search" largely does not hold.

</details>

**EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03276_slides.en.pdf?v=6a102b93e420a0f6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03276_slides.pdf?v=fddab4041f37b32b>) · [arXiv](<https://arxiv.org/abs/2612.03276>) · Code · [HF](<https://huggingface.co/papers/2612.03276>)

<details>
<summary>Summary</summary>

\*\*EmbodiEvo organizes an embodied agent's experience into a compositional experience graph (CEG) with "states as nodes and experiences as edges": during execution, it stitches together experiences from different tasks along the path from the current state to the goal state, and after each batch of tasks, it jointly modifies nodes and edges based on execution trajectories and feedback on "how well an experience worked after being used," so that the experiences themselves and the relationships between them evolve together. With model parameters completely untouched, held-out task success rates on EB-Habitat / EB-ALFRED / EmbodiedCLBench reach 75.7% / 79.0% / 51.0%, which are 9.0 / 5.7 / 10.0 percentage points higher than the strongest baseline.\*\*

</details>

**PhysGenHOI: Physics-Conditioned Hand-Object Interaction Video Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02329_slides.en.pdf?v=49606b3c03263082>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02329_slides.pdf?v=42037bfbb96fa4e4>) · [arXiv](<https://arxiv.org/abs/2612.02329>) · Code · [HF](<https://huggingface.co/papers/2612.02329>)

<details>
<summary>Summary</summary>

\*\*Instead of letting the video model "guess" how an object will move on its own, PhysGenHOI first uses an LLM agent to write MuJoCo physics programs that compute the object's response, then retrieves matching hand motions from a motion-capture library, and combines the two into a "PhysState". The PhysState is rendered into a proxy video and compiled into a prompt, which are used to drive a pretrained video model; finally, a lightweight adapter is fine-tuned with a reward based on physical measurements (DiffusionNFT). In this way, the same hand motion under different conditions of mass, friction, elasticity, and so on can produce hand–object interaction videos that are genuinely physically different.\*\*

</details>

**What and Where: Side-Decoupled Language-Image Pre-Training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02243_slides.en.pdf?v=1d3e004800f62865>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02243_slides.pdf?v=08936d4dee3d3866>) · [arXiv](<https://arxiv.org/abs/2612.02243>) · [Code](<https://github.com/hku-sail/SdLIP>) · [HF](<https://huggingface.co/papers/2612.02243>)

<details>
<summary>Summary</summary>

SdLIP adds 32 learnable "composer tokens" to the DINOv3-L encoder and has them learn semantics ("what") only through captioning via a frozen Qwen3-0.6B, while patch tokens pass through a shallow projector and are aligned to frozen DINOv3 features with an l1 loss to preserve spatial ability ("where"). As a result, a single encoder essentially matches SigLIP2 on general VQA (59.0 vs 59.3), slightly exceeds DINOv3 on dense prediction, and outperforms all compared encoders on spatial intelligence and robot manipulation (LIBERO 93.3%, CALVIN 3.86).

</details>

**KnowinAgent-for-RoboDojo Technical Report**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01893_slides.en.pdf?v=c2cb80e2ec2754d1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01893_slides.pdf?v=2fd42b49f2bdde40>) · [arXiv](<https://arxiv.org/abs/2612.01893>) · [Code](<https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo>) · [HF](<https://huggingface.co/papers/2612.01893>)

<details>
<summary>Summary</summary>

\*\*KARD trains no models and uses no human demonstrations. It wraps a fixed coding VLM in a "shell" (harness) that separates reusable task procedures and verification rules from scene geometry measured online in each episode: task procedures and verification are distilled into frozen skills from about 2 practice runs, scene geometry is measured on the spot using an active wrist camera plus multi-view triangulation, and execution is planned according to a step budget. With this design, it achieves 87.60/100 on the RoboDojo bimanual benchmark (local evaluation) and transfers to RoboTwin 2.0 (95.0%), open-source models, and real robots.\*\*

</details>

**PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00725_slides.en.pdf?v=f9526e2f79865682>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00725_slides.pdf?v=a6e3736cc11ff014>) · [arXiv](<https://arxiv.org/abs/2612.00725>) · [Code](<https://github.com/r1234chen/PuzzleMixEscape>) · [HF](<https://huggingface.co/papers/2612.00725>)

<details>
<summary>Summary</summary>

PuzzleMixEscape uses 94 levels of 3D escape rooms to reveal a knowing-doing gap in multimodal large models: the same puzzles are solved 97.9% of the time in text form, but only 54.3% once the model enters the room; on the Hard tier the best escape rate is 9.1%, while humans reach 100%. The selective memory CoordMem raises the escape rate by 4.2 points.

</details>

**Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41695_slides.en.pdf?v=036e3108d0d920e6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41695_slides.pdf?v=afda7e21d29210a3>) · [arXiv](<https://arxiv.org/abs/2611.41695>) · [Code](<https://github.com/RunyuChen/Dynamics-Claw>) · [HF](<https://huggingface.co/papers/2611.41695>)

<details>
<summary>Summary</summary>

\*\*Dynamics-Claw trains no models. It organizes a set of frozen perception foundation models and a frozen VLM into two loops, "write" and "read": before a question arrives, it continuously organizes first-person streaming video into an "object-centric, event-annotated, validity-period-annotated" 4D state graph; when a question is asked, a VLM agent calls graph operators to retrieve, compute, and verify "the states that still hold at the time of the question." This achieves the highest overall scores on all three benchmarks, UCS-Bench, OVO-S-Bench, and Beyond3D (49.25 / 53.14 / 43.63), with the largest gains on objects that have left the field of view or have been moved.\*\*

</details>

**Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38866_slides.en.pdf?v=ec145d7f95e98cf1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.38866_slides.pdf?v=59dd16318b8ea7da>) · [arXiv](<https://arxiv.org/abs/2611.38866>) · [Code](<https://github.com/naver-ai/ReadPoint>) · [HF](<https://huggingface.co/papers/2611.38866>)

<details>
<summary>Summary</summary>

\*\*A VLM that writes coordinates as digits is itself a "pointing decision model": each axis has only 111 possible digit prefixes, all known in advance, so they can all be computed in a single forward pass using a tree-shaped attention mask, yielding an exact probability map over a 1000x1000 grid. Boxes are then trained as "sets containing the answer" (loss -log mu(A)), and a yes/no self-check labeled by the model's own probability mass is added. As a result, across 12 VLMs of 4B parameters or fewer, it is more accurate (+1.9 to 4.4 pp) and faster (1.4 to 4.3x) than "fine-tuning to write points," with fewer confident errors.\*\*

</details>

**Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34778_slides.en.pdf?v=5d9705bf0e3046c1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34778_slides.pdf?v=ad72ed99c135c949>) · [arXiv](<https://arxiv.org/abs/2611.34778>) · [Code](<https://github.com/google-research/x-as-policies>) · [HF](<https://huggingface.co/papers/2611.34778>)

<details>
<summary>Summary</summary>

\*\*This paper uses over 470,000 simulation rollouts (8 benchmarks, 267 tasks, 6 VLMs, 15 VLAs/WAMs) to systematically dissect the "policy harness" that connects VLMs and VLAs, and reaches one conclusion: there is no universally optimal form of harness; it must simultaneously match the VLM's code-writing ability and the VLA's control ability.\*\* Concretely, the VLM writes closed-loop Python policy code before testing and iteratively evolves it under failure feedback on the training set; at test time, the code dispatches actions per task to either the VLA or 3D motion primitives, and calls the VLM to rescue only when a failure signal appears. X-Harness, a reference solution assembled according to these principles, updates no model weights and improves base policies by up to +42.8 percentage points.

</details>

**Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.33145_slides.en.pdf?v=40da0cbb855da839>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.33145_slides.pdf?v=f816612885e9764a>) · [arXiv](<https://arxiv.org/abs/2611.33145>) · [Code](<https://github.com/dyfcalid/Lost-on-Campus>) · [HF](<https://huggingface.co/papers/2611.33145>)

<details>
<summary>Summary</summary>

The authors use 3D Gaussian Splatting to reconstruct a real outdoor campus environment that is large-scale, has RTK centimeter-level metric scale, and supports continuous navigation. On this environment, they combine closed-loop image-goal navigation and six diagnostic QA tasks automatically generated from navigation trajectories into a single benchmark. The tests show that the strongest model, Gemini-3-Flash, achieves only about 26% success in outdoor navigation at a 2.5 m threshold; all models commonly "reach the vicinity of the goal but fail to stop accurately"; and "spatial foresight" and "egocentric-to-allocentric (BEV) localization" are the main bottlenecks.

</details>

**Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.28177_slides.en.pdf?v=ce4489db2d3ecf0d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.28177_slides.pdf?v=ee9b9efe2d91e01a>) · [arXiv](<https://arxiv.org/abs/2611.28177>) · [Code](<https://github.com/w-poh/geosplit-navsim>) · [HF](<https://huggingface.co/papers/2611.28177>)

<details>
<summary>Summary</summary>

In NAVSIMv1, 89.6% of test scenes are less than 4 m away from some training scene. The authors construct a geographically disjoint split (geo split) for it, and then compare models trained on the two splits on the same set of scenes that neither was trained on. The result is that all sensor-based end-to-end models drop by 3.4–6.1 PDMS points, and the drop occurs almost entirely in "places where a vehicle in the original training set had driven before." In other words, part of existing end-to-end driving scores is actually testing the model's memorization of the test locations.

</details>

**LoongForge-Embodied: A Unified Framework for Training Heterogeneous Embodied Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.25460_slides.en.pdf?v=62d91e4fb0d339b9>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.25460_slides.pdf?v=4f0df7dd0fed4b05>) · [arXiv](<https://arxiv.org/abs/2611.25460>) · [Code](<https://github.com/baidu-baige/LoongForge>) · [HF](<https://huggingface.co/papers/2611.25460>)

<details>
<summary>Summary</summary>

\*\*Baidu uses a native PyTorch framework to connect 9 structurally diverse large embodied models (pi0.5, GR00T, X-VLA, Wall-OSS, FastWAM, LingBot-VA, DreamZero, Cosmos 3, etc.) to a single shared foundation for training, data, and evaluation. Each model is first profiled to identify its main bottlenecks, and then suitable techniques are selected and combined from a shared acceleration toolbox (compilation/CUDA Graph, operator fusion, FSDP scheduling, FP8 communication, data caching, etc.). In the end, end-to-end training is 1.47x-4.38x faster than each model's own open-source implementation, with loss curves and benchmark success rates essentially unchanged, and evaluation is also 4.1x-23.2x faster.\*\*

</details>

### December 2, 2026

**LeanWAM: Lean Imagination for Efficient World Action Model Training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02077_slides.en.pdf?v=2ea927fccf6e1606>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02077_slides.pdf?v=7bfc73578c992dab>) · [arXiv](<https://arxiv.org/abs/2612.02077>) · [Code](<https://github.com/Lexie-YU/LeanWAM>) · [HF](<https://huggingface.co/papers/2612.02077>)

<details>
<summary>Summary</summary>

LeanWAM lets the "future-frame tokens" in a world action model (WAM) participate in computation only in the \*\*first 2 layers and the last K−2 layers\*\* of the video backbone (5 out of 30 layers in total); the intermediate layers are skipped and the tokens are carried through unchanged, and at the end they read the observation representations that have already been fully refined. This change adds no parameters and does not alter the training objective, yet it reduces training FLOPs by up to \*\*2.04×\*\*, makes each training step about 1.9× faster, and saves about 1.7× in GPU memory. On LIBERO, RoboTwin 2.0, and real-robot tasks, success rates match or slightly exceed the full-depth baseline.

</details>

**RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02012_slides.en.pdf?v=aa996354dc3995bb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.02012_slides.pdf?v=cfa217640663d027>) · [arXiv](<https://arxiv.org/abs/2612.02012>) · [Code](<https://github.com/FudanCVL/RoboEscape>) · [HF](<https://huggingface.co/papers/2612.02012>)

<details>
<summary>Summary</summary>

RoboEscape composes PDDL-style "mechanism atoms" into multi-room escape rooms; each level is included only after it first passes a symbolic solver and is then actually completed in Isaac Sim by a reference controller. Using 100 levels generated this way, 11 vision-language models are tested, where the models must control a mobile manipulator via motor-level commands to escape the room: the best escape rate is 60% on single-room levels but only 18.8% on multi-room levels, and nearly all models fail completely at Hard/Pro difficulty. Failures mainly come from physical manipulation such as grasping, insertion, and rotation, objects falling to the floor, and irreversible dead ends caused by passing through one-way doors too early.

</details>

**Steering Policies with Emergent Registers**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01958_slides.en.pdf?v=fa0d086e95800ac3>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01958_slides.pdf?v=d3f69b9a92fb0ff8>) · [arXiv](<https://arxiv.org/abs/2612.01958>) · Code · [HF](<https://huggingface.co/papers/2612.01958>)

<details>
<summary>Summary</summary>

The authors find that the action tokens of VLAs concentrate a large amount of attention on "uninformative" image patches at fixed positions such as padding borders and image corners, and call these \*\*action registers\*\*. Based on this finding, they propose \*\*RegiSteer\*\*: given a desired Cartesian direction, a single backward pass adds a residual δ to these register tokens, which can push π0 / π0.5 / GR00T / OpenVLA / MolmoAct2 toward the desired direction with the weights completely frozen. "Where to go" is determined by external waypoints, while "how to grasp and how to place" is still handled by the VLA itself.

</details>

**PoolBot: A Humanoid Robot for Playing Complete Racks of Pool**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01696_slides.en.pdf?v=ab86826f030087b2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01696_slides.pdf?v=e3efcf3bf9fd60c7>) · [arXiv](<https://arxiv.org/abs/2612.01696>) · [Code](<https://github.com/Alice-in-oven/PoolBot>) · [HF](<https://huggingface.co/papers/2612.01696>)

<details>
<summary>Summary</summary>

PoolBot consists of three parts: an "execution-aware" shot planner that simultaneously decides which shot to take and where to stand; a goal-directed walking policy that can stop with millimeter-level precision; and a striking policy that learns an RL residual on top of a scripted cue-stroke motion. In simulation, it enables the Unitree G1 humanoid robot, for the first time, to walk around and play a complete rack of pool, clearing all 8 object balls in 79.1% of 512 unseen random layouts.

</details>

**OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01380_slides.en.pdf?v=ede6981a50decbc2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01380_slides.pdf?v=2a56179486e532ce>) · [arXiv](<https://arxiv.org/abs/2612.01380>) · Code · [HF](<https://huggingface.co/papers/2612.01380>)

<details>
<summary>Summary</summary>

While the robot builds a map as it moves, OnQue persistently stores only "a renderable 3D Gaussian map, keyframe poses, and image-level CLIP features," without pre-storing any object semantics. When a query arrives, it renders relevant views from the map, and three VLM agents, Node, Edge, and Review, build on the fly an object-relation graph (Q-Graph) that serves only this query to perform grounding, which is discarded after use. In a setting where all methods share the same Gaussian map, it achieves the highest accuracy on four 3D visual grounding benchmarks, as well as the lowest persistent storage, processing time, and GPU memory.

</details>

**Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01153_slides.en.pdf?v=384865e5a27de471>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01153_slides.pdf?v=d9ae5da9cf9b15b1>) · [arXiv](<https://arxiv.org/abs/2612.01153>) · [Code](<https://github.com/Fir-lat/VIMC>) · [HF](<https://huggingface.co/papers/2612.01153>)

<details>
<summary>Summary</summary>

\*\*Frozen vision encoder (DINOv3) features, the fraction of remaining steps, and a one-hot action are concatenated into one row of a table, with the label being the Monte Carlo return obtained directly after completing an episode; this is given to TabPFN 3.5, pretrained only on synthetic tables, for in-context regression, and actions are selected according to the predicted values (VIMC). The whole process performs no gradient updates and no Bellman-iteration relabeling. The paper further proposes VIMC-Pro, which groups samples by visual similarity and allocates context slots according to within-group prediction error; under an 8K-row context budget, it substantially alleviates the problem of FIFO being filled up with repeated failure experiences, with the largest gains on sparse-reward tasks.\*\*

</details>

**Contact-WAM: Unifying Geometry and Touch in World Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01086_slides.en.pdf?v=de89f72556db346b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.01086_slides.pdf?v=07936cd7ea27a2f0>) · [arXiv](<https://arxiv.org/abs/2612.01086>) · Code · [HF](<https://huggingface.co/papers/2612.01086>)

<details>
<summary>Summary</summary>

Contact-WAM is a 10.5B-parameter world action model (WAM) that, while generating actions, predicts future RGB, point maps (geometry), DINO semantics, and touch. Touch is handled by a separate tactile expert connected via Mixture of Transformers, and actions are output by a single-forward-pass ODE decoder. It covers all tasks with a single checkpoint, reaching 90.3% on UniVTAC and 77.1% on OpenViTac; real-robot USB / Ethernet cable insertion success rates are 90% / 80% (versus 23% / 13% for π0.5). Ablations show that geometry is responsible for alignment, while touch is responsible for post-contact correction and perception of material properties.

</details>

**Can VLMs Reason When to Stop for Human Safety?**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00917_slides.en.pdf?v=cb49824c99dffdce>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.00917_slides.pdf?v=7e49c27035056c17>) · [arXiv](<https://arxiv.org/abs/2612.00917>) · Code · [HF](<https://huggingface.co/papers/2612.00917>)

<details>
<summary>Summary</summary>

NVIDIA built the VESPER video benchmark, consisting of 458 Veo 3-generated videos that come in paired dangerous and safe versions. The scenario is that a person suddenly intrudes while a robot is executing a task, and the model must anticipate the risk before harm occurs and decide whether to stop or continue according to the priority "human safety ≻ instruction following." Of the 20 VLMs tested, the best geometric mean is only 68.5%. Whether a task description or safety principles are added, the models merely swing back and forth along the same "stop/continue" threshold: either they stop for everything or they stop for nothing. They do not truly reason by combining the video content with the priority between the two principles.

</details>

**RoMA: VLM as Universal Robot Policy via Environment Scaling**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41797_slides.en.pdf?v=618a413b2d534ac8>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41797_slides.pdf?v=f6b4512ec2a07181>) · [arXiv](<https://arxiv.org/abs/2611.41797>) · [Code](<https://github.com/vlm-as-policy/RoMA>) · [HF](<https://huggingface.co/papers/2611.41797>)

<details>
<summary>Summary</summary>

This paper has a VLM take on two roles at once: first, as a coding agent, it writes 5,000 SAPIEN simulation tasks, each with its own "verifiable success criterion check()"; second, Qwen3.8-27B is placed in these tasks for SFT+GRPO post-training, so that it outputs centimeter-level Cartesian primitive actions via "2D pixel localization + ray intersection using camera calibration parameters." No real-robot data or human demonstrations are used at any point in training, and the resulting RoMA-27B transfers zero-shot to MuJoCo (LIBERO-Pro 56.1%), Isaac Sim (RoboLab-120 39.3%, first overall), and a real PiPER robot arm (23/30).

</details>

**WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41757_slides.en.pdf?v=723ff8bd7078668f>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.41757_slides.pdf?v=1461b1680c9c1806>) · [arXiv](<https://arxiv.org/abs/2611.41757>) · [Code](<https://github.com/alibaba-damo-academy/WorldOlympiad>) · [HF](<https://huggingface.co/papers/2611.41757>)

<details>
<summary>Summary</summary>

WorldOlympiad 2.0 uses a self-evolving agent that "only fixes the evaluation infrastructure and does not touch the models or the scoring rules" to generate physically validated reference tasks and adapt them to the native interfaces of different world models; it also proposes Continuous Action Evaluation (CAE), which recovers 3D object trajectories from RGB video alone and then assigns two separate scores for "whether the path is correct" and "whether the timing is correct." Across 5 models and 2,500 rollouts in total, it reveals a phenomenon: GR00T has the highest visual score but the lowest trajectory score. In other words, good-looking visuals can mask severe action errors.

</details>

**EZCAM: Data, Benchmark, and Policy for Embodied Photography**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40699_slides.en.pdf?v=2755f3ee092466fd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40699_slides.pdf?v=097ae46c7fe775ab>) · [arXiv](<https://arxiv.org/abs/2611.40699>) · [Code](<https://github.com/SHAILAB-IPEC/EZCAM>) · [HF](<https://huggingface.co/papers/2611.40699>)

<details>
<summary>Summary</summary>

The paper defines "finding a camera position to take a good photo" as an \*\*embodied photography\*\* task: using only first-person RGB and its own executed actions, the agent outputs continuous 6-DoF camera motion in 3D space in closed loop to push up the aesthetic score. To this end, the authors build three things: 440,000 camera trajectories in which "the aesthetic score generally increases," an interactive 3DGS benchmark of 49 scenes, and a flow-matching DiT policy that predicts 32-step action chunks (EZCAM-Policy). This policy outperforms VLN-adapted baselines on multiple aesthetic scorers not used in training; in 1,590 blind tests, humans chose it 93.8% of the time against the best-performing baseline in each scene; it also transfers zero-shot to a real-time game engine and a DJI M30T drone.

</details>

**DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40556_slides.en.pdf?v=17ee47ca0d529e5a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.40556_slides.pdf?v=c5d38947c45375b2>) · [arXiv](<https://arxiv.org/abs/2611.40556>) · [Code](<https://github.com/XUjiayi777/DriveRender>) · [HF](<https://huggingface.co/papers/2611.40556>)

<details>
<summary>Summary</summary>

DriveRender first projects point clouds onto the target view as a geometric condition, and then adds posed reference frames, to constrain a pretrained video diffusion model (Wan2.1). After three stages, namely joint guidance distillation, progressive step halving, and "geometry-anchored" autoregressive rollout distillation, the model can generate driving video chunk by chunk along shifted novel trajectories with only 1–4 denoising steps, for up to about 60 seconds. Its image quality, consistency, and speed all surpass 3DGS/NeRF and existing diffusion-based NVS methods.

</details>

**Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35793_slides.en.pdf?v=e519e387a89c847a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35793_slides.pdf?v=58eb29fcd98ecce3>) · [arXiv](<https://arxiv.org/abs/2611.35793>) · Code · [HF](<https://huggingface.co/papers/2611.35793>)

<details>
<summary>Summary</summary>

\*\*Mem-TTT compresses visual and action history using a fast-weight short-window encoder operating on groups of 4 steps plus a K=4-ary recursive merge tree. The memory module is no longer trained end-to-end via the action loss, but is trained separately with self-supervised "recall of past VLM features and executed actions by timestamp." After training it is frozen, so the memory becomes a deterministic causal operator that can be cached offline, making each step of policy fine-tuning 7.1× faster. It plugs into GR00T N1.7 and π0.5 via near-zero-initialized gated adapters: RMBench rises from 23.4% to 79.9%, RoboMME from 18.3% to 34.7%, and the average over four real-robot bimanual dexterous-hand tasks from 33.5% to 77.8%.\*\*

</details>

**MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35688_slides.en.pdf?v=33b7168f7f329cb7>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.35688_slides.pdf?v=54197a2b9c0d4b61>) · [arXiv](<https://arxiv.org/abs/2611.35688>) · [Code](<https://github.com/jhq1234/MemJev>) · [HF](<https://huggingface.co/papers/2611.35688>)

<details>
<summary>Summary</summary>

MemJev compresses the robot's entire observation history into a \*\*fixed-size Gated DeltaNet recurrent state\*\*, then uses a "multiple-choice-style" decision VLM (an open-source vision-language variant of Jev) to \*\*score candidate subgoals and target objects in a single forward pass\*\*, handing the selected grounded subgoal to a \*\*fully frozen\*\* π0.5 low-level policy for execution. On the 16 tasks of RoboMME, it reaches an average success rate of 57.3%, compared with 42.5% for MemER and 33.8% for Qwen-VL subgoals under the same frozen policy; the median per-decision time is 158 ms, while both baselines exceed 1 s; moreover, the decision overhead does not grow as episodes get longer.

</details>

**A Simple Yet Effective Agent for Open-World Aerial Object Search**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34115_slides.en.pdf?v=4a5decf466aee46d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.34115_slides.pdf?v=3dc80ba0bf6f822e>) · [arXiv](<https://arxiv.org/abs/2611.34115>) · [Code](<https://github.com/beilu-zhuma/SimpleUAV>) · [HF](<https://huggingface.co/papers/2611.34115>)

<details>
<summary>Summary</summary>

SimpleUAV builds no map, learns no world model, and trains no policy; it uses only a frozen off-the-shelf VLM plus local depth geometry to run a closed loop of "Select → Fly Straight → Check &amp; Halt." On UAV-ON, its success rate is 41.61%, versus 23.80% for the strongest existing method; on AerialDojo-200K it is 11.98% versus 3.20%; when transferred to TravelUAV aerial VLN, its Full SR exceeds the strongest baseline by at least 19.66 points. What the paper aims to show is that complex spatial memory and prediction modules are not necessarily the bottleneck for this task.

</details>

**RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.23855_slides.en.pdf?v=d8888ad84a27539c>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.23855_slides.pdf?v=523a51d07f049f89>) · [arXiv](<https://arxiv.org/abs/2611.23855>) · [Code](<https://github.com/ghadinehme/RoboBuilder>) · [HF](<https://huggingface.co/papers/2611.23855>)

<details>
<summary>Summary</summary>

\*\*RoboBuilder is a robot hardware-software co-design benchmark in which "designs that pass in simulation must actually be built and run": four frontier coding agents use real building-block parts, motors, and one type of 3D-printed part to design robots and open-loop programs to cross 10 types of obstacles, each at 3 difficulty levels. The agents pass nearly all of the easy levels and even come up with mechanisms that the search baseline cannot find. But when the difficulty increases, or when a single robot is required to cross all obstacles, performance drops markedly. The sim-to-real gap is narrowed by "the agent learning the simulator from measurement data and real videos" and "redesigning after watching videos of its own failures": the real-world pass rate on L1/L2 first rises from 0% to 73%, and then to 93%.\*\*

</details>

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

**ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36517_slides.en.pdf?v=a78e38d9ba2a7153>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2611.36517_slides.pdf?v=16bef96315166e0b>) · [arXiv](<https://arxiv.org/abs/2611.36517>) · [Code](<https://github.com/OpenMOSS/MOSS-ZETA>) · [HF](<https://huggingface.co/papers/2611.36517>)

<details>
<summary>Summary</summary>

ZETA uses roughly 4,000 hours of human gamepad recordings to train Qwen3.5-9B into a policy model (System 1) that directly outputs gamepad commands at 5 Hz, with Kimi-K3 attached externally for stage planning and memory maintenance (System 2), plus dual-path inference that precisely reconstructs the KV cache and keeps latency under 200 ms. On 47 subtasks split out of 10 main-story missions in GTA V, its success rate is 66.0% (pass@1) / 80.9% (pass@5); across all 69 main-story missions and 394 subtasks, its single-attempt success rate is 60.7%.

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


Snapshot: 2026-12-31 (Asia/Shanghai). Ranked by current cumulative Hugging Face upvotes; updated with the daily publication.


### Last 7 Days


**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.en.pdf?v=59c097b1cdc33af6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.pdf?v=bf20402c21ae4ccd>) · [arXiv](<https://arxiv.org/abs/2612.41456>) · [Code](<https://github.com/H-EmbodVis/Uspace>) · [HF](<https://huggingface.co/papers/2612.41456>) · 101 HF upvotes

<details>
<summary>Summary</summary>

\*\*Uspace builds a "native" streaming multimodal large model on Qwen3.5: video is fed in causally, frame by frame, and the model decodes each frame's dense depth, camera pose, and scale directly from the LLM's own hidden states; the same states are also used to answer spatial questions and to decide when to speak. It requires no external 3D module. The 4B model matches the streaming reconstruction model CUT3R on camera pose and does better on video depth; it scores 74.2 on VSI-Bench and 96.1% answer-timing accuracy on Stream3D-Bench, at about 33 ms per frame.\*\*

</details>


**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.en.pdf?v=29f950025371b756>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.pdf?v=6abf9df39d569809>) · [arXiv](<https://arxiv.org/abs/2612.47164>) · [Code](<https://github.com/worv-ai/WoRV-0>) · [HF](<https://huggingface.co/papers/2612.47164>) · 91 HF upvotes

<details>
<summary>Summary</summary>

WoRV-0 uses memory, reasoning, and action data recorded step by step by simulated experts, together with the text-based action format Adaptive Keypose, to train a 9B model with supervised learning using only 401 H200 GPU hours, reaching 93.1% on RoboMME and 71.5% on LIBERO-PRO.

</details>


**Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45387_slides.en.pdf?v=353f0bbe57371035>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.45387_slides.pdf?v=ed4f4fe84118dd53>) · [arXiv](<https://arxiv.org/abs/2612.45387>) · [Code](<https://github.com/y-y-sheng/Look-Ahead-Together-Act-Locally>) · [HF](<https://huggingface.co/papers/2612.45387>) · 36 HF upvotes

<details>
<summary>Summary</summary>

\*\*Coordination and control are split into two parts: a shared VLM "brain" that sees the viewpoints of all robots is responsible only for predicting the scene a few steps ahead, trained by aligning with future 3D features extracted by a frozen VGGT, and it then outputs a dedicated guidance signal for each robot; each robot still uses its own single-robot policy (expert) to produce actions, reading this guidance through a zero-initialized cross-attention adapter. On six 2–4-robot tasks in RoboFactory, the average success rate is 86.8% (the best published baseline is 37.7%), and on RoboTwin 2.0 dual-arm tasks it is 73.5%. A single expert can be swapped out directly, without retraining the brain or the other experts.\*\*

</details>


**Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37610_slides.en.pdf?v=d5220bf3f3e4157d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37610_slides.pdf?v=108a089d6dd3b2d5>) · [arXiv](<https://arxiv.org/abs/2612.37610>) · Code · [HF](<https://huggingface.co/papers/2612.37610>) · 33 HF upvotes

<details>
<summary>Summary</summary>

\*\*This paper studies the problem of "when a user changes their mind midway by voice, the robot correctly completes the new task by continuing from the current state without resetting the environment." The authors present two contributions: first, the evaluation benchmark Talk2Switch, which distinguishes between "achieving the new goal" and "achieving it together with all constraints"; second, the framework SHINE, in which four role-specific LLM agents plus a time-indexed scene memory direct a VLA, fine-tuned via the RSI data pipeline, to carry out execution. On LIBERO-Goal-Switch, SHINE raises the instruction success rate of π0.5 from 9.74% to 73.57% (+63.83 percentage points); in voice interaction, its interaction success rate is 41.19 percentage points higher than the ASR+Agent baseline.\*\*

</details>


**MoRA-World: A World Robots Can Practice In**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40964_slides.en.pdf?v=f2e41a20018522fb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40964_slides.pdf?v=cd2424daf0e91c84>) · [arXiv](<https://arxiv.org/abs/2612.40964>) · [Code](<https://github.com/morphi-ai/MoRA-World>) · [HF](<https://huggingface.co/papers/2612.40964>) · 21 HF upvotes

<details>
<summary>Summary</summary>

\*\*MoRA-World builds a hybrid neural simulator in which a physics engine handles "geometry and contact" and a 33B video model fine-tuned on 5,175 hours of cross-embodiment manipulation video handles "making it look real." It is used for three things at once: real-time VR teleoperation at 24 fps; using OMP to expand 1 demonstration into multi-layout, photorealistic three-view training data (the average success rate across five real-robot tasks rises from 18% to 66%); and closed-loop policy evaluation (Pearson r = 0.98 between simulated and real-robot success rates across 10 conditions, MAE 3.7%).\*\*

</details>


**One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.en.pdf?v=e2a5c7d5ecc565c4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.pdf?v=e1cfab7f04e7d62a>) · [arXiv](<https://arxiv.org/abs/2612.43752>) · [Code](<https://github.com/Suchenl/ManyWorlds>) · [HF](<https://huggingface.co/papers/2612.43752>) · 21 HF upvotes

<details>
<summary>Summary</summary>

\*\*ManyWorlds uses a frozen video generation model (MiniMax-H3-turbo) to re-render the appearance of a single robot demonstration (changing the scene, lighting, materials, distractors, robot appearance, and objects), keeping the original actions as labels. It then compares each generated video against the original video at corresponding time steps (camera, robot keypoints, object trajectories, ghost arms, initial state, temporal artifacts, exposure, and whether the edit actually took effect), and keeps only the videos that pass these checks. In a human audit, this filtering reduced the proportion of "action-incompatible" videos from 23.9% to 3.3%; with the same number of variants per demonstration, the average success rate on RoboTwin rose from 29.2% with random selection to 38.3%. The authors also release 80,894 video-action pairs covering 25 embodiments.\*\*

</details>


**WAM Beats VLA on Most Tasks in a Controlled Comparison**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41454_slides.en.pdf?v=e0d8dd5765aece84>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41454_slides.pdf?v=f20ac74085f85e89>) · [arXiv](<https://arxiv.org/abs/2612.41454>) · [Code](<https://github.com/iPPLab/WAM-vs-VLA>) · [HF](<https://huggingface.co/papers/2612.41454>) · 16 HF upvotes

<details>
<summary>Summary</summary>

The authors attach structurally identical 638M flow-matching action experts, each trained from scratch, to two pretrained backbones of comparable scale (Qwen3-VL-8B and Wan2.2-TI2V-5B), and train them with the same data and training recipe. Under these strictly controlled conditions, the world action model W-WAM achieves higher overall success rates than the VLA model Q-VLA on all three benchmarks, LIBERO, RoboTwin, and RoboCasa, winning 62 of 114 tasks; the stronger the perturbation and the more data, the larger the lead. This advantage comes from video-prediction supervision during training: after the video loss is removed, W-WAM falls behind Q-VLA in all 6 settings.

</details>


**ChangeJEPA: Learning and Planning in the Space of Changes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.en.pdf?v=9a72c5f83020e09e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.pdf?v=4b7ea50ccbbaebe2>) · [arXiv](<https://arxiv.org/abs/2612.32781>) · [Code](<https://github.com/1e12Leon/ChangeJEPA>) · [HF](<https://huggingface.co/papers/2612.32781>) · 12 HF upvotes

<details>
<summary>Summary</summary>

\*\*ChangeJEPA makes a visual world model no longer predict future images or future embeddings; instead it predicts only a small number of geometric "change quantities" measured from RGB (displacement, rotation angle, apparent scale; 2-6 scalars per time span). During planning, it directly matches the "predicted change" against the "expected change from the current image to the goal image". Across four tasks, TwoRoom / PushT / Reacher / Cube, it achieves an average planning success rate of 97.81% (95.69% even with only 10% of the data), its predictor has less than 1% of LeWM's parameters, and its first planning is about 4x faster. The cost is that "which changes matter and how to measure them" is specified entirely by hand, using color and geometric rules.\*\*

</details>


**Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.en.pdf?v=82d705d285eb3efc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.pdf?v=a3ebe33185c6bcc6>) · [arXiv](<https://arxiv.org/abs/2612.40783>) · Code · [HF](<https://huggingface.co/papers/2612.40783>) · 12 HF upvotes

<details>
<summary>Summary</summary>

\*\*Obs2Act splits a robot agent's execution experience into two parts by function: strategic lessons are written into a text memory, while perceptual computations (3D geometry, contact judgments) are compiled into self-checking Python tools. It then uses a structured "blackboard" record, one per subtask, to perform failure attribution, deciding whether a given failure should be fixed by repairing a tool or by adding a lesson. The whole process does not update model parameters. After three rounds of evolution, the overall success rate across three real-robot tasks is 40 percentage points higher than the text-memory-only baseline RPent (93.3% vs 53.3%), with 44.3% fewer tokens amortized per success on average; the frozen tools still work when the camera viewpoint is changed, objects are moved, new tasks are introduced, or a more lightweight execution model is swapped in.\*\*

</details>


**VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.en.pdf?v=61635f03333e864e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.pdf?v=c90d81671487d6e6>) · [arXiv](<https://arxiv.org/abs/2612.48731>) · Code · [HF](<https://huggingface.co/papers/2612.48731>) · 12 HF upvotes

<details>
<summary>Summary</summary>

\*\*VisionCoder has a multimodal large model watch a video of object interaction and write the articulated 3D object as a MuJoCo MJCF simulation program. After the physics engine executes the program, rule-based rewards are given according to "whether it stands stably, whether the joints are correct, and how it moves when force is applied," and these rewards are then used for reinforcement learning. Training requires only 3D assets, with no human annotation, reference code, or robot data. The model, trained only on single-object reconstruction, transfers zero-shot to visual coding (37% lower Chamfer distance on 3DHarnessBench), tool-free spatial VQA (VSI +3.4pp, MMSI +2.5pp), and robot manipulation (RoboTwin 2.0 +5.2pp), while reducing reasoning tokens by up to 43%.\*\*

</details>


**Improving Generalist Policies via Contrastive Flow at Test-Time**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27445_slides.en.pdf?v=dde25edb79eba5b2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.27445_slides.pdf?v=27327918dbd2b783>) · [arXiv](<https://arxiv.org/abs/2612.27445>) · [Code](<https://github.com/dwipddalal/ContrastFlow>) · [HF](<https://huggingface.co/papers/2612.27445>) · 11 HF upvotes

<details>
<summary>Summary</summary>

\*\*The text-to-vision attention of generalist robot policies actually already "looks at the right places," but the actions do not follow through. At test time, ContrastFlow masks out these high-attention visual tokens so that the same frozen policy produces a "negative reference" velocity, and then, during flow-matching integration, amplifies the difference between the two velocity predictions "with/without this visual evidence." In this way, without any training and without external models, it makes the actions of 5 policies, including π0.5 and Cosmos3, better fit the current scene. On simulated OOD benchmarks, success rates improve by about 4–7 percentage points; on real-robot fine-alignment tasks, success rates more than double, with only a slight increase in inference latency.\*\*

</details>


**From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39800_slides.en.pdf?v=cd729888fa4d09a2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.39800_slides.pdf?v=eb483add6cd0099a>) · [arXiv](<https://arxiv.org/abs/2612.39800>) · Code · [HF](<https://huggingface.co/papers/2612.39800>) · 11 HF upvotes

<details>
<summary>Summary</summary>

\*\*This paper decomposes articulated objects into three levels, "fine-grained geometric components → rigid links → joints with dynamics parameters," and uses an autoregressive VLM to write these three levels as a code-like sequence generated in one go; training uses mixed supervision from 430,000 assets with only part annotations and 30,000 complete simulation assets. The generated results can be directly exported to USD/URDF and placed into Isaac Sim, and they lead on both geometry and joint metrics on PartNet-Mobility; after π0.5 is fine-tuned on simulation trajectories collected with them, it can also complete tasks such as opening and closing a microwave and closing a laptop on real objects.\*\*

</details>


### Last 30 Days


**Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.en.pdf?v=5ec2750f9f3ea7d1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.pdf?v=833b8c2013c4cddf>) · [arXiv](<https://arxiv.org/abs/2612.11222>) · [Code](<https://github.com/naver-ai/seoul-drive-model>) · [HF](<https://huggingface.co/papers/2612.11222>) · 128 HF upvotes

<details>
<summary>Summary</summary>

SDM turns Seoul's real lane-level maps, traffic signal data, and traffic flows into a traffic simulator, in which an LLM server agent writes natural-language "what if..." requests as executable programs, while LLM client agents drive the surrounding vehicles based only on local observations. A video diffusion model conditioned on both the simulation state and street-view imagery then renders the results as realistic street-scene videos from any vehicle at any moment. The paper also proposes Consensus Cache, which makes independently generated viewpoints look like the same world. As a result, a real-city world model no longer stops at "looking like" the city; "how" the traffic moves is also grounded in real data.

</details>


**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.en.pdf?v=223e9a4593a5994a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.pdf?v=a38745f46eecfdd9>) · [arXiv](<https://arxiv.org/abs/2612.17172>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2612.17172>) · 104 HF upvotes

<details>
<summary>Summary</summary>

\*\*PyRUA-Coder 1.0 no longer has the model write thousands of tokens of chain-of-thought before each action; instead, it directly writes Python code as the action, with only line-by-line "residual context comments" (RCR) embedded in the code. As a result, an open-source 27B model trained only in simulation (Qwen3.8-27B, SFT distillation + binary-reward GRPO) outperforms PEAR, a reasoning-based EEF agent of the same size, on all 5 simulation benchmarks, using 18-45x fewer tokens at about 1 second per turn (single RTX 4090 GPU); it reaches 57.1% on the unseen RoboTwin 2.0 (3.8 times the strongest VLA/WAM), and can zero-shot control an unseen real dual-arm Franka in real time.\*\*

</details>


**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.en.pdf?v=59c097b1cdc33af6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.pdf?v=bf20402c21ae4ccd>) · [arXiv](<https://arxiv.org/abs/2612.41456>) · [Code](<https://github.com/H-EmbodVis/Uspace>) · [HF](<https://huggingface.co/papers/2612.41456>) · 101 HF upvotes

<details>
<summary>Summary</summary>

\*\*Uspace builds a "native" streaming multimodal large model on Qwen3.5: video is fed in causally, frame by frame, and the model decodes each frame's dense depth, camera pose, and scale directly from the LLM's own hidden states; the same states are also used to answer spatial questions and to decide when to speak. It requires no external 3D module. The 4B model matches the streaming reconstruction model CUT3R on camera pose and does better on video depth; it scores 74.2 on VSI-Bench and 96.1% answer-timing accuracy on Stream3D-Bench, at about 33 ms per frame.\*\*

</details>


**Parallelizing Flows for One-Pass Action Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.en.pdf?v=7e5bc202a5cdf607>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.pdf?v=96f02bff9e5261fb>) · [arXiv](<https://arxiv.org/abs/2612.37079>) · [Code](<https://github.com/ky-ji/OneFlow>) · [HF](<https://huggingface.co/papers/2612.37079>) · 93 HF upvotes

<details>
<summary>Summary</summary>

\*\*OneFlow takes the process in flow-matching policies that originally "runs N denoising steps serially within one replanning" and spreads it "diagonally" across adjacent replannings: it maintains a rolling pipeline of N action chunks staggered across noise levels, and each replanning performs only one batched forward pass to advance all chunks by one step while simultaneously emitting one fully denoised action chunk. The whole method is training-free and does not modify the model; on FM policies, VLAs, and world action models, a single forward pass matches or even exceeds the success rate of multi-step denoising. Combined with a dedicated execution engine (OneFlow+), end-to-end action generation is up to 30× faster (GR00T N1.7 drops to 9.77 ms), and the real-robot hockey puck return rate rises from 6% to 66%.\*\*

</details>


**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.en.pdf?v=29f950025371b756>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.pdf?v=6abf9df39d569809>) · [arXiv](<https://arxiv.org/abs/2612.47164>) · [Code](<https://github.com/worv-ai/WoRV-0>) · [HF](<https://huggingface.co/papers/2612.47164>) · 91 HF upvotes

<details>
<summary>Summary</summary>

WoRV-0 uses memory, reasoning, and action data recorded step by step by simulated experts, together with the text-based action format Adaptive Keypose, to train a 9B model with supervised learning using only 401 H200 GPU hours, reaching 93.1% on RoboMME and 71.5% on LIBERO-PRO.

</details>


**From My Robot to Yours: Turning Local Experience into Transferable Robot Skills**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17072_slides.en.pdf?v=45bcfaa7a4af72d2>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17072_slides.pdf?v=36d4c077ea029f75>) · [arXiv](<https://arxiv.org/abs/2612.17072>) · Code · [HF](<https://huggingface.co/papers/2612.17072>) · 80 HF upvotes

<details>
<summary>Summary</summary>

\*\*OpenSauce lets coding agents distill the experience accumulated while getting a task working on one robot into platform-agnostic "task skills" (like recipes). A coding agent in another lab then uses an "environment MCP" that describes its local platform (like a kitchen) to rewrite the skill into a program that runs directly on its own robot. The entire process collects no demonstration data and trains no models. Across three types of transfer (sim-to-sim, sim-to-real, and real-to-real), test success rates rise from about 30–41% to 89–94%, and adaptation time drops by 33–47%. On cross-platform transfer, at an API cost of $0.88 it beats π0.5 / FastWAM, which required about $192 of GPU training.\*\*

</details>


**ArcheOne-3D: Grounding Any 3D Object in the Wild**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19038_slides.en.pdf?v=84776733c1ff1369>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.19038_slides.pdf?v=e367c75079c92dad>) · [arXiv](<https://arxiv.org/abs/2612.19038>) · [Code](<https://github.com/ArcheOne-AI/ArcheOne-3D>) · [HF](<https://huggingface.co/papers/2612.19038>) · 75 HF upvotes

<details>
<summary>Summary</summary>

The authors first build a monocular 3D grounding dataset with 858K images and 8.50M instructions, then perform full-parameter fine-tuning on Qwen3.5-4B to obtain ArcheOne-3D: it takes an image and a natural-language instruction (a depth map is optional) and, \*\*without any intermediate 2D step, directly outputs the metric 3D box of the referred object in the camera coordinate frame as text JSON\*\*. Across 7 categories of instruction tasks, it outperforms specialized 3D detectors and spatially aware MLLMs; using it to initialize a VLA raises the RoboTwin2.0 success rate by 4.2 percentage points.

</details>


**Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05701_slides.en.pdf?v=38a03f2c3526886b>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.05701_slides.pdf?v=9f21e3170c088243>) · [arXiv](<https://arxiv.org/abs/2612.05701>) · [Code](<https://github.com/Roban-AI/levels-of-embodied-intelligence>) · [HF](<https://huggingface.co/papers/2612.05701>) · 73 HF upvotes

<details>
<summary>Summary</summary>

The paper proposes LoEI, a six-level framework (L0 scripted -&gt; L5 improving learning itself), which separates "how many things a robot can do" (capability breadth) and "whether it can keep getting stronger from its own experience after deployment" (learning autonomy) into two independent dimensions for evaluation. Qualifying for higher levels requires a rigorous set of tests: held-out tasks, repeated measurements across multiple operating periods, matched controls, and recording of human assistance. Auditing 24 public systems against these tests, \*\*none\*\* could provide complete L3 evidence.

</details>


**ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28817_slides.en.pdf?v=d3a2860ced9d4203>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.28817_slides.pdf?v=a0a6b2804d376989>) · [arXiv](<https://arxiv.org/abs/2612.28817>) · [Code](<https://github.com/Tulirous/ARC-AGI-3D>) · [HF](<https://huggingface.co/papers/2612.28817>) · 71 HF upvotes

<details>
<summary>Summary</summary>

\*\*ARC-AGI-3D brings ARC-AGI-3-style "discovering the rules while interacting" into 12 physics-based everyday 3D scenes: each of the 48 tasks comes with one standard instruction and one abstract instruction, and the tasks are split into two control tracks, high-level and native. On the high-level track, the best agent system (GPT-6 Astra + VISTA) completes only 45.8% of tasks, versus 88.1% for humans on their first attempt; only 4 of 240 unexpected-event (L4) trials succeeded. The native track has so far only shown, via privileged-state replay, that 48/48 tasks are solvable, and there are no evaluation results yet for any autonomous policy.\*\*

</details>


**Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35514_slides.en.pdf?v=5774315b42b86980>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.35514_slides.pdf?v=c218f02f756779ba>) · [arXiv](<https://arxiv.org/abs/2612.35514>) · [Code](<https://github.com/amazon-far/SIMON-Agent>) · [HF](<https://huggingface.co/papers/2612.35514>) · 64 HF upvotes

<details>
<summary>Summary</summary>

\*\*SIMON has a coding agent (LLM) "write" 50 Hz humanoid whole-body motion reference trajectories in Python code, which are handed to a pretrained controller capable of world-frame tracking, HERO-S, for execution in physics; the agent compares the "planned trajectory" with the "actually executed trajectory" to identify the causes of failure and revises the code, then distills verified lessons and skills into plain-text context, and the entire process does not update any model weights. In simulation, starting from scratch (no motion priors, no walking policy), it solved 98.4% of 1,856 scenarios. Its skills can also be compiled into LLM-free data generators used to train vision-language planners that can be deployed on real robots; it can also learn by trial directly on a real G1 robot.\*\*

</details>


**Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18627_slides.en.pdf?v=5309ef0859b985af>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.18627_slides.pdf?v=91c28c95f09ae192>) · [arXiv](<https://arxiv.org/abs/2612.18627>) · [Code](<https://github.com/RLinf/RPent>) · [HF](<https://huggingface.co/papers/2612.18627>) · 60 HF upvotes

<details>
<summary>Summary</summary>

The authors first used GPT-6 Astra to survey "through what interface a VLM controls a robot," finding that an interface that is too weak introduces bias, while one that is too elaborate amplifies variance when training on small data; from this they settled on a "minimal-complete interface" with only 5 primitives. On this interface, using only about 6.6k simulated closed-loop trajectories and no CoT, they performed LoRA SFT on the open-source Qwen3.8-27B, paired with their in-house inference/cloud-edge system RUAInfer. The resulting Lento averages 52.44% across 10 simulation splits (GPT-6 Astra: 54.40%), transfers zero-shot to 3 real robots, and, with network overhead removed, achieves a single-step end-to-end latency of 0.89 s, more than 10x faster than Astra.

</details>


**USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03411_slides.en.pdf?v=5b51bcb98ffb0eb5>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.03411_slides.pdf?v=d4dd804aeb841ad8>) · [arXiv](<https://arxiv.org/abs/2612.03411>) · [Code](<https://github.com/NVlabs/USDCraft>) · [HF](<https://huggingface.co/papers/2612.03411>) · 51 HF upvotes

<details>
<summary>Summary</summary>

USDCraft v2 has a coding agent write "physics-typed" part programs: each part is labeled as a rigid body, rod, shell, or volume, and the coupling between parts is written out explicitly. It also uses a self-improvement loop that writes failure fixes discovered in simulation back into the harness shared by all objects (stability rules, simulation-free checks, in-simulation checks), rather than fixing only the current asset. The result is that, without running any simulation during generation, it produces Isaac Sim assets of everyday mixed-material objects: on DailyAct's deformable objects the action success rate is 90.0% (the previous best method reached 50.1%), and policies trained on these assets transfer to real robots with zero real-world data, achieving success rates of 65%-85%.

</details>


## Monthly Archive


- [December 2026](papers/2026-12.md) — 225 papers

- [November 2026](papers/2026-11.md) — 155 papers

## Contributors

- [Bojun Zou (BojunZou)](https://github.com/BojunZou)
- [Yuanhao Guo (guoyuanhao-git)](https://github.com/guoyuanhao-git)
- [Weihao Yu (yuweihao)](https://github.com/yuweihao)

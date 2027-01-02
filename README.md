# Embodied AI Daily Papers

Website: [Embodied AI Daily Papers](https://ipplab.github.io/embodied-ai-daily-papers/)

Daily embodied AI papers from Hugging Face, with paper summaries and reading slides.

- **Daily papers:** Browse weekly on the website or by month below; expand a summary to read more.
- **Popular papers:** Papers featured in the last 7 or 30 days, ranked by cumulative Hugging Face upvotes, with up to 12 papers per period.
- **Paper links:** English and Chinese slides, the arXiv paper, author code when available, and the Hugging Face discussion.

## Daily Papers — January 2027


Dates refer to the first Hugging Face daily listing. Each paper appears once in the monthly archive.


### January 1, 2027

**DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51192_slides.en.pdf?v=092a7e330da5106a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51192_slides.pdf?v=27847c749d3e78ed>) · [arXiv](<https://arxiv.org/abs/2612.51192>) · [Code](<https://github.com/jyzhang1208/DreamOne>) · [HF](<https://huggingface.co/papers/2612.51192>)

<details>
<summary>Summary</summary>

DreamOne lets a unified world-action model (unified WAM) "dream" on its own for tasks it has never seen: it first generates a large number of future videos, then uses its own video understanding ability to pick out the successful ones, and finally performs test-time fine-tuning \*\*using only these videos (no action labels, no real-robot interaction)\*\*. On LIBERO-OOD, Cosmos3-Nano's average success rate rises from 5.0% to 38.3% (two iterations); on unseen tasks with a real Franka, it rises from 29.1% to 69.1%. The paper therefore argues that "teaching the model to imagine the correct videos" by itself can bring better action generalization.

</details>

**It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51119_slides.en.pdf?v=cc1b8d142423d44d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51119_slides.pdf?v=2fff8b98b124b125>) · [arXiv](<https://arxiv.org/abs/2612.51119>) · [Code](<https://github.com/wozengyi/RoboITT>) · [HF](<https://huggingface.co/papers/2612.51119>)

<details>
<summary>Summary</summary>

RoboITT replays each failure recording of a VLA policy and takes over at two moments: before the error occurs (proactive, teaching "prevention") and right as the error appears (reactive, teaching "recovery"). The takeover agent is a frozen policy or a state-aware program in simulation, and a frozen policy or a human on the real robot. During training, the replayed prefix and local defects are masked out so that only the valid correction segments are supervised, and the model is then iteratively fine-tuned together with the original demonstrations and historical corrections. After two rounds, π0.5 on the 50 tasks of RoboTwin 2.0 rises from 70.68%/43.74% (Clean/Random) to 83.28%/57.14%, and the average success rate on 5 real-robot tasks rises from 14% to 84%.

</details>

**Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.47935_slides.en.pdf?v=61df2c2135618fbd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.47935_slides.pdf?v=2f777cd83924fa77>) · [arXiv](<https://arxiv.org/abs/2612.47935>) · Code · [HF](<https://huggingface.co/papers/2612.47935>)

<details>
<summary>Summary</summary>

Reflex-RUA has a frontier VLM handle only planning, while routine manipulation is delegated to the world-action model ReflexWAM; difficult cases are taken over by the VLM via 3D waypoints, and two local small models are used to reduce calls. On RoboDojo it achieves an 80.1% success rate across five dimensions, at a cost 31.9% lower than HexaShell, but it still lags behind in precision on four dimensions.

</details>

**Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.36489_slides.en.pdf?v=b9a68109d21b7666>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.36489_slides.pdf?v=6a0eeb4e3c183b8b>) · [arXiv](<https://arxiv.org/abs/2612.36489>) · Code · [HF](<https://huggingface.co/papers/2612.36489>)

<details>
<summary>Summary</summary>

\*\*Many demonstrations labeled "successful" in datasets only succeeded by luck: they fail if the object is slightly heavier or the friction changes slightly. Before training a policy, the authors replay each demonstration in closed loop under randomized mass × friction conditions and compute a physical robustness score S to give the data a "health check"; they then use the "human-source lineage" of MimicGen-style generators to choose, for each flagged demonstration, whether to "reuse the original source" or "switch the source", regenerate it in place, and re-check it. On Square–IIWA, this pipeline raises the success rate of the BC policy under physical perturbations from 58.0% to 80.3%.\*\*

</details>


## Popular Papers


Snapshot: 2027-01-02 (Asia/Shanghai). Ranked by current cumulative Hugging Face upvotes; updated with the daily publication.


### Last 7 Days


**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.en.pdf?v=29f950025371b756>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.pdf?v=6abf9df39d569809>) · [arXiv](<https://arxiv.org/abs/2612.47164>) · [Code](<https://github.com/worv-ai/WoRV-0>) · [HF](<https://huggingface.co/papers/2612.47164>) · 120 HF upvotes

<details>
<summary>Summary</summary>

WoRV-0 uses memory, reasoning, and action data recorded step by step by simulated experts, together with the text-based action format Adaptive Keypose, to train a 9B model with supervised learning using only 401 H200 GPU hours, reaching 93.1% on RoboMME and 71.5% on LIBERO-PRO.

</details>


**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.en.pdf?v=59c097b1cdc33af6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.pdf?v=bf20402c21ae4ccd>) · [arXiv](<https://arxiv.org/abs/2612.41456>) · [Code](<https://github.com/H-EmbodVis/Uspace>) · [HF](<https://huggingface.co/papers/2612.41456>) · 114 HF upvotes

<details>
<summary>Summary</summary>

\*\*Uspace builds a "native" streaming multimodal large model on Qwen3.5: video is fed in causally, frame by frame, and the model decodes each frame's dense depth, camera pose, and scale directly from the LLM's own hidden states; the same states are also used to answer spatial questions and to decide when to speak. It requires no external 3D module. The 4B model matches the streaming reconstruction model CUT3R on camera pose and does better on video depth; it scores 74.2 on VSI-Bench and 96.1% answer-timing accuracy on Stream3D-Bench, at about 33 ms per frame.\*\*

</details>


**DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51192_slides.en.pdf?v=092a7e330da5106a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51192_slides.pdf?v=27847c749d3e78ed>) · [arXiv](<https://arxiv.org/abs/2612.51192>) · [Code](<https://github.com/jyzhang1208/DreamOne>) · [HF](<https://huggingface.co/papers/2612.51192>) · 40 HF upvotes

<details>
<summary>Summary</summary>

DreamOne lets a unified world-action model (unified WAM) "dream" on its own for tasks it has never seen: it first generates a large number of future videos, then uses its own video understanding ability to pick out the successful ones, and finally performs test-time fine-tuning \*\*using only these videos (no action labels, no real-robot interaction)\*\*. On LIBERO-OOD, Cosmos3-Nano's average success rate rises from 5.0% to 38.3% (two iterations); on unseen tasks with a real Franka, it rises from 29.1% to 69.1%. The paper therefore argues that "teaching the model to imagine the correct videos" by itself can bring better action generalization.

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


**It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51119_slides.en.pdf?v=cc1b8d142423d44d>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.51119_slides.pdf?v=2fff8b98b124b125>) · [arXiv](<https://arxiv.org/abs/2612.51119>) · [Code](<https://github.com/wozengyi/RoboITT>) · [HF](<https://huggingface.co/papers/2612.51119>) · 22 HF upvotes

<details>
<summary>Summary</summary>

RoboITT replays each failure recording of a VLA policy and takes over at two moments: before the error occurs (proactive, teaching "prevention") and right as the error appears (reactive, teaching "recovery"). The takeover agent is a frozen policy or a state-aware program in simulation, and a frozen policy or a human on the real robot. During training, the replayed prefix and local defects are masked out so that only the valid correction segments are supervised, and the model is then iteratively fine-tuned together with the original demonstrations and historical corrections. After two rounds, π0.5 on the 50 tasks of RoboTwin 2.0 rises from 70.68%/43.74% (Clean/Random) to 83.28%/57.14%, and the average success rate on 5 real-robot tasks rises from 14% to 84%.

</details>


**One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.en.pdf?v=e2a5c7d5ecc565c4>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.43752_slides.pdf?v=e1cfab7f04e7d62a>) · [arXiv](<https://arxiv.org/abs/2612.43752>) · [Code](<https://github.com/Suchenl/ManyWorlds>) · [HF](<https://huggingface.co/papers/2612.43752>) · 21 HF upvotes

<details>
<summary>Summary</summary>

\*\*ManyWorlds uses a frozen video generation model (MiniMax-H3-turbo) to re-render the appearance of a single robot demonstration (changing the scene, lighting, materials, distractors, robot appearance, and objects), keeping the original actions as labels. It then compares each generated video against the original video at corresponding time steps (camera, robot keypoints, object trajectories, ghost arms, initial state, temporal artifacts, exposure, and whether the edit actually took effect), and keeps only the videos that pass these checks. In a human audit, this filtering reduced the proportion of "action-incompatible" videos from 23.9% to 3.3%; with the same number of variants per demonstration, the average success rate on RoboTwin rose from 29.2% with random selection to 38.3%. The authors also release 80,894 video-action pairs covering 25 embodiments.\*\*

</details>


**VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.en.pdf?v=61635f03333e864e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.48731_slides.pdf?v=c90d81671487d6e6>) · [arXiv](<https://arxiv.org/abs/2612.48731>) · Code · [HF](<https://huggingface.co/papers/2612.48731>) · 15 HF upvotes

<details>
<summary>Summary</summary>

\*\*VisionCoder has a multimodal large model watch a video of object interaction and write the articulated 3D object as a MuJoCo MJCF simulation program. After the physics engine executes the program, rule-based rewards are given according to "whether it stands stably, whether the joints are correct, and how it moves when force is applied," and these rewards are then used for reinforcement learning. Training requires only 3D assets, with no human annotation, reference code, or robot data. The model, trained only on single-object reconstruction, transfers zero-shot to visual coding (37% lower Chamfer distance on 3DHarnessBench), tool-free spatial VQA (VSI +3.4pp, MMSI +2.5pp), and robot manipulation (RoboTwin 2.0 +5.2pp), while reducing reasoning tokens by up to 43%.\*\*

</details>


**ChangeJEPA: Learning and Planning in the Space of Changes**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.en.pdf?v=9a72c5f83020e09e>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.32781_slides.pdf?v=4b7ea50ccbbaebe2>) · [arXiv](<https://arxiv.org/abs/2612.32781>) · [Code](<https://github.com/1e12Leon/ChangeJEPA>) · [HF](<https://huggingface.co/papers/2612.32781>) · 13 HF upvotes

<details>
<summary>Summary</summary>

\*\*ChangeJEPA makes a visual world model no longer predict future images or future embeddings; instead it predicts only a small number of geometric "change quantities" measured from RGB (displacement, rotation angle, apparent scale; 2-6 scalars per time span). During planning, it directly matches the "predicted change" against the "expected change from the current image to the goal image". Across four tasks, TwoRoom / PushT / Reacher / Cube, it achieves an average planning success rate of 97.81% (95.69% even with only 10% of the data), its predictor has less than 1% of LeWM's parameters, and its first planning is about 4x faster. The cost is that "which changes matter and how to measure them" is specified entirely by hand, using color and geometric rules.\*\*

</details>


**Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.47935_slides.en.pdf?v=61df2c2135618fbd>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2027-01/pdfs/2612.47935_slides.pdf?v=2f777cd83924fa77>) · [arXiv](<https://arxiv.org/abs/2612.47935>) · Code · [HF](<https://huggingface.co/papers/2612.47935>) · 13 HF upvotes

<details>
<summary>Summary</summary>

Reflex-RUA has a frontier VLM handle only planning, while routine manipulation is delegated to the world-action model ReflexWAM; difficult cases are taken over by the VLM via 3D waypoints, and two local small models are used to reduce calls. On RoboDojo it achieves an 80.1% success rate across five dimensions, at a cost 31.9% lower than HexaShell, but it still lags behind in precision on four dimensions.

</details>


**Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.en.pdf?v=82d705d285eb3efc>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.40783_slides.pdf?v=a3ebe33185c6bcc6>) · [arXiv](<https://arxiv.org/abs/2612.40783>) · Code · [HF](<https://huggingface.co/papers/2612.40783>) · 12 HF upvotes

<details>
<summary>Summary</summary>

\*\*Obs2Act splits a robot agent's execution experience into two parts by function: strategic lessons are written into a text memory, while perceptual computations (3D geometry, contact judgments) are compiled into self-checking Python tools. It then uses a structured "blackboard" record, one per subtask, to perform failure attribution, deciding whether a given failure should be fixed by repairing a tool or by adding a lesson. The whole process does not update model parameters. After three rounds of evolution, the overall success rate across three real-robot tasks is 40 percentage points higher than the text-memory-only baseline RPent (93.3% vs 53.3%), with 44.3% fewer tokens amortized per success on average; the frozen tools still work when the camera viewpoint is changed, objects are moved, new tasks are introduced, or a more lightweight execution model is swapped in.\*\*

</details>


**GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44628_slides.en.pdf?v=e037c5e0d398badb>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.44628_slides.pdf?v=4c203bd23ebf55b9>) · [arXiv](<https://arxiv.org/abs/2612.44628>) · Code · [HF](<https://huggingface.co/papers/2612.44628>) · 12 HF upvotes

<details>
<summary>Summary</summary>

Under binary terminal rewards, most GRPO rollout groups are either all successes or all failures, and neither provides a learning signal. GoodRUA addresses this problem with three techniques: it sorts training layouts into four buckets according to "how many wins in the most recent group" and dynamically allocates sampling quotas; on states where the student fails, it lets a teacher take over and provide corrective actions for distillation; and rollouts within the same group share the same set of visual augmentation parameters. Compared with Fast-RUA starting from the same initialization, the proportion of effective mixed groups rises from 17.9% to 51.0%, and training is 2.42x faster. Success rates on LIBERO / LIBERO-PRO / LIBERO-Plus reach 98.50% / 88.12% / 86.79%, respectively.

</details>


### Last 30 Days


**Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.en.pdf?v=5ec2750f9f3ea7d1>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.11222_slides.pdf?v=833b8c2013c4cddf>) · [arXiv](<https://arxiv.org/abs/2612.11222>) · [Code](<https://github.com/naver-ai/seoul-drive-model>) · [HF](<https://huggingface.co/papers/2612.11222>) · 128 HF upvotes

<details>
<summary>Summary</summary>

SDM turns Seoul's real lane-level maps, traffic signal data, and traffic flows into a traffic simulator, in which an LLM server agent writes natural-language "what if..." requests as executable programs, while LLM client agents drive the surrounding vehicles based only on local observations. A video diffusion model conditioned on both the simulation state and street-view imagery then renders the results as realistic street-scene videos from any vehicle at any moment. The paper also proposes Consensus Cache, which makes independently generated viewpoints look like the same world. As a result, a real-city world model no longer stops at "looking like" the city; "how" the traffic moves is also grounded in real data.

</details>


**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.en.pdf?v=29f950025371b756>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.47164_slides.pdf?v=6abf9df39d569809>) · [arXiv](<https://arxiv.org/abs/2612.47164>) · [Code](<https://github.com/worv-ai/WoRV-0>) · [HF](<https://huggingface.co/papers/2612.47164>) · 120 HF upvotes

<details>
<summary>Summary</summary>

WoRV-0 uses memory, reasoning, and action data recorded step by step by simulated experts, together with the text-based action format Adaptive Keypose, to train a 9B model with supervised learning using only 401 H200 GPU hours, reaching 93.1% on RoboMME and 71.5% on LIBERO-PRO.

</details>


**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.en.pdf?v=59c097b1cdc33af6>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.41456_slides.pdf?v=bf20402c21ae4ccd>) · [arXiv](<https://arxiv.org/abs/2612.41456>) · [Code](<https://github.com/H-EmbodVis/Uspace>) · [HF](<https://huggingface.co/papers/2612.41456>) · 114 HF upvotes

<details>
<summary>Summary</summary>

\*\*Uspace builds a "native" streaming multimodal large model on Qwen3.5: video is fed in causally, frame by frame, and the model decodes each frame's dense depth, camera pose, and scale directly from the LLM's own hidden states; the same states are also used to answer spatial questions and to decide when to speak. It requires no external 3D module. The 4B model matches the streaming reconstruction model CUT3R on camera pose and does better on video depth; it scores 74.2 on VSI-Bench and 96.1% answer-timing accuracy on Stream3D-Bench, at about 33 ms per frame.\*\*

</details>


**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.en.pdf?v=223e9a4593a5994a>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.17172_slides.pdf?v=a38745f46eecfdd9>) · [arXiv](<https://arxiv.org/abs/2612.17172>) · [Code](<https://github.com/DAGroup-PKU/PyRUA-Lean>) · [HF](<https://huggingface.co/papers/2612.17172>) · 111 HF upvotes

<details>
<summary>Summary</summary>

\*\*PyRUA-Coder 1.0 no longer has the model write thousands of tokens of chain-of-thought before each action; instead, it directly writes Python code as the action, with only line-by-line "residual context comments" (RCR) embedded in the code. As a result, an open-source 27B model trained only in simulation (Qwen3.8-27B, SFT distillation + binary-reward GRPO) outperforms PEAR, a reasoning-based EEF agent of the same size, on all 5 simulation benchmarks, using 18-45x fewer tokens at about 1 second per turn (single RTX 4090 GPU); it reaches 57.1% on the unseen RoboTwin 2.0 (3.8 times the strongest VLA/WAM), and can zero-shot control an unseen real dual-arm Franka in real time.\*\*

</details>


**Parallelizing Flows for One-Pass Action Generation**  
[Slides (EN)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.en.pdf?v=7e5bc202a5cdf607>) · [Slides (ZH)](<https://bjipppp.github.io/paper-pdfs-2026-12/pdfs/2612.37079_slides.pdf?v=96f02bff9e5261fb>) · [arXiv](<https://arxiv.org/abs/2612.37079>) · [Code](<https://github.com/ky-ji/OneFlow>) · [HF](<https://huggingface.co/papers/2612.37079>) · 106 HF upvotes

<details>
<summary>Summary</summary>

\*\*OneFlow takes the process in flow-matching policies that originally "runs N denoising steps serially within one replanning" and spreads it "diagonally" across adjacent replannings: it maintains a rolling pipeline of N action chunks staggered across noise levels, and each replanning performs only one batched forward pass to advance all chunks by one step while simultaneously emitting one fully denoised action chunk. The whole method is training-free and does not modify the model; on FM policies, VLAs, and world action models, a single forward pass matches or even exceeds the success rate of multi-step denoising. Combined with a dedicated execution engine (OneFlow+), end-to-end action generation is up to 30× faster (GR00T N1.7 drops to 9.77 ms), and the real-robot hockey puck return rate rises from 6% to 66%.\*\*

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


- [January 2027](papers/2027-01.md) — 4 papers

- [December 2026](papers/2026-12.md) — 228 papers

- [November 2026](papers/2026-11.md) — 155 papers

## Contributors

- [Bojun Zou (BojunZou)](https://github.com/BojunZou)
- [Yuanhao Guo (guoyuanhao-git)](https://github.com/guoyuanhao-git)
- [Weihao Yu (yuweihao)](https://github.com/yuweihao)

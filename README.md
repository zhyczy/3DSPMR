<div align="center">

# Vision to Geometry: 3D Spatial Memory for Sequential Embodied MLLM Reasoning and Exploration

**NeurIPS 2026**

Zhongyi Cai<sup>1</sup>\*, Yi Du<sup>2</sup>\*, Chen Wang<sup>2</sup>, Yu Kong<sup>1</sup>

<sup>1</sup>ACTION Lab, Michigan State University &nbsp;&nbsp; <sup>2</sup>SAIR Lab, University at Buffalo

[![arXiv](https://img.shields.io/badge/arXiv-2512.02458-b31b1b.svg)](https://arxiv.org/abs/2512.02458)
[![Paper](https://img.shields.io/badge/Paper-PDF-black.svg)](https://arxiv.org/pdf/2512.02458)
[![Project Page](https://img.shields.io/badge/Project%20Page-3DSPMR-1f6feb.svg)](https://zhyczy.github.io/3DSPMR_web/)


</div>

<p align="center">
  <img src="fig/teaser.jpg" width="100%" alt="3DSPMR solving three sequential EQA tasks in one apartment">
</p>

<p align="center"><em>Three sequential questions in one apartment. After answering in the kitchen, the agent reuses its
spatial memory to revisit two bathrooms it had passed but under-explored; for the third question it explores the study,
finds no bookshelf, and reports the task as infeasible instead of guessing.</em></p>

---

**TL;DR** — 3DSPMR is a 3D **SP**atial **M**emory **R**easoning framework that uses Field-of-View (FoV)
coverage as an explicit geometric prior, so that an embodied agent can reuse the spatial knowledge it
accumulated in earlier tasks and can tell when a task is simply *infeasible*. We also release
**SEER-Bench**, a Sequential Embodied Exploration and Reasoning Benchmark covering EQA and
multi-modal navigation, with both feasible and infeasible objectives.

## News

- **2026-09** — Accepted to **NeurIPS 2026**. 🎉🎉🎉
- **2026-09** — Code release in preparation; this repository is being organized and will be updated shortly.
- **2026-12** — The **full SEER-Bench EMN annotations** (60 scenes) are released under [`data/SEER_EMN/`](data/SEER_EMN/).
- **2026-09** — The **full SEER-Bench EQA annotations** (60 scenes) are released under [`data/SEER_EQA/`](data/SEER_EQA/).

## Outline

- Real deployments face **sequential tasks**: each new task follows the previous one, and some are **infeasible** (e.g., the object does not exist).
- Existing agents reset memory per goal or keep redundant/incomplete cues, answer prematurely from partial views, and re-explore endlessly on infeasible tasks.
- **Key idea:** use Field-of-View (FoV) coverage as an explicit geometric prior for memory, reasoning, and exploration.

## Repository status

Code is being cleaned up for release. Planned contents:

```
3DSPMR/
├── data/                 # SEER-Bench annotations
│   ├── SEER_EQA/         # full EQA track, one file per HM3DSem scene
│   └── SEER_EMN/         # full EMN track, one file per HM3DSem scene
├── fig/                  # figures used in this README
├── 3dspmr/               # TODO: unified spatial memory, Geo-Reasoning, Geo-Sem exploration
├── configs/              # TODO: scene lists, backbone / hyper-parameter configs
└── scripts/              # TODO: run EQA / EMN episodes, evaluation
```

| Item | Status |
|---|---|
| SEER-Bench EQA annotations (full, 60 scenes) | ✅ [`data/SEER_EQA/`](data/SEER_EQA/) |
| SEER-Bench EMN annotations (full, 60 scenes) | ✅ [`data/SEER_EMN/`](data/SEER_EMN/) |
| 3DSPMR implementation | 🚧 to be released |


## Data

### EQA — `data/SEER_EQA/<scene>.json`

The full SEER-Bench EQA annotations cover **60 HM3DSem scenes, 110 episodes and 554 questions**.
Each scene file contains one or two episodes. Each episode starts from a specified pose and
contains a sequence of five or six questions. The example below shows the structure of one episode.

```jsonc
{
  "question_id":     "00009-vLpv2VX547B_1",  // episode id
  "episode_history": "00009-vLpv2VX547B",    // HM3DSem scene
  "position":        [-1.66593, 0.0101, -1.71676],   // agent start position (Habitat world frame)
  "rotation":        [0.0, 0.60448, 0.0, 0.79662],   // agent start rotation (quaternion)
  "QA_list": [                                       // 5 or 6 questions in order
    {
      "question":      "How many brooms are there in the apartment?",
      "answer":        "2",
      "question_type": "Global Counting",    // "Unanswerable" marks an infeasible task
      "subtype":       "Global Counting",
      "frame_index":   46                    // optional: index of the annotation reference frame
    }
    // ... the questions of this episode, asked in order as one sequential chain
  ]
}
```

### EMN — `data/SEER_EMN/<scene>.json`

The full SEER-Bench EMN annotations, in GOAT-Bench episode format: **60 HM3DSem scenes, 599 episodes,
2995 navigation goals** (5 per episode; 1797 feasible, 1198 infeasible). Each file holds the episodes of one
scene plus the goal-viewpoint table they index into:

```jsonc
{
  "episodes": [
    {
      "episode_id":     0,
      "scene_id":       "hm3d/val//00877-4ok3usBNeis/4ok3usBNeis.basis.glb",
      "start_position": [2.6314, -0.53553, 3.47946],
      "start_rotation": [0, 0.03233, 0, -0.99948],
      "tasks": [
        // [category, modality, object_id, feasible]                  -- feasible task
        ["boiler", "description", "boiler_117", true],
        // [category, modality, object_id, feasible, infeasible_type] -- infeasible task
        ["unicorn_statue", "object", null, false, "non_existent_object"]
        // ... tasks are attempted in order, as one sequential chain
      ]
    }
  ],
  "goals": {
    // "<scene>.basis.glb_<category>" -> instances, each with its position and
    // the viewpoints (agent pose + IoU) that count as reaching the goal
    "4ok3usBNeis.basis.glb_freezer": [
      {
        "object_category": "freezer",
        "object_id":       "freezer_2",
        "position":        [1.13531, -0.21143, 5.9484],
        "view_points":     [{"agent_state": {"position": [...], "rotation": [...]}, "iou": 0.66337}]
      }
    ]
  }
}
```

Goal modalities are `object` / `description` / `image`, matching Fig. 10 of the paper:

| | Object | Description | Image | Total |
|---|---|---|---|---|
| Feasible | 638 | 593 | 566 | 1797 |
| Infeasible | 416 | 385 | 397 | 1198 |

Infeasible tasks carry the reason
they are impossible &mdash; `non_existent_object`, `modified_description` or `different_scene_image`: the object is
absent, the description does not match any instance, or the goal image comes from another scene.

Scene meshes are not redistributed here — HM3DSem must be obtained from its
[official release](https://aihabitat.org/datasets/hm3d-semantics/).

## Getting started

🚧 Installation, data preparation and run instructions will be added together with the code release.

## Citation

```bibtex
@inproceedings{cai2026vision,
  title     = {Vision to Geometry: 3D Spatial Memory for Sequential Embodied MLLM Reasoning and Exploration},
  author    = {Cai, Zhongyi and Du, Yi and Wang, Chen and Kong, Yu},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```

## Acknowledgements

SEER-Bench is built on [HM3DSem](https://aihabitat.org/datasets/hm3d-semantics/) and the
[Habitat](https://aihabitat.org/) simulator. We compare against [3D-Mem](https://github.com/UMass-Embodied-AGI/3D-Mem)
and the [GOAT-Bench](https://github.com/Ram81/goat-bench) baselines, and thank their authors for releasing
their code.

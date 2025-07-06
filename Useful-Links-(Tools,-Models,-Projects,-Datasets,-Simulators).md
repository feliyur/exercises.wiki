# Tools / Models / Paper Code

## Vision

| Name / Link                                       | Description                       | License    |
| ------------------------------------------------- | --------------------------------- | ---------- |
| [DepthAnything](https://arxiv.org/abs/2401.10891) | Monocular depth prediction        | Apache 2.0 |
| Segment Anything 2                                | Segmentation                      |            |
| https://timm.fast.ai/                             | Library of pytorch vision models. | Apache 2.0 |

## Video Generation

| Name / Link | Description        | License     |
| ----------- | ------------------ | ----------- |
| Sora        |                    |             |
| Veo         |                    |             |
| GAIA-2      | Driving simulation | proprietary |


## Automotive

| Name / Link                                     | Description                         | License |
| ----------------------------------------------- | ----------------------------------- | ------- |
| [Patchwork++](https://arxiv.org/pdf/2207.11919) | Segment ground in Lidar measurement | GPL-3.0 |


## Audio and Speech 

| Name / Link                                                           | Description     | License    |
| --------------------------------------------------------------------- | --------------- | ---------- |
| [CosyVoice 3](https://funaudiollm.github.io/)                         | Voice Synthesis | Apache 2.0 |
| F5-TTS                                                                | Voice Synthesis |            |
| Spark-TTS                                                             | Voice Synthesis |            |
| NVIDIA [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) | Text 2 speech   |            |
| [PlayDiffusion](https://huggingface.co/PlayHT/PlayDiffusion)          | Speech to text  |            |


## LLM Assistant Chat
| Name / Link | Description | License |
| ----------- | ----------- | ------- |
| ChatGPT     |             |         |
| Claude      |             |         |
| DeepSeek    |             |         |

## LLLms 

| Name / Link      | Description | License |
| ---------------- | ----------- | ------- |
| Gemini           |             |         |
| Gemini Diffusion |             |         |


## Coding LLM / Agents / Tools
| Name / Link                                    | Description     | License | Notes                |
| ---------------------------------------------- | --------------- | ------- | -------------------- |
| Github CoPilot                                 |                 |         |                      |
| Cursor                                         |                 |         |                      |
| Claude 4 Sonnet / Opus                         |                 |         |                      |
| Devstral                                       | Top open-source |         |                      |
| [Codestral](https://mistral.ai/news/codestral) |                 |         | Available on ollama. |


Mistral agents API
https://mistral.ai/news/agents-api


Model usage examples https://github.com/unslothai/notebooks

Auto web-surf agent https://huggingface.co/blog/Hcompany/holo1


## Robotics

| Name / Link | Description                                       | License |
| ----------- | ------------------------------------------------- | ------- |
| PyRoki      | Open-source python library for inverse kinematics |         |



# Tools

| Name / Link                                       | Description                                                                  | License                     |
| ------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------- |
| [latexify](https://pypi.org/project/latexify-py/) | Compile python code into latex formulae                                      | MIT                         |
| dacite                                            | Instantiates a dataclass object using a dictionary (apparently, recursively) | MIT                         |
| easydict, addict                                  | Attribute dict implementations in python                                     | LGPL-v3.0, MIT respectively |
| [Open3D][36]                                      | Library for visualization and manipulation of 3D data.                       | MIT                         |
| [Compiler Explorer](https://godbolt.org/)         | Compile and run C++ code online                                              |                             |
| [KDbg](https://www.kdbg.org/)                     | graphical debugging interface                                                | GPL-2.0                     |
| bagpy                                             | Load ROS bagfiles                                                            | MIT                         |
| [pygeodesy](https://pypi.org/project/pygeodesy/) | Geodesy utils  | MIT | 
| [json crack](https://github.com/AykutSarac/jsoncrack.com?utm_source=alphasignal&utm_campaign=2025-07-03&asuniq=d871c685) | Visualize config | MIT |




# Datasets

|           Name \ Link            | Description                                                                                                                                          |
| :------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
|           [CamVid][1]            | Motion-based Segmentation and Recognition Dataset                                                                                                    |
|           [Make3D][2]            | Range image dataset                                                                                                                                  |
|          [NYU Depth][3]          | Indoor Segmentation and Support Inference from RGBD Images                                                                                           |
|         [CityScapes][12]         | Semantic Understanding of Urban Street Scenes                                                                                                        |
|           [KITTY][14]            | Outdoor driving datasets / vision benchmark suite. [3D Object Benchmark][15]                                                                         |
|         [Pascal3D+][16]          | Massive 3D Object detection and _pose estimation_                                                                                                    |
|        [Dubrovnik6K][18]         | Location recognition in urban outdoors                                                                                                               |
|          [DeepLoc][19]           | large-scale urban outdoor localization dataset                                                                                                       |
|     [CambridgeLandmarks][20]     | Localization, collected for PoseNet, using smartphone. Includes images, camera poses and Sfm reconstructions.                                        |
|        [Cars Dataset][21]        | Stanford Cars Dataset. 16,185 images of 196 classes of cars                                                                                          |
|          [ModelNet][22]          | collection of 3D CAD models for objects, some annotated with orientation                                                                             |
|        [SUN Dataset][23]         | Object detection, scene recognition. Collection of annotated images covering a large variety of environmental scenes, places and the objects within. |
|          [BigBIRD][24]           | 3D Database of Object Instances. 125 objects, images, RGB-D point clouds, pose information and segmentation, reconstructed meshes.                   |
|     [TUM RGB-D Dataset][25]      | Kinect data.  Color and depth images of a Microsoft Kinect sensor along the ground-truth trajectory of the sensor. Indoors.                          |
|        [Matterport3D][28]        | Indoor environments, RGB-D, segmentation                                                                                                             |
|   [Active Vision Dataset][35]    | "simulation of motion for object instance recognition in real-world environments" - RGB-D images, bounding boxes.                                    |
|         [Objectron][37]          | Object-centric video clips with 3d detections and ground truth poses.                                                                                |
|          [ScanNet][39]           | RGB-D (indoor) video dataset annotated with 3D camera poses, surface reconstructions, and instance-level semantic segmentations.                     |
|          [SceneNet][40]          | Photorealistic synthethic indoor trajectories with ShapeNet objects.                                                                                 |
|          [ShapeNet][41]          | Richly-annotated, large-scale dataset of 3D shapes.                                                                                                  |
|                                  |                                                                                                                                                      |
|      [Oxford RobotCar][42]       | RGB, Lidar, Radar                                                                                                                                    |                                                                                                                                                   
|      Driving Video Datasets      |                                                                                                                                                      |
|   [BDD100K][33]  and [BDD][34]   | Annotated driving videos from Berkeley.                                                                                                              |
|                                  |                                                                                                                                                      |
|          Small Datasets          |                                                                                                                                                      |
| [Alderley Day/Night Dataset][30] | Day/night street videos for the same route, with frame correspondences.                                                                              |





# Simulators

|    Name \ Link     | Description                                                                                                                                                                          | Popularity | Accessed Date |
| :----------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | :-----------: |
|   [AI2-THOR][4]    | Photorealistic Interactive Environments for AI Agents, indoors, photorealistic, interactive, physics. [Documentation][38].                                                           | 1          |   Nov 2020    |
|    [VizDoom][5]    | Doom-based AI Research Platform for Reinforcement Learning from Raw Visual Information                                                                                               | 1          |     2018      |
|  [OpenAI Gym][6]   | A toolkit (and environments) for developing and comparing reinforcement learning algorithms                                                                                          | 1          |     2018      |
|    [House3D][7]    | "Based on" Princeton's [SUNCG][8]. Has depth annotation and semantic labels.                                                                                                         | 1          |     2018      |
|      [G2D][9]      | Allows collecting images and depth along a specified track in GTA V environment. Requires buying GTA for ~40$  (e.g. from [STEAM][10]). Windows only. Similar project [DeepGTAV][32] | 1          |     2018      |
| [DeepMind Lab][11] | 3D environments, prefer speed over realism                                                                                                                                           | 1          |     2018      |
|    [AirSim][13]    | Open source simulator for autonomous vehicles built on Unreal Engine / Unity, from Microsoft AI & Research, outdoor                                                                  | 2          |     2018      |
|     [ESIM][17]     | _Event camera simulator_. Based on ROS. Very limited in input format as is, input either from UnrealCV or rendering of scene file (.obj).                                            | 1          |     2018      |
|    [Carla][29]     | Autonomous driving simulator. Reasonably realistic                                                                                                                                   | 1          |   Feb 2019    |
|  [EuroPilot][31]   | Python interface for autonomous driving simulator, based on Euro Truck 2 (technically, captures screent output, so can be used with any game)                                        | 1          |   Feb 2019    |

# Mapping / SLAM 
|                 Name \ Link                 | Description                                                                                      | License          | Note                             |
| :-----------------------------------------: | :----------------------------------------------------------------------------------------------- | :--------------- | -------------------------------- |
|              [OmniMapper][26]               | SLAM framework build on top of ROS + gtsam                                                       | MIT-like         | From Henrik Christensen's group. |
|                [COLMAP][27]                 | Structure-from-Motion (SfM) and Multi-View Stereo (MVS) pipeline (Schönberger, Pollefeys, Frahm) | BSD (Commercial) |                                  |
| [Hydra](https://github.com/MIT-SPARK/Hydra) | Scene graph construction / semantic mapping.                                                     | MIT              | From Luca Carlone's group        |



[1]: http://mi.eng.cam.ac.uk/research/projects/VideoRec/CamVid/
[2]: http://make3d.cs.cornell.edu/data.html
[3]: https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html
[4]: http://ai2thor.allenai.org/
[5]: http://vizdoom.cs.put.edu.pl/
[6]: https://gym.openai.com/
[7]: https://facebook.ai/developers/tools/house3d
[8]: http://suncg.cs.princeton.edu/
[9]: https://github.com/dadung/G2D
[10]: https://store.steampowered.com/agecheck/app/271590/
[11]: https://github.com/deepmind/lab
[12]: https://www.cityscapes-dataset.com/
[13]: https://github.com/Microsoft/AirSim
[14]: http://www.cvlibs.net/datasets/kitti/index.php
[15]: http://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=3d
[16]: http://cvgl.stanford.edu/projects/pascal3d.html
[17]: https://github.com/uzh-rpg/rpg_esim
[18]: https://github.com/naibaf7/pose_estimation/tree/master/data/Dubrovnik6K
[19]: http://deeploc.cs.uni-freiburg.de/
[20]: https://www.repository.cam.ac.uk/handle/1810/251292
[21]: https://ai.stanford.edu/~jkrause/cars/car_dataset.html
[22]: http://modelnet.cs.princeton.edu/#
[23]: http://sun.cs.princeton.edu/
[24]: http://rll.berkeley.edu/bigbird/
[25]: https://vision.in.tum.de/data/datasets/rgbd-dataset
[26]: https://github.com/CogRob/omnimapper
[27]: https://colmap.github.io/
[28]: https://niessner.github.io/Matterport/
[29]: http://carla.org/
[30]: https://wiki.qut.edu.au/pages/viewpage.action?pageId=181178395
[31]: https://github.com/marsauto/europilot
[32]: https://github.com/aitorzip/DeepGTAV
[33]: https://bair.berkeley.edu/blog/2018/05/30/bdd/
[34]: https://bdd-data.berkeley.edu/
[35]: http://cs.unc.edu/~ammirato/active_vision_dataset_website/index.html
[36]: https://github.com/intel-isl/Open3D
[37]: https://github.com/google-research-datasets/Objectron/
[38]: https://ai2thor.allenai.org/robothor/documentation/
[39]: http://www.scan-net.org/
[40]: https://robotvault.bitbucket.io/scenenet-rgbd.html
[41]: https://www.shapenet.org/
[42]: https://ori.ox.ac.uk/publications/datasets/



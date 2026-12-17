# Weiyu Li

I'm a Ph.D. candidate at the Hong Kong University of Science and Technology (HKUST), advised by Ping Tan. I work on 3D generative models, with a focus on mesh representations, geometry generation, and controllable 3D asset creation.

My research internships have taken me to Meta AI and StepFun for 3D generation, Adobe Research for Gaussian splatting, and Tencent AI Lab for character motion generation.

[Personal website](https://weiyuli.xyz/) · [Google Scholar](https://scholar.google.com/citations?user=NvnEYmoAAAAJ) · [CV](https://weiyuli.xyz/WeiyuLi_CV.pdf)

## Research Projects

### 3D Asset and Mesh Generation

- **MeshFlow** · CVPR 2026 Highlight · First author  
  MeshVAE encodes continuous vertex positions and mesh connectivity, and a flow-matching transformer generates meshes with explicit connectivity in about one second.  
  [Code](https://github.com/facebookresearch/meshflow) · [Paper](https://arxiv.org/abs/2606.04621) · [Project page](https://mesh-flow.github.io/) · [Demo](https://huggingface.co/spaces/facebook/meshflow)
- **CraftsMan3D** · CVPR 2025 Oral · Core contributor  
  A native 3D diffusion model generates coarse geometry from an image or text prompt, then a normal-based refiner lets users edit local surface detail.  
  [Code](https://github.com/HKUST-SAIL/CraftsMan3D) · [Paper](https://arxiv.org/abs/2405.14979) · [Project page](https://craftsman3d.github.io/) · [Demo](https://huggingface.co/spaces/wyysf/CraftsMan3D)
- **Step1X-3D** · 2025 technical report · Algorithm contributor  
  An open framework for generating textured 3D assets with separate geometry and texture stages. I contributed watertight mesh preprocessing and sharp-edge sampling for geometry training.  
  [Code](https://github.com/stepfun-ai/Step1X-3D) · [Report](https://arxiv.org/abs/2505.07747) · [Project page](https://stepfun-ai.github.io/Step1X-3D/) · [Preprocessing commit](https://github.com/stepfun-ai/Step1X-3D/commit/60a04ad)
- **SweetDreamer** · ICLR 2024 · First author  
  Aligns the geometric priors of a 2D diffusion model with 3D shapes to improve consistency across views in text-to-3D generation.  
  [Code](https://github.com/liyuuuu98/SweetDreamer) · [Paper](https://arxiv.org/abs/2310.02596) · [Project page](https://sweetdreamer3d.github.io/)

### 3D Scene Generation

- **Sin3DGen** · CVPR 2023  
  Generates and edits natural 3D scenes by rearranging and matching patches from a single example scene.  
  [Code](https://github.com/liyuuuu98/Sin3DGen) · [Paper](https://arxiv.org/abs/2304.12670)

### Motion and Digital Humans

- **GenMM** · ACM Transactions on Graphics / SIGGRAPH 2023  
  Synthesizes new character motions from one or a few examples through patch matching, without training a model.  
  [Code](https://github.com/liyuuuu98/GenMM) · [Paper](https://arxiv.org/abs/2306.00378)
- **MoCo-Flow** · Eurographics 2022  
  Reconstructs dynamic humans from monocular video recorded with a stationary camera.  
  [Code](https://github.com/liyuuuu98/MoCo_Flow) · [Paper](https://arxiv.org/abs/2106.04477)

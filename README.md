# 🎬 AInVFX-News

<div align="center">
  
  [![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AInVFX)
  [![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@AInVFX)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/ainvfx)
  
  **Sources & links related to AInVFX news episodes**
  
</div>

---

## 📅 Episode Archive
 
### 🤿 Paint one frame, get the whole shot: Paint a plate, open-source VFX in ComfyUI | AInVFX November 28
 
[![Paint one frame, get the whole shot: Paint a plate, open-source VFX in ComfyUI](https://img.youtube.com/vi/6uVHvw6gsC8/maxresdefault.jpg)](https://youtu.be/6uVHvw6gsC8)
 
> Paint on the first frame to erase, add or relight, and the edit carries through the shot. This one-hour deep dive covers Paint a plate 1.12, our free, open-source app for VFX in ComfyUI: the install, a fluid shot painted on a blank plate, a paint on an EXR sequence, tracking and the matte, the export for compositing, colour with OCIO, Runpod, layered edits, Upscale and relighting. Its first part runs on a laptop with a 16 GB GPU.
 
**📁 Code, models & test plates:** [AInVFX/ainvfx-paintaplate on GitHub](https://github.com/AInVFX/ainvfx-paintaplate)
 
**🔗 Resources:**
 
**Paint a plate:**
- [GitHub (Apache 2.0)](https://github.com/AInVFX/ainvfx-paintaplate) • [Comfy Registry](https://registry.comfy.org/nodes/ainvfx-paintaplate) • [Release 1.12.0](https://github.com/AInVFX/ainvfx-paintaplate/releases/tag/v1.12.0)
- [Test plates (CC BY 4.0)](https://huggingface.co/datasets/AInVFX/ainvfx-paintaplate) • [The 4-minute showcase](https://youtu.be/EsL3O7WvBr4) • [The 2-minute contest demo](https://youtu.be/Kt9O3Aw46-g)

**Models:**
- [LTX 2.5 (Lightricks, gated)](https://huggingface.co/Lightricks/LTX-2.5) • [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) • [FLUX 3 Image Klein (Black Forest Labs, gated)](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)
- [SAM 3.1 (Meta)](https://huggingface.co/Comfy-Org/sam3.1) • [SeedVR2 7B (ByteDance)](https://huggingface.co/Comfy-Org/SeedVR2) • [ainvfx-fluid](https://huggingface.co/AInVFX/ainvfx-fluid) and [its open training set](https://huggingface.co/datasets/AInVFX/ainvfx-fluid)

**Tools:**
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) • [OpenColorIO](https://opencolorio.org) • [OpenRV](https://github.com/AcademySoftwareFoundation/OpenRV)

**Footage:**
- [Tears of Steel](https://mango.blender.org), (CC) Blender Foundation, CC BY 3.0

**Related Tutorials:**
- [Paint fluid simulations in ComfyUI: free LTX 2.5 IC-LoRA](https://youtu.be/Ho4tmJzEkIs) • [Demystifying ComfyUI](https://youtu.be/VG0hix4DLM0)
  
📰 Read the full article: [AI for VFX in ComfyUI: Paint a plate 1.12 and its one-hour deep dive](https://www.ainvfx.com/blog/ai-for-vfx-in-comfyui-paint-a-plate-1-12-and-its-one-hour-deep-dive/)
 
---

### 🤿 Paint fluid simulations in ComfyUI: free LTX 2.5 IC-LoRA for smoke & fire | AInVFX September 13
 
[![Paint fluid simulations in ComfyUI: free LTX 2.5 IC-LoRA for smoke & fire](https://img.youtube.com/vi/Ho4tmJzEkIs/maxresdefault.jpg)](https://youtu.be/Ho4tmJzEkIs)
 
> Paint a first and a last frame, get a fluid simulation. ainvfx-fluid is a free IC-LoRA for LTX 2.5 that turns flat painted blobs into smoke, steam or fire, with a 5-second element generated in about a minute on a laptop GPU. Model, ComfyUI workflow and painted example frames are free on Hugging Face.
 
**📁 Model, Workflow & Assets:** [AInVFX/ainvfx-fluid on Hugging Face](https://huggingface.co/AInVFX/ainvfx-fluid)
 
**🔗 Resources:**
 
**The model:**
- [ainvfx-fluid model card](https://huggingface.co/AInVFX/ainvfx-fluid) • [LoRA](https://huggingface.co/AInVFX/ainvfx-fluid/blob/main/ltx-2.5/ainvfx-fluid.safetensors) • [Example workflow](https://huggingface.co/AInVFX/ainvfx-fluid/blob/main/workflow/ainvfx-fluid_painted_smoke_plume.json)

**LTX 2.5:**
- [LTX-2.5 models (gated)](https://huggingface.co/Lightricks/LTX-2.5) • [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo)
- [LTX-2 repository & community license](https://github.com/Lightricks/LTX-2) • [LTX documentation](https://www.ltx.io/)

**Training:**
- [Musubi-tuner (ltx-2-dev branch — LTX-2)](https://github.com/AkaneTendo25/musubi-tuner) • [Musubi-tuner (main)](https://github.com/kohya-ss/musubi-tuner)
- [Pexels License](https://www.pexels.com/license/) • [ComfyUI](https://github.com/comfyanonymous/ComfyUI) • [GIMP](https://www.gimp.org/)

**Related Tutorials:**
- [INNOCENCE — custom Z-Image & LTX-2.3 LoRAs](https://youtu.be/hq1jg6s91y0) • [Demystifying ComfyUI](https://youtu.be/VG0hix4DLM0)
  
📰 Read the full article: [Paint your fluid simulations: a free LTX 2.5 IC-LoRA for smoke and fire in ComfyUI](https://www.ainvfx.com/blog/paint-your-fluid-simulations-a-free-ltx-2-5-ic-lora-for-smoke-and-fire-in-comfyui/)
 
---

### 🎬 INNOCENCE — From Chinese ink drawings to an AI short film: custom Z-Image & LTX-2.3 LoRAs | AInVFX April 6

[![INNOCENCE — From Chinese ink drawings to an AI short film: custom Z-Image & LTX-2.3 LoRAs](https://img.youtube.com/vi/0z57f6L_hBc/maxresdefault.jpg)](https://youtu.be/0z57f6L_hBc)

> A film about an icicle, my son, and everything it takes to become something — just before it disappears. Made entirely with open source models as part of the Arca Gidan Prize, a one month open source AI film contest, in partnership with Banodoco, ComfyUI, and Lightricks.  

**📁 ComfyUI Workflows & Assets:** [episodes/20260406](https://github.com/AInVFX/AInVFX-News/tree/main/episodes/20260406)

**🔗 Resources:**

**Arca Gidan Prize:**
- [Wathch all submissions](https://arcagidan.com/winners) • [Banodoco](https://banodoco.ai/) • [Lightricks](https://www.lightricks.com/) • [ComfyUI](https://www.comfy.org/)

**Training:**
- [Musubi-tuner (main — Z-Image)](https://github.com/kohya-ss/musubi-tuner) • [Musubi-tuner (ltx-2-dev branch — LTX-V)](https://github.com/AkaneTendo25/musubi-tuner)
- [Z-Image model](https://huggingface.co/Comfy-Org/z_image) • [LTX-2.3 checkpoint](https://huggingface.co/Lightricks/LTX-2.3)

**ComfyUI Nodes:**
- [ComfyUI-SeedVR2_VideoUpscaler by NumZ/AInVFX](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) • [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)

**Related Tutorials:**
- [SeedVR2 v2.5 Complete Guide](https://www.youtube.com/watch?v=MBtWYXq_r60)

📰 Read the full article: [From 20-year-old ink drawings to an AI short film: training custom LoRAs for Z-Image and LTX-2.3](https://www.ainvfx.com/blog/from-20-year-old-ink-drawings-to-an-ai-short-film-training-custom-loras-for-z-image-and-ltx-2-3/)

---

### 🤿 Demystifying ComfyUI: Complete installation to production workflow guide | AInVFX December 19
[![Demystifying ComfyUI: Complete installation to production workflow guide](https://img.youtube.com/vi/VG0hix4DLM0/maxresdefault.jpg)](https://youtu.be/VG0hix4DLM0)

> ComfyUI doesn't have to be overwhelming. This comprehensive guide takes you from manual installation through creating your first complete AI workflow—image generation, multi-angle art direction, video creation, post-processing, and HD upscaling. Everything you need to go from beginner to confident.

**🔗 Resources:**

**ComfyUI:**
- [ComfyUI Official Repository](https://github.com/comfyanonymous/ComfyUI)

**Installation Prerequisites:**
- [Python 3.13](https://www.python.org/downloads/) • [UV Package Manager](https://docs.astral.sh/uv/) • [Git](https://git-scm.com/)
- [NVIDIA Drivers](https://www.nvidia.com/Download/index.aspx) • [PyTorch](https://pytorch.org/get-started/locally/)

**Tools & Nodes Featured:**
- [Z-Image](https://github.com/Tongyi-MAI/Z-Image) • [QwenImageEdit](https://github.com/QwenLM/Qwen-Image) • [Kandinsky-5](https://github.com/kandinskylab/kandinsky-5)
- [KJ Nodes](https://github.com/kijai/ComfyUI-KJNodes) • [SeedVR2 VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler)

**Related Tutorials:**
- [SeedVR2 v2.5 Complete Guide](https://www.youtube.com/watch?v=MBtWYXq_r60)

📰 Read the full article: [Demystifying ComfyUI: Complete installation to production workflow guide](https://www.ainvfx.com/blog/demystifying-comfyui-complete-installation-to-production-workflow-guide/)

---

### 🤿 SeedVR2 v2.5: Official Guide from the ComfyUI Integration Team | AInVFX November 7
[![SeedVR2 v2.5: Complete Redesign with 4-Node Architecture & GGUF Support](https://img.youtube.com/vi/MBtWYXq_r60/maxresdefault.jpg)](https://youtu.be/MBtWYXq_r60)

> After 4 months of community-driven development, SeedVR2 v2.5 brings a complete architectural redesign. New 4-node system, GGUF quantization for 8GB GPUs, torch.compile optimization, native alpha support, and production-ready CLI make professional upscaling accessible to everyone. Breaking change but worth it.

**📁 ComfyUI Workflows & Assets:** Directly in the ComfyUI Template Manager or at [https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler/tree/main/example_workflows](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler/tree/main/example_workflows)

**🔗 Resources:**

**SeedVR2 Implementation:**
- [Official ComfyUI Integration GitHub](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) • [ComfyUI Registry](https://registry.comfy.org/nodes/seedvr2_videoupscaler)
- [Installation Guide](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler#-installation)

**Model Repositories:**
- [Main models (numz)](https://huggingface.co/numz/SeedVR2_comfyUI) • [AInVFX models](https://huggingface.co/AInVFX/SeedVR2_comfyUI) • [GGUF models (cmeka)](https://huggingface.co/cmeka/SeedVR2-GGUF)

**SeedVR2 Research:**
- [SeedVR2 Project Page](https://iceclear.github.io/projects/seedvr2/) • [SeedVR Paper](https://arxiv.org/abs/2501.01320) • [SeedVR2 Paper](https://arxiv.org/abs/2506.05301)
- [Official ByteDance GitHub](https://github.com/ByteDance-Seed/SeedVR)

📰 Read the full article: [SeedVR2 v2.5: The complete redesign that makes 7B models run on 8GB GPUs](https://www.ainvfx.com/blog/seedvr2-v2-5-the-complete-redesign-that-makes-7b-models-run-on-8gb-gpus/)

---

### 🤿 One-Step Video Upscaling: Complete ComfyUI SeedVR2 Guide (Free workflow included) | AInVFX July 11

[![SeedVR2: One-Step Video Restoration via Diffusion Adversarial Post-Training](https://img.youtube.com/vi/I0sl45GMqNg/maxresdefault.jpg)](https://youtu.be/I0sl45GMqNg)

> ByteDance's SeedVR2 transforms video upscaling with one-step restoration instead of 15-50. Complete tutorial covering ComfyUI setup, BlockSwap for consumer GPUs, alpha channel workflows, and multi-GPU processing.

**📁 ComfyUI Workflows & Assets:** [episodes/20250711](https://github.com/AInVFX/AInVFX-News/tree/main/episodes/20250711)

**🔗 Resources:**

**SeedVR2 Research:**
- [SeedVR2 Project Page](https://iceclear.github.io/projects/seedvr2/) • [SeedVR Paper](https://arxiv.org/abs/2501.01320) • [SeedVR2 Paper](https://arxiv.org/abs/2506.05301)
- [Official SeedVR & SeedVR2 GitHub](https://github.com/ByteDance-Seed/SeedVR)

**ComfyUI Implementation:**
- [ComfyUI-SeedVR2_VideoUpscaler by NumZ](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler)
- [ComfyUI-CoCoTools_IO by Conor-Collins](https://github.com/Conor-Collins/ComfyUI-CoCoTools_IO)
- [ComfyUI-VideoHelperSuite by Kosinkadink](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)
- 
📰 Read the full article: [One-step 4K video upscaling and beyond for free in ComfyUI with SeedVR2](https://www.ainvfx.com/blog/one-step-4k-video-upscaling-and-beyond-for-free-in-comfyui-with-seedvr2/)

---

### 🎬  Speed up WAN 2-3x with MagCache + NAG negative prompting + One-step upscale | AInVFX News June 21

[![Speed Up Video Generation 2-3x: MagCache, NAG, DLoRAL & AI Art Restoration](https://img.youtube.com/vi/YGTUQw9ff4E/maxresdefault.jpg)](https://youtu.be/YGTUQw9ff4E)

> Four practical techniques for faster, better video generation: MagCache accelerates diffusion 2-3x, NAG brings back negative prompting to distilled models, DLoRAL upscales videos in one step, and MIT shows how AI can be use for Art restoration.

**📁 ComfyUI Workflows & Assets:** [episodes/20250621](https://github.com/AInVFX/AInVFX-News/tree/main/episodes/20250621)

**🔗 Resources:**

**MagCache: Fast Video Generation with Magnitude-Aware Cache**
- [Project Page](https://zehong-ma.github.io/MagCache/) • [Paper](https://arxiv.org/abs/2506.09045) • [GitHub](https://github.com/Zehong-Ma/ComfyUI-MagCache)
- [WanVideoWrapper Integration](https://github.com/kijai/ComfyUI-WanVideoWrapper)

**NAG: Normalized Attention Guidance**
- [Project Page](https://chendaryen.github.io/NAG.github.io/) • [Paper](https://arxiv.org/abs/2505.21179) • [GitHub](https://github.com/ChenDarYen/Normalized-Attention-Guidance)
- [Self-Forcing LoRA](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan21_T2V_14B_lightx2v_cfg_step_distill_lora_rank32.safetensors)

**DLoRAL: One-Step Video Super-Resolution**
- [Paper](https://arxiv.org/abs/2506.15591) • [GitHub](https://github.com/yjsunnn/DLoRAL) • [Demo Video](https://www.youtube.com/embed/Jsk8zSE3U-w?si=jz1Isdzxt_NqqDFL&vq=hd1080)

**Physical Art Restoration with AI**
- [MIT News](https://news.mit.edu/2025/restoring-damaged-paintings-using-ai-generated-mask-0611) • [Nature Paper](https://www.nature.com/articles/s41586-025-09045-4) • [Nature Video](https://www.nature.com/articles/d41586-025-01836-z)

📰 Read the full article: [Speed Up Video Generation 2-3x: MagCache, NAG, DLoRAL & AI Art Restoration](https://www.ainvfx.com/blog/speed-up-video-generation-2-3x-magcache-nag-dloral-and-ai-art-restoration/)

---

### 🎬 Democratizing AI: train models with 256 NPUs, track through occlusions | AInVFX News June 18

[![ContentV, CoTracker3, Self-Forcing & CBottle](https://img.youtube.com/vi/U6LoN10ZpxU/maxresdefault.jpg)](https://youtu.be/U6LoN10ZpxU)

> Four groundbreaking papers democratizing AI development - from training competitive video models with 256 NPUs to tracking through occlusions, streaming video generation, and climate modeling.

**🔗 Resources:**

**ContentV: Efficient Training of Video Generation Models**
- [Project Page](https://contentv.github.io/) • [Paper](https://arxiv.org/abs/2506.05343) • [GitHub](https://github.com/bytedance/ContentV)

**CoTracker3: Tracking Any Point Through Occlusions**
- [Project Page](https://cotracker3.github.io/) • [Paper](https://arxiv.org/abs/2410.11831) • [GitHub](https://github.com/facebookresearch/co-tracker)
- [ComfyUI Node](https://github.com/s9roll7/comfyui_cotracker_node)
- See our [LEGO DeepDive](https://youtu.be/7YmiJxPEMk0) for CoTracker + ATI workflow

**Self-Forcing: Autoregressive Video Diffusion**
- [Project Page](https://self-forcing.github.io/) • [Paper](https://arxiv.org/abs/2506.08009) • [GitHub](https://github.com/guandeh17/Self-Forcing)

**CBottle: Climate Foundation Model**
- [NVIDIA Earth-2](https://www.nvidia.com/en-us/high-performance-computing/earth-2/) • [Blog](https://blogs.nvidia.com/blog/earth2-generative-ai-foundation-model-global-climate-kernel-scale-resolution/)
- [Paper](https://arxiv.org/abs/2505.06474v1) • [GitHub](https://github.com/NVlabs/cBottle)

📰 Read the full article: [ContentV, CoTracker3, Self-Forcing & CBottle - Democratizing AI Development](https://www.ainvfx.com/blog/contentv-cotracker3-self-forcing-and-cbottle-democratizing-ai-development/)

---

### 🤿 Create your own LEGO animation: complete AI workflow from photo to final shot | AInVFX June 13

[![Create your own LEGO animated shot from scratch: WAN + ATI + CoTracker + SAM2 + VACE](https://img.youtube.com/vi/7YmiJxPEMk0/maxresdefault.jpg)](https://youtu.be/7YmiJxPEMk0)

> Transform a single LEGO photo into a complete animated shot! Join Adrien for an in-depth tutorial combining the latest open-source AI tools to bring our favorite toys to life.

**📁 ComfyUI Workflows & Assets:** [episodes/20250614](https://github.com/AInVFX/AInVFX-News/tree/main/episodes/20250614)

**🔗 Resources:**

**WAN 2.1 + ATI (Any Trajectory Instruction) + VACE + CausVid**
- [ComfyUI WANVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)
- [WAN, ATI, VACE, CausVid Models](https://huggingface.co/Kijai/WanVideo_comfy/tree/main)
- [WAN BF16 Models](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models)

**CoTracker**
- [Research Paper](https://github.com/facebookresearch/co-tracker)
- [ComfyUI CoTracker Node](https://github.com/s9roll7/comfyui_cotracker_node)

**SAM2 (Segment Anything 2)**
- [Official GitHub](https://github.com/facebookresearch/segment-anything-2)
- [ComfyUI Implementation](https://github.com/kijai/ComfyUI-segment-anything-2)

**Additional Resources:**
- [KJ Nodes](https://github.com/kijai/ComfyUI-KJNodes)
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)

📰 Read the full article: [LEGO Animation DeepDive: WAN + ATI + CoTracker + SAM2 + VACE Complete Workflow](https://www.ainvfx.com/blog/lego-animation-deepdive-wan-ati-cotracker-sam2-vace-complete-workflow/)

---

### 🎬 Master art direction in AI video: normals, bokeh, camera control & trajectories | AInVFX June 6

[![Art direct Wan 2.1 ComfyUI - ATI, Uni3C, NormalCrafter & Any2Bokeh](https://img.youtube.com/vi/0cw2N3W7nKo/maxresdefault.jpg)](https://youtu.be/0cw2N3W7nKo)

> Learn to art direct Wan 2.1 - Join Adrien for an in-depth ComfyUI tutorial covering four game-changing research papers that enable unprecedented art direction in video diffusion models.

**📁 ComfyUI Workflows & Assets:** [episodes/20250606](https://github.com/AInVFX/AInVFX-News/tree/main/episodes/20250606)

**🔗 Resources:**

**NormalCrafter: Learning Temporally Consistent Normals from Video Diffusion Priors**
- [Project Page](https://normalcrafter.github.io/) • [GitHub](https://github.com/Binyr/NormalCrafter) • [Paper](https://arxiv.org/abs/2504.11427)
- [ComfyUI Wrapper](https://github.com/AIWarper/ComfyUI-NormalCrafterWrapper)
- [ComfyUI Workflow](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/AInVFX_NormalCrafter.json) • [Input Video](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/5192157-hd_1920_1080_30fps.mp4)

**Any-to-Bokeh: One-Step Video Bokeh via Multi-Plane Image Guided Diffusion**
- [Project Page](https://vivocameraresearch.github.io/any2bokeh/) • [GitHub](https://github.com/vivoCameraResearch/any-to-bokeh) • [Paper](https://arxiv.org/abs/2505.21593)

**Uni3C: Unifying Precisely 3D-Enhanced Camera and Human Motion Controls for Video Generation**
- [Project Page](https://ewrfcas.github.io/Uni3C/) • [GitHub](https://github.com/ewrfcas/Uni3C) • [Paper](https://arxiv.org/abs/2504.14899)
- [ComfyUI Wrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) • [Model](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan21_Uni3C_controlnet_fp16.safetensors) • [CausVid LoRA (optional)](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan21_CausVid_14B_T2V_lora_rank32_v2.safetensors)
- [ComfyUI Workflow](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/AInVFX_Uni3C.json) • [Input Image](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/pexels-webbshow-2406455.jpg) • [3D Cube](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/cube.obj)

**ATI: Any Trajectory Instruction for Controllable Video Generation**
- [Project Page](https://anytraj.github.io/) • [GitHub](https://github.com/bytedance/ATI) • [Paper](https://arxiv.org/abs/2505.22944)
- [Model](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1-I2V-ATI-14B_fp8_e4m3fn.safetensors)
- [ComfyUI Workflow (Start)](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/AInVFX_ATI.json) • [ComfyUI Workflow (Final)](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/AInVFX_ATI_Final.json) • [Input Image](https://github.com/AInVFX/AInVFX-News/blob/main/episodes/20250606/elderly-friends-playing-petanque.jpg)

📰 Read the full article: [Art direct Wan 2.1 ComfyUI - ATI, Uni3C, NormalCrafter & Any2Bokeh](https://www.ainvfx.com/blog/art-direct-wan2-1-normalcrafter-any-to-bokeh-uni3c-and-ati-deep-dive/)

---

### 🎬 ILM turns 50, Cannes surprises, and AI gets 10x faster | AInVFX News May 28

[![ILM's 50th, Cannes, TechX, SpatialScore, Jenga & AgenticSeek](https://img.youtube.com/vi/ffyLCdJc9B8/maxresdefault.jpg)](https://youtu.be/ffyLCdJc9B8)

> Join Adrien as we celebrate 50 years of Industrial Light & Magic, explore Jafar Panahi's inspiring Palme d'Or win at Cannes, and dive into the latest AI developments transforming the VFX industry.

**🔗 Resources:**

**ILM 50th Anniversary**
- [ILM's Audacious Start](https://www.ilm.com/ilms-audacious-start-in-an-empty-warehouse-began-50-years-ago/) • [Creating the Impossible](https://www.imdb.com/title/tt1657302/)
- [The Dykstraflex](https://www.lucasfilm.com/news/lucasfilm-originals-the-dykstraflex/) • [John Dykstra Profile](https://mrfeelgood.com/articles/wtf-is-john-dykstra)
- [Rob Bredow TED Talk](https://www.youtube.com/watch?v=E3Yo7PULlPs) • [Original 70s Footage](https://vimeo.com/5494280)

**Cannes 2025**
- [Quentin Tarantino Interview](https://www.festival-cannes.com/en/medialibrary/interview-with-quentin-tarantino/)
- [Palme d'Or Announcement](https://www.youtube.com/watch?v=bgFB_SH8AU8) • [Film Clip](https://www.youtube.com/watch?v=Sxcrm1FGO9c)

**Industry & Research**
- **Cinesite TechX:** [Portal](https://cinesite.com/techx/) • [Company](https://cinesite.com/)
- **SpatialScore: Towards Unified Evaluation for Multimodal Spatial Understanding** [Project](https://haoningwu3639.github.io/SpatialScore/) • [Paper](https://arxiv.org/abs/2505.17012) • [GitHub](https://github.com/haoningwu3639/SpatialScore/)
- **Jenga: Training-Free Efficient Video Generation via Dynamic Token Carving** [Project](https://julianjuaner.github.io/projects/jenga/) • [Paper](https://arxiv.org/abs/2505.16864) • [GitHub](https://github.com/dvlab-research/Jenga/)
- **agenticSeek: Private, Local Manus Alternative** [GitHub](https://github.com/Fosowl/agenticSeek)

📰 Read the full article: [ILM's 50th, Cannes, TechX, SpatialScore, Jenga & AgenticSeek](https://www.ainvfx.com/blog/ilms-50th-cannes-techx-spatialscore-jenga-and-agenticseek/)

---

## 📢 Stay Connected

<div align="center">
  
  **Follow AInVFX for more AI/VFX updates!**
  
  [![Website](https://img.shields.io/badge/Website-ainvfx.com-blue?style=social)](https://www.ainvfx.com)
  [![YouTube](https://img.shields.io/youtube/channel/subscribers/UCz3nVz4K5HKcXxJRkjhFTlA?style=social&label=Subscribe)](https://www.youtube.com/@AInVFX)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Follow-blue?style=social&logo=linkedin)](https://www.linkedin.com/company/ainvfx)
  [![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=social&logo=instagram)](https://www.instagram.com/ainvfxcom)
  [![Facebook](https://img.shields.io/badge/Facebook-Like-1877F2?style=social&logo=facebook)](https://www.facebook.com/ainvfxcom)
  [![TikTok](https://img.shields.io/badge/TikTok-Follow-black?style=social&logo=tiktok)](https://www.tiktok.com/@ainvfxcom)
  [![GitHub](https://img.shields.io/github/followers/AInVFX?style=social)](https://github.com/AInVFX)
  
</div>

---

<div align="center">
  
  ⭐ **If you find this helpful, please star this repository!**
  
  ---
  
  **💡 About AInVFX News**
  
  *Led by Adrien (former Head of Effects at Wētā FX), AInVFX bridges the gap between cutting-edge AI research and practical VFX applications.*
  
</div>

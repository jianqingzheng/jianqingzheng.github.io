<head>
  <link rel="preload" as="style" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css" onload="this.onload=null;this.rel='stylesheet'">
</head>

<h1 id="-publications"><i class="fas fa-brain fa-spin"></i> Selected Research<span class="jz-proj-filter" id="project-filter"><button type="button" class="jz-filter-clear" id="project-clear" title="Clear filter (show all)" aria-label="Clear filter" disabled><i class="fas fa-filter" aria-hidden="true"></i><span class="jz-x" aria-hidden="true">&times;</span></button><select id="project-select" aria-label="Filter projects by tag"><option value="all" selected>All</option><optgroup label="Methodology">{% for t in site.data.tags %}{% if t[1].type == "method" %}<option value="{{ t[0] }}">{{ t[1].label }}</option>{% endif %}{% endfor %}</optgroup><optgroup label="Applications">{% for t in site.data.tags %}{% if t[1].type == "app" %}<option value="{{ t[0] }}">{{ t[1].label }}</option>{% endif %}{% endfor %}</optgroup></select></span></h1>

<div class='paper-box' data-tags="surgery sciai">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">Nat Commun</div><div class="jz-fig-media">
<img src="images/pubs/web/ocic-fig1.jpg" loading="lazy" alt="" width="900" height="850" title="Optical Computation-in-Communication (OCiC) for low-latency telesurgery perception.">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="surgery" %}{% include tag.html t="sciai" %}</div>

[Optical Computation-in-Communication enables low-latency, high-fidelity perception in telesurgery](https://arxiv.org/abs/2510.14058)
{: .jz-title}

<div class="inline-container">
<a href="https://arxiv.org/abs/2510.14058"><img src="https://img.shields.io/badge/arXiv-2510.14058-b31b1b.svg" alt="arXiv"></a>
<a href="https://arxiv.org/abs/2510.14058"><img src="https://img.shields.io/badge/Nature%20Communications-accepted-darkcyan" alt="Nature Communications"></a>
</div>

R. Yang<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, J. Hu, **J. Q. Zheng**<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, Y. Z. Lu, J. W. Cui, Q. Ren, Y. J. Yu, J. E. Wu, Z. Y. Wang, X. L. Lin, D. Zhang, M. Tang, C. Masouros, H. Liu, C. P. Liu<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>
{: .jz-authors}

- AI inference is performed **within the optical communication link**, so computation and transmission no longer add up in latency, enabling **real-time AI perception for telesurgery**.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- Optical Remote Computing Units (ORCUs) are integrated directly into the fibre pathway, each reaching up to 69 tera-operations per second per channel via two-dimensional photonic convolution.</li>
	<li>- Inference fidelity stays within 0.1% of CPU/GPU baselines on image classification and coronary angiography segmentation.</li>
	<li>- The design intrinsically mitigates cumulative error propagation, a longstanding barrier to deep optical networks.</li>
	<li>- Robustness is validated in outdoor dark-fibre deployments; scaled up, OCiC supports low-latency telesurgery over distances up to 10,000 km.</li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="sciai immuno">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">J Autoimmun</div><div class="jz-fig-media">
<img src="images/pubs/web/clonotrace-fig1.jpg" loading="lazy" alt="" width="900" height="665" title="ClonoTrace: BCR sequence embedding, BCR maturation score and transcriptome embedding fused for B cell trajectory inference.">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="sciai" %}{% include tag.html t="immuno" %}</div>

[ClonoTrace: Multimodal computational framework resolves B cell maturation in autoimmunity and ageing](https://doi.org/10.1016/j.jaut.2026.103609)
{: .jz-title}

<div class="inline-container">
<a href="https://doi.org/10.1016/j.jaut.2026.103609"><img src="https://img.shields.io/badge/DOI-10.1016%2Fj.jaut.2026.103609-darkyellow" alt="DOI"></a>
<a href="https://github.com/alice-svg/ClonoTrace"><img src="https://img.shields.io/github/stars/alice-svg/ClonoTrace?style=social&label=Code+★" alt="code"></a>
</div>

H. Lou<abbr title="equal contribution">†</abbr><abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, M. Zhang<abbr title="equal contribution">†</abbr>, B. Zhang, Q. Lu, **J. Q. Zheng**<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, X. Cao<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>
{: .jz-authors}

- A **receptor-informed trajectory inference** framework that fuses **BCR sequence maturation** with single-cell transcriptomics to trace how B cells develop in health and disease.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- BCR sequences are embedded with an antibody language model and scored by a continuous maturation quality score (SHM, isotype, clonal expansion). </li>
	<li>- Gated fusion of BCR and transcriptomic kernels guides pseudotime and fate probabilities. </li>
	<li>- Closer agreement with canonical ordering than Monocle 3 and Dandelion in fetal B cell and germinal centre development. </li>
	<li>- In SLE, reveals a memory B cell extrafollicular route to pathogenic DN2 cells, with ZEB2 induction and BACH2 decline. </li>
	<li>- In healthy ageing, resolves three candidate age-associated B cell maturation routes via a DN2-associated state. </li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="reliable immuno">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">Preprint 2026</div><div class="jz-fig-media">
<img src="images/pubs/web/calipper-fig1.jpg" loading="lazy" alt="" width="900" height="815" title="The CaliPPer framework: Sample-to-Domain Distance, performance degradation curve and Bayesian recalibration.">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="reliable" %}{% include tag.html t="immuno" %}</div>

[CaliPPer: Quantifying, predicting and improving AI model performance for binding prediction](https://doi.org/10.48550/arXiv.2606.07258)
{: .jz-title}

<div class="inline-container">
<a href="https://doi.org/10.48550/arXiv.2606.07258"><img src="https://img.shields.io/badge/arXiv-2606.07258-b31b1b.svg" alt="arXiv"></a>
<a href="https://github.com/jianqingzheng/CaliPPer"><img src="https://img.shields.io/github/stars/jianqingzheng/CaliPPer?style=social&label=Code+★" alt="code"></a>
</div>

**J. Q. Zheng**<abbr title="equal contribution">†</abbr><abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, H. Lou<abbr title="equal contribution">†</abbr>, Z. Yin<abbr title="equal contribution">†</abbr>, S. Farrar, Y. Zhou, E. Antoun, X. Cao<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, T. Dong<abbr class="jz-corr" title="Co-corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>
{: .jz-authors}

- A post-hoc framework that predicts **how well a binding-prediction model will perform on a new dataset**, and recalibrates its predictions **without new labels**.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- A multi-chain Sample-to-Domain Distance (S2DD) is paired with distance-aware Bayesian recalibration.</li>
	<li>- It operates at three resolutions: generalisability score, aggregate performance prediction and per-sample confidence.</li>
	<li>- Across ten models, eight architectures and two immune-receptor domains, distance&ndash;performance correlations reach |r| = 0.80&ndash;0.92, AUROC/AP/F1 are predicted with mean absolute errors of 0.008&ndash;0.070, and AUROC improves by up to +0.20 on unseen epitopes/variants.</li>
	<li>- Applied retrospectively to five published TCR, BCR, MHC&ndash;peptide and small-molecule studies, CaliPPer raises true discovery rates in all five (e.g. 0/5 &rarr; 3/5 confirmed neoantigens).</li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="structured medimg">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">Med Image Anal</div><div class="jz-fig-media">
<img src="images/pubs/web/DRDM-graphic_abstract.jpg" loading="lazy" alt="" width="900" height="346" title="The graphic abstract of Deformation-Recovery Diffusion Model.">
<span class="jz-m" style="width:100%"><video muted loop playsinline preload="none" poster="images/pubs/web/drdm_demo-poster.jpg" data-src="images/pubs/web/drdm_demo.mp4" width="480" height="482" title="An examplar DRDM result"></video></span>
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="medimg" %}</div>

[Deformation-Recovery Diffusion Model (DRDM): Instance Deformation for Image Manipulation and Synthesis](https://jianqingzheng.github.io/def_diff_rec/)
{: .jz-title}

<div class="inline-container">
<a href="https://jianqingzheng.github.io/def_diff_rec/"><img alt="Website" src="https://img.shields.io/website?url=https%3A%2F%2Fjianqingzheng.github.io%2Fdef_diff_rec%2F&up_message=online&up_color=darkcyan&down_message=offline&down_color=darkgray&label=Project%20Page"></a>
<a href="https://doi.org/10.1016/j.media.2026.103987"><img src="https://img.shields.io/badge/DOI-10.1016%2Fj.media.2026.103987-darkyellow" alt="DOI"></a>
<a href="https://doi.org/10.48550/arXiv.2407.07295"><img src="https://img.shields.io/badge/arXiv-2407.07295-b31b1b.svg" alt="arXiv"></a>
<a href="https://github.com/jianqingzheng/def_diff_rec"><img src="https://img.shields.io/github/stars/jianqingzheng/def_diff_rec?style=social&label=Code+★" alt="code"></a>
<a href="https://colab.research.google.com/github/jianqingzheng/def_diff_rec/blob/main/def_diff_rec.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" /></a>
</div>

**J. Q. Zheng**<abbr title="equal contribution">†</abbr><abbr class="jz-corr" title="Corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, Y. Mo<abbr title="equal contribution">†</abbr>, Y. Sun, J. Li, F. Wu, Z. Wang, T. Vincent, B. W. Papiez
{: .jz-authors}

- This is the **first study** to explore diverse deformation generation for one specific image without an atlas image.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- A novel diffusion model is proposed based on deformation diffusion and recovery. </li>
	<li>- The model generates diverse and realistic deformation for each instance image. </li>
	<li>- A random and reasonable deformation field sampling method is proposed for training. </li>
	<li>- The model enables and improves data augmentation in few-shot segmentation.</li>
	<li>- The model enables and improves data synthesis for registration model training. </li>
</ul>
</div>
</div>
</div>


<div class='paper-box' data-tags="structured medimg">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">Med Image Anal</div><div class="jz-fig-media">
<img src="images/pubs/web/RAN-graphic_abstract.jpg" loading="lazy" alt="" width="900" height="344" title="The graphic abstract of Residual Aligner Network.">
<span class="jz-m" style="width:100%"><video muted loop playsinline preload="none" poster="images/pubs/web/deformable_reg-poster.jpg" data-src="images/pubs/web/deformable_reg.mp4" width="896" height="720" title="An examplar deformable registration result"></video></span>
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="medimg" %}</div>

[Residual Aligner-based Network (RAN): Motion-Separable Structure for Coarse-to-fine Discontinuous Deformable Registration](https://jianqingzheng.github.io/res_aligner_net/)
{: .jz-title}

<div class="inline-container">
<a href="https://jianqingzheng.github.io/res_aligner_net/"><img alt="Website" src="https://img.shields.io/website?url=https%3A%2F%2Fjianqingzheng.github.io%2Fres_aligner_net%2F&up_message=online&up_color=darkcyan&down_message=offline&down_color=darkgray&label=Project%20Page"></a>
<a href="https://doi.org/10.1016/j.media.2023.103038"><img src="https://img.shields.io/badge/DOI-10.1016%2Fj.media.2023.103038-darkyellow" alt="DOI"></a>
<a href="https://arxiv.org/abs/2203.04290"><img src="https://img.shields.io/badge/arXiv-2203.04290-b31b1b.svg" alt="arXiv"></a>
<a href="https://github.com/jianqingzheng/res_aligner_net"><img src="https://img.shields.io/github/stars/jianqingzheng/res_aligner_net?style=social&label=Code+★" alt="code"></a>
<a href="https://colab.research.google.com/github/jianqingzheng/res_aligner_net/blob/main/res_aligner_net.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" /></a>
<div class="dropdown">
<button class="dropdown-button"><i class='fas fa-blog' style='color:white'></i> Related Blogs </button>
<div class="dropdown-content">
    <a href="https://blog.csdn.net/amusi1994/article/details/135903644">CSDN博客</a>
    <a href="https://mp.weixin.qq.com/s/QV_MiNLzZMpKNw1vy_0yXA">CVer公众号</a>
</div>
</div>
</div>

**J. Q. Zheng**<abbr class="jz-corr" title="Corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, Z. Wang, B. Huang, N. H. Lim, B. W. Papiez
{: .jz-authors}

- This is the **first quantitative investigation** of deep learning methods for **discontinuous deformable registration**.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- The proposed RAN obtains the state-of-the-art accuracy and better efficiency. </li>
	<li>- Motion separability quantifies upper limit of the predictable motions' difference. </li>
	<li>- Motion-Separable structure is used for a higher motion separability. </li>
	<li>- Multi-head mask is used to disentangle the motions of different organs.</li>
	<li>- Confidence weight is estimated to the weight and refine the predicted motions. </li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="reliable medimg">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">IEEE Trans. Signal Proc.</div><div class="jz-fig-media">
<img src="images/pubs/web/tsp-vae-framework.jpg" loading="lazy" alt="" width="900" height="496" title="Structure of the VAE-like framework for Bayesian inference with a non-linear forward model.">
<img src="images/pubs/web/tsp-fig7-asl.jpg" loading="lazy" alt="" width="900" height="467" title="Real ASL data: perfusion and ATT maps estimated by analytical VB and the VAE-like structure, using (a) the general and (b) the dispersion kinetic model.">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="reliable" %}{% include tag.html t="medimg" %}</div>

[Bayesian Inference for Non-Linear Forward Model by Using a VAE-Based Neural Network Structure](https://doi.org/10.1109/TSP.2024.3374115)
{: .jz-title}

<div class="inline-container">
<a href="https://doi.org/10.1109/TSP.2024.3374115"><img src="https://img.shields.io/badge/DOI-10.1109%2FTSP.2024.3374115-darkyellow" alt="DOI"></a>
</div>

Y. Zhang, **J. Q. Zheng**, M. Chappell<abbr class="jz-corr" title="Corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>
{: .jz-authors}

- A VAE-like network that performs **Bayesian parameter and uncertainty estimation** for **any non-linear forward model**, amortising inference across voxels and datasets.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- Latent variables are tied to the physical parameters of the forward model, which serves as the decoder. </li>
	<li>- A new loss function and a two-stage sampling strategy enable uncertainty estimation during training. </li>
	<li>- Evaluated on a toy example and two arterial spin labelling (ASL) perfusion MRI models. </li>
	<li>- Accuracy comparable to analytical VB and MCMC, with a hundred-fold speed-up (~100 ms per image). </li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="structured medimg">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">CMIG + MICCAIW 2020</div><div class="jz-fig-media">
<img src="images/pubs/web/dnet-graphic_abstract.jpg" loading="lazy" alt="" width="900" height="359" title="D-net can align two CT volume from arbitrary orientation.">
<img src="images/pubs/web/cartilage_area.jpg" loading="lazy" alt="" width="900" height="611" title="The subtraction between aligned CT scans with and without contrast enhancement highlights the cartilage area.">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="medimg" %}</div>

[Accurate volume alignment of arbitrarily oriented tibiae based on a mutual attention network for osteoarthritis analysis](https://www.sciencedirect.com/science/article/pii/S0895611123000228)
{: .jz-title}
\| 
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.compmedimag.2023.102204-darkyellow)](https://doi.org/10.1016/j.compmedimag.2023.102204)
[![Patent](https://img.shields.io/badge/Patent-pending-orange)]()

[D-net: siamese based network for arbitrarily oriented volume alignment](https://link.springer.com/chapter/10.1007/978-3-030-61056-2_6)
{: .jz-title}
\| 
[![DOI](https://img.shields.io/badge/DOI-10.1007%2F978--3--030--61056--2__6-darkyellow)](https://doi.org/10.1007/978-3-030-61056-2_6)
[![arXiv](https://img.shields.io/badge/arXiv-2101.10248-b31b1b.svg)](https://arxiv.org/abs/2101.10248)

**J. Q. Zheng**<abbr class="jz-corr" title="Corresponding author"><i class="fas fa-envelope" aria-hidden="true"></i><span class="jz-sr">*</span></abbr>, N. H. Lim, B. W. Papiez
{: .jz-authors}

- It is the **earliest work** that applies the **attention mechanism** to **image registration**, enabling **sub-voxel errors** even from an arbitrary initial orientation.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- Alignment of arbitrary oriented CT volumes allows extraction of contrasted cartilage.</li>
	<li>- Only proposed D-net achieved accurate alignment of arbitrary oriented volumes.</li>
	<li>- D-net extracts the common features and the spatial information via Siamese structure.</li>
	<li>- Mutual attention enhances long-range connection between two-branch D-net structure.</li>
	<li>- The alignment framework may be generalizable for multiple longitudinal studies.</li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="structured medimg">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">ICRA 2020</div><div class="jz-fig-media">
<span class="jz-m" style="width:49%"><img src="images/pubs/web/125-poster.jpg" data-gif="images/pubs/125.gif" alt="" width="512" height="512" title="The dilation setting (1,2,5...) in DeepLab results in a smaller receptive field even though with more layers."></span>
<span class="jz-m" style="width:49%"><img src="images/pubs/web/139-poster.jpg" data-gif="images/pubs/139.gif" alt="" width="512" height="512" title="Our dilation setting (1,3,9...) in ACNN results in a larger receptive field with fewer layers." id="acnn_rf"></span>
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="medimg" %}</div>

[ACNN: a Full Resolution DCNN for Medical Image Segmentation](https://doi.org/10.1109/ICRA40945.2020.9197328)
{: .jz-title}

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICRA40945.2020.9197328-darkyellow)](https://doi.org/10.1109/ICRA40945.2020.9197328)
[![arXiv](https://img.shields.io/badge/arXiv-1901.09203-b31b1b.svg)](https://arxiv.org/abs/1901.09203)
[![](https://img.shields.io/github/stars/XiaoYunZhou27/ACNN?style=social&label=Code+★)](https://github.com/XiaoYunZhou27/ACNN)

X. Y. Zhou<abbr title="equal contribution">†</abbr>, **J. Q. Zheng**<abbr title="equal contribution">†</abbr>, P. Li, G. Z. Yang
{: .jz-authors}

- A **pooling-free network structure** is proposed to achieve **full-resolution** feature processing using a **theoretically optimal dilation setting** for a larger receptive field, which achieves a **higher accuracy** even with **fewer parameters**.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>- The left figure shows the receptive field with the dilation setting (1,2,5...) used for DeepLab.</li>
	<li>- The right figure shows the receptive field with the dilation setting (1,3,9...) used for our ACNN.</li>
	<li>- Our setting achieves larger receptive field with the same number of layers.</li>
</ul>
</div>
</div>
</div>


<div class='paper-box' data-tags="structured surgery">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">ICRA 2019</div><div class="jz-fig-media">
<span class="jz-m" style="width:50%"><video muted loop playsinline preload="none" poster="images/pubs/web/demo-recover-poster.jpg" data-src="images/pubs/web/demo-recover.mp4" width="524" height="484" title="The 3D abdominal aortic center line recovered from one 2D X-ray image."></video></span>
<span class="jz-m" style="width:48%"><video muted loop playsinline preload="none" poster="images/pubs/web/demo-visual-poster.jpg" data-src="images/pubs/web/demo-visual.mp4" width="480" height="480" title="How it looks like when a catheter moves along the recovered center line of aorta."></video></span>
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="surgery" %}</div>

[Towards 3D Path Planning from a Single 2D Fluoroscopic Image for Fenestrated Endovascular Aortic Repair](https://ieeexplore.ieee.org/abstract/document/8793918)
{: .jz-title}

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICRA.2019.8793918-darkyellow)](https://ieeexplore.ieee.org/abstract/document/8793918/)
[![arXiv](https://img.shields.io/badge/arXiv-1809.05955-b31b1b.svg)](https://arxiv.org/abs/1809.05955)
[![code](https://img.shields.io/github/stars/jianqingzheng/path_planning_for_FEVAR?style=social&label=Code+★)](https://github.com/jianqingzheng/path_planning_for_FEVAR)

**J. Q. Zheng**, X. Y. Zhou, C. Riga, G. Z. Yang
{: .jz-authors}

- The first **real-time framework** of 3D intra-operative AAA skeleton instantiation from a single 2D AAA fluoroscopic image is proposed for **3D robotic path planning**, achieving **sub-pixel error** in the clinical data.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li> - Left: the 3D abdominal aortic center line recovered from one 2D X-ray image. </li>
	<li> - Right: how it looks like when a catheter moves along the recovered center line of aorta.</li>
</ul>
</div>
</div>
</div>

<div class='paper-box' data-tags="structured surgery">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">MICCAI 2022</div><div class="jz-fig-media">
<img src="images/pubs/web/m3depth_framework.jpg" loading="lazy" alt="" width="900" height="442">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="structured" %}{% include tag.html t="surgery" %}</div>

[Self-Supervised Depth Estimation in Laparoscopic Image using 3D Geometric Consistency](https://doi.org/10.1007/978-3-031-16449-1_2)
{: .jz-title}

[![DOI](https://img.shields.io/badge/DOI-10.1007%2F978--3--031--16449--1__2-darkyellow)](https://doi.org/10.1007/978-3-031-16449-1_2)
[![arXiv](https://img.shields.io/badge/arXiv-2208.08407-b31b1b.svg)](https://arxiv.org/abs/2208.08407)
[![code](https://img.shields.io/github/stars/br0202/M3Depth?style=social&label=Code+★)](https://github.com/br0202/M3Depth)
[![code](https://img.shields.io/github/stars/br0202/SL-Decoder?style=social&label=Data+★)](https://github.com/br0202/SL-Decoder)

B. Huang, **J. Q. Zheng**, A. Nguyen, C. Xu, I. Gkouzionis, K. Vyas, D. Tuch, S. Giannarou, D. S. Elson
{: .jz-authors}

<div class="small-box">
<ul>
	<li>- Most recent depth estimation work focused on the left-right consistency in 2D and ignored valuable inherent 3D information on the object in real world coordinates, meaning that the left-right 3D geometric structural consistency is not fully utilized. </li>
	<li>- To overcome this limitation, we present M3Depth, a self-supervised depth estimator to leverage 3D geometric structural information hidden in stereo pairs while keeping monocular inference. </li>
	<li>- The method also removes the influence of border regions unseen in at least one of the stereo images via masking, to enhance the correspondences between left and right images in overlapping areas. </li>
	<li>- Extensive experiments show that our method outperforms previous self-supervised approaches on both a public dataset and a newly acquired dataset by a large margin, indicating a good generalization across different samples and laparoscopes.</li>
</ul>
</div>

</div>
</div>


<div class='paper-box' data-tags="sciai immuno">
<div class='paper-box-image'><div class="jz-fig"><div class="badge">Cell Research</div><div class="jz-fig-media">
<img src="images/pubs/web/xbcrnet.jpg" loading="lazy" alt="" width="900" height="1502">
</div><div class="jz-fig-hint"></div></div></div>
<div class='paper-box-text' markdown="1">
<div class="jz-card-tags">{% include tag.html t="sciai" %}{% include tag.html t="immuno" %}</div>

[Deep learning-based rapid generation of broadly reactive antibodies against SARS-CoV-2 and its Omicron variant](https://www.nature.com/articles/s41422-022-00727-6)
{: .jz-title}

<div class="inline-container">
<a href="https://jianqingzheng.github.io/XBCR-net/">
    <img alt="Website" src="https://img.shields.io/website?url=https%3A%2F%2Fjianqingzheng.github.io%2FXBCR-net%2F&up_message=online&up_color=darkcyan&down_message=offline&down_color=darkgray&label=Project%20Page">
</a>
<a href="https://www.nature.com/articles/s41422-022-00727-6"><img src="https://img.shields.io/badge/DOI-10.1038%2Fs41422--022--00727--6-darkyellow" alt="DOI"></a>
<a href="https://github.com/jianqingzheng/XBCR-net"><img src="https://img.shields.io/github/stars/jianqingzheng/XBCR-net?style=social&label=Code+★" alt="GitHub stars"></a>
<a href="https://colab.research.google.com/github/jianqingzheng/XBCR-net/blob/main/XBCR_net.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Explore XBCR-net in Colab"></a>
<div class="dropdown">
<button class="dropdown-button"><i class='fas fa-blog' style='color:white'></i> Related Blogs </button>
<div class="dropdown-content">
    <a href="https://mp.weixin.qq.com/s/fDeRXs8Cq0L_LzYvZlI1iA">iNature公众号</a>
    <a href="https://www.jianshu.com/p/738566843214">简书</a>
</div>
</div>
<div class="dropdown">
<button class="dropdown-button" style="background-color: #3f003f"><i class='fas fa-globe' style='color:white'></i> Related News </button>
<div class="dropdown-content">
    <a href="https://eng.ox.ac.uk/case-studies/artificial-intelligence-and-big-data-help-rapid-screening-antibodies">eng.ox.ac.uk</a>
    <a href="https://en.nankai.edu.cn/2022/1115/c22796a495042/page.htm">news.nankai.edu</a>
    <a href="https://www.toutiao.com/article/7156887617291092480/?wid=1710118034547">今日头条</a>
    <a href="https://www.sohu.com/a/588753859_183834">搜狐网</a>
</div>
</div>
</div>

H. Lou<abbr title="equal contribution">†</abbr>, **J. Q. Zheng**<abbr title="equal contribution">†</abbr>, X. Fang, Z. Liang, M. Zhang, Y. Chen, C. Wang, and X. Cao. 
{: .jz-authors}

- The **first** deep learning method is proposed for predicting **cross-reactive antibodies**, using <a href="/#acnn_rf">ACNN</a> structure for feature extraction.
{: .jz-highlight}

<div class="small-box">
<ul>
	<li>a. The features of the amino acid sequences of VH, VL and RBD sequences were extracted, localized and max-pooled to be concatenated together as input to the fully connected layers. 
	The active features in the latent space were then processed by Multi-Layer Perceptron to predict the binding probability of antibody to multiple antigens. 
	The impact score of VH, VL and RBD is calculated on the local histogram impact score map, representing how much weight is given to the specified amino acids on VH, VL (y axis) and RBD (x axis). 
	Prediction results are evaluated by Precision-Recall curves of ACNN (Violet), Transformer (Gray), FCN (Red) and CNN (Blue). 
	</li>
	<li>b. The HCDR3 sequences of the predicted SARS-CoV-2 and Omicron variant binders are clustered by using an 80% sequence similarity. 
	Cluster size represents the number of BCR sequences in the cluster. 
	For each expanded cluster, the HCDR3 sequences are visualized as a sequence logo plot, where y-axis represents the frequency of the individual amino acid at the corresponding position in x-axis. 
	The frequency of the dominating VH gene is listed above the logo. 
	</li>
	<li>c. Circos plot showing the frequency of antibodies encoded by the specified V region to J region pairing of the pan-SARS2 sequences. 
	</li>
	<li>d. The diversity of the four groups of BCR repertoire is analyzed, which is linked to the sample number of each group. 
	</li>	
	<li>e. Binding of the predicted cross-reactive antibodies to RBD of SARS-CoV-2 and Omicron variants (left panel) was examined by ELISA. 
	Representative OD reading is plotted as heatmap ranging from 0.05 to 5.0, and OD of 0.1 is used as cut-off value (n = 3 per group). 
	</li>
	<li>f. The SARS-CoV-2 Omicron variant (BA.1) pseudovirus neutralization curves of XBN-1, XBN-6 and XBN-11 mAbs were generated from luciferase readings at 8 dilutions (n = 3). 
	</li>
	<li>g. HCDR3 sequences of the XBN-1 and XBN-11 are aligned with the most convergent anti-SARS-CoV-2 antibodies from the published studies. 
	</li>
	<li>h. The HCDR3 sequence frequency of the dominant cluster (encoded by IGHV3-30 and IGKV1-13) of the pan-SARS group is shown.
	</li>
</ul>
</div>
</div>
</div>

<p class="jz-empty" id="project-empty" style="display:none">No selected projects under this tag yet.</p>

<script>
(function () {
  var cards = document.querySelectorAll('.paper-box[data-tags]');
  var sel = document.getElementById('project-select');
  function has(card, f) { return f === 'all' || (' ' + card.getAttribute('data-tags') + ' ').indexOf(' ' + f + ' ') >= 0; }
  function count(f) { var n = 0; cards.forEach(function (c) { if (has(c, f)) n++; }); return n; }
  // counts are computed from the cards on the page, so they update automatically
  Array.prototype.forEach.call(sel.querySelectorAll('option'), function (o) {
    o.textContent = o.textContent + ' (' + count(o.value) + ')';
  });
  // ---- Figures: collapse long image columns to the text height; click to expand ----
  var canHover = window.matchMedia('(hover: hover)').matches;
  function layoutFig(c) {
    var fig = c.querySelector('.jz-fig'), media = fig && fig.querySelector('.jz-fig-media');
    var txt = c.querySelector('.paper-box-text');
    if (!media || !txt) return;
    var full = media.scrollHeight;
    var side = txt.getBoundingClientRect().left >= fig.getBoundingClientRect().right - 1;
    var cap = Math.max(260, side ? txt.offsetHeight : media.offsetWidth * 0.75);
    var long = full > cap + 60;
    fig.classList.toggle('jz-collapsible', long);
    if (!long) { media.style.maxHeight = ''; fig.classList.remove('jz-collapsed', 'jz-expanded'); return; }
    if (!fig.classList.contains('jz-expanded')) fig.classList.add('jz-collapsed');
    media.style.maxHeight = fig.classList.contains('jz-expanded') ? full + 'px' : cap + 'px';
    fig.querySelector('.jz-fig-hint').textContent = fig.classList.contains('jz-expanded') ? 'Click to collapse' : 'Click to expand';
  }
  // Card tags: top-right of the card when the image column is taller than the text,
  // otherwise as the first row of the text column.
  function placeTag(c) {
    var img = c.querySelector('.paper-box-image'), txt = c.querySelector('.paper-box-text');
    if (!img || !txt) return;
    c.classList.remove('jz-tags-top');
    var tg = c.querySelector('.jz-card-tags');
    var a = img.getBoundingClientRect(), b = txt.getBoundingClientRect();
    var room = b.top - c.getBoundingClientRect().top;
    var need = (tg ? tg.offsetHeight : 20) + 16;
    if (b.left >= a.right - 1 && a.height > b.height && room >= need) c.classList.add('jz-tags-top');
  }
  function placeTags() {
    cards.forEach(function (c) { if (c.style.display === 'none') return; layoutFig(c); placeTag(c); });
  }
  document.querySelectorAll('.jz-fig').forEach(function (fig) {
    fig.addEventListener('click', function () {
      if (!fig.classList.contains('jz-collapsible')) return;
      var ex = fig.classList.toggle('jz-expanded');
      fig.classList.toggle('jz-collapsed', !ex);
      var c = fig.closest('.paper-box'); layoutFig(c); setTimeout(function () { placeTag(c); }, 420);
    });
  });
  // ---- Motion: static poster by default; play video / GIF on hover (tap on touch screens) ----
  function play(m) {
    var v = m.querySelector('video'), g = m.querySelector('img[data-gif]');
    if (v) { if (!v.src) v.src = v.getAttribute('data-src'); var p = v.play(); if (p && p.catch) p.catch(function () {}); }
    if (g) { if (!g.dataset.poster) g.dataset.poster = g.src; g.src = g.getAttribute('data-gif'); }
    m.classList.add('jz-playing');
  }
  function stop(m) {
    var v = m.querySelector('video'), g = m.querySelector('img[data-gif]');
    if (v) v.pause();
    if (g && g.dataset.poster) g.src = g.dataset.poster;
    m.classList.remove('jz-playing');
  }
  document.querySelectorAll('.jz-m').forEach(function (m) {
    if (canHover) {
      m.addEventListener('mouseenter', function () { play(m); });
      m.addEventListener('mouseleave', function () { stop(m); });
    } else {
      m.addEventListener('click', function () { m.classList.contains('jz-playing') ? stop(m) : play(m); });
    }
  });
  function apply(f) {
    var shown = 0;
    cards.forEach(function (c) { var ok = has(c, f); c.style.display = ok ? '' : 'none'; if (ok) shown++; });
    sel.value = f;
    sel.classList.toggle('active', f !== 'all');
    var opt = sel.options[sel.selectedIndex];
    var isM = !!opt && opt.parentNode.label === 'Methodology';
    sel.classList.toggle('is-method', isM);
    var clr = document.getElementById('project-clear');
    if (clr) { clr.disabled = (f === 'all'); clr.classList.toggle('active', f !== 'all'); clr.classList.toggle('is-method', isM); }
    document.getElementById('project-empty').style.display = shown ? 'none' : '';
    placeTags();
  }
  sel.addEventListener('change', function () { apply(sel.value); });
  document.getElementById('project-clear').addEventListener('click', function () { apply('all'); });
  document.addEventListener('click', function (e) {
    var el = e.target.closest('[data-filter]');
    if (el) apply(el.getAttribute('data-filter'));
  });
  window.addEventListener('load', placeTags);
  window.addEventListener('resize', placeTags);
  placeTags();
  var m = /[?&]tag=([a-z]+)/.exec(window.location.search);
  if (m) apply(m[1]);
})();
</script>

<script>
  // Author lines stay on one line; fade whichever edge still hides names.
  (function () {
    function upd(el) {
      var max = el.scrollWidth - el.clientWidth;
      el.classList.toggle('jz-more-right', el.scrollLeft < max - 2);
      el.classList.toggle('jz-more-left', el.scrollLeft > 2);
    }
    var els = document.querySelectorAll('.jz-authors');
    els.forEach(function (el) { el.addEventListener('scroll', function () { upd(el); }, { passive: true }); upd(el); });
    window.addEventListener('resize', function () { els.forEach(upd); });
    window.addEventListener('load', function () { els.forEach(upd); });
  })();
</script>

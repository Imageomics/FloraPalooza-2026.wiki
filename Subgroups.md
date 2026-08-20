# Project Subgroups

Please document your subgroup(s) here, following the template:

## Subgroup \<NUMBER\>: \<SUBGROUP TITLE\>

Short description of the rationale and objective for your subgroup. You can include links to supplementary documentation that already exists.

**Goal:** A succinct enumeration of what the group aims to accomplish

**Members:**

- \<GROUP MEMBER1\>
- \<GROUP MEMBER2\>

etc

**Outcomes**: Document and/or link outcomes or results here when accomplished.


***
## Subgroup 1: ViTrees

We plan to use NEON tree crown data as ground truth for testing structural info extraction in the hopes of extending the technique to less well-documented areas.

**Goal:** Extract land-use history from RGB images of tree crowns.

**Members:**

- Jacob Beattie
- Indra Boving
- Elizabeth Campolongo
- Alyson East
- Kim Landsbergen
- Fangxun Liu

**Outcomes**: We found that NEON AOP RGB imagery in conjunction with DINOv3-SAT493 is able to accurately classify land-use history in Harvard Forest, specifically in more recent years (<= 40 years). Additionally, our proposed workflow is easily extendable, allowing for additional data or alternative data sources to be easily used to produce similar results at different scales.

**Repo:** https://github.com/Imageomics/SAtrEes


## Subgroup 2: HypeRGB Specimen Classification

We plan to integrate **Hype**rspectral (point spectra) and **RGB** images from herbarium specimens to build multimodal classification models and assess the classification accuracy of species identifications.

**Goal:** Multimodal model(s) integrating hyperspectral and RGB image data to classify species ID from herbarium specimens

**Members:**

- Brian Sanderson
- Cornelius Nichodemus
- Jean Allen
- Oluwatobi Oso
- Carly Vroom
- Noehmi Huanca-Nunez
- Praneeth Reddy Mallupalli
- Will Weaver
- Felipe Zapata
- Aaron Lee

**Outcomes**: We characterized cross-group and developmental variation across species and taxonomic groups in hyperspectral reflectance spectra and RGB images. Using these data, we developed single-mode and multimodal approaches to specimen image classification. We found improvements in performance metrics when moving from single-mode to multimodal contexts. We also tested multiple approaches to classifying specimens to varying taxonomic scales (e.g. order, family). Finally, we extended our analytical approach for species ID classification to fresh spectra and fresh leaf images.

**Repo**: https://github.com/Imageomics/HypeRGB/

## Subgroup 3: Plot Diversity

Can Computer vision (bioclip) provide accurate plant species diversity data from RGB quadrat images? How similar is the diversity estimate compared with human observers?

**Goal:** Use bioclip moving window to identify species richness within NEON plot images, bonus to scale abundance. 

**Members:**

- Dave Barnett
- Leanna House
- Jianyang Gu
- Braedon Lineman
- Eugene P. Law
- Sooyoung Jeon
- Arpita Chowdhury

Github: https://github.com/Imageomics/PlotDiversiVision

**Outcomes**: Document and/or link outcomes or results here when accomplished.

## Subgroup 4: Leaf Damage Detection

Detecting damage on leaves, in-situ.

### Subgroup 4a(griculture)

TBA: Short description of the rationale and objective for your subgroup. You can include links to supplementary documentation that already exists.

**Goal:** Detecting herbicide damage to weeds and crops.

**Members:**

- Lalit Pun Magar
- Eugene P. Law
- Matthew Thompson
- Net Zhang

**Outcomes**: TBA

**Repo:** https://github.com/Imageomics/AgDamage

### Subgroup 4b(utterflies)

Insects eating plants is a fundamental step in food webs, so it is important to monitor and understand how these interactions may change with environmental changes. Caterpillars are often cryptic and not well-represented in museum collections because they don’t preserve well; can we learn about plant/insect interactions just from looking at the plants? 

**Goal:** Detect damage to Milkweed leaves by Monarch butterflies.

**Members:**

- Elizabeth Campolongo
- Dylan MacArthur-Waltz
- Net Zhang

**Outcomes**: TBA

**Repo:** https://github.com/Imageomics/got-milk-monarchs

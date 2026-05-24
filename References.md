# References

This page collects the canonical public references behind the project,
grouped by role: the project's own publications, the LDA / topic
modelling foundations, the hyperspectral and segmentation literature,
the public datasets, the modern PTM-on-HSI line of work, and the
software stack.

A more complete bibliographic trail with per-paper provenance and
"what this repo inherits" notes lives in
[`legacy/papers/CITATIONS.md`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/legacy/papers/CITATIONS.md).

## 1. Project Publications

These are the three peer-reviewed papers the project is built on.

- Egaña, A. F., **Santibáñez-Leal, F. A.**, Vidal, C., Díaz, G.,
  Liberman, S., Ehrenfeld, A. (2020). *A Robust Stochastic Approach
  to Mineral Hyperspectral Analysis for Geometallurgy*. **Minerals**
  10(12), 1139.
  [doi](https://doi.org/10.3390/min10121139) ·
  [open access](https://www.mdpi.com/2075-163X/10/12/1139)
- **Santibáñez-Leal, F. A.**, Ehrenfeld, A., Garrido, F., Navarro, F.,
  Egaña, Á. (2022). *Geometallurgical estimation of mineral samples
  from hyperspectral images and statistical topic modelling*. 18th
  International Conference on Mineral Processing and Geometallurgy
  (Procemin Geomet).
  [ResearchGate publication 369708272](https://www.researchgate.net/publication/369708272)
- Ehrenfeld, A., Egaña, Á. F., **Santibáñez-Leal, F.**, Garrido, F.,
  Ojeda, M., Townley, B., Navarro, F. (2023). *HIDSAG: Hyperspectral
  Image Database for Supervised Analysis in Geometallurgy*.
  **Scientific Data** 10, 164.
  [doi](https://doi.org/10.1038/s41597-023-02061-x) ·
  [open access](https://www.nature.com/articles/s41597-023-02061-x).
  Author order and article number reconciled against the published
  record on 2026-05-24.

ORCID: [0000-0002-0150-3246](https://orcid.org/0000-0002-0150-3246).
Personal publications page:
<https://fsantibanezleal.github.io/publications/>.

## 2. Earlier Work By The Author Relevant To The Project

These papers shape the design discipline of the repo (sampling
strategies, sparse reconstruction, multi-pixel descriptors) without
being topic-modelling work themselves.

- Calderón, H., **Santibáñez-Leal, F.** et al. (2016). *Channelized
  facies recovery based on weighted compressed sensing*. **IEEE SAM
  2016**. [doi](https://doi.org/10.1109/SAM.2016.7569627)
- Calderón, H., Silva, J. F., Ortiz, J. M., Egaña, Á.,
  **Santibáñez-Leal, F.** (2019). *Geological Facies Recovery Based on
  Weighted ℓ₁-Regularization*. **Mathematical Geosciences**.
  [doi](https://doi.org/10.1007/s11004-019-09825-5)
- **Santibáñez-Leal, F.**, Silva, J. F., Ortiz, J. M. (2019). *Sampling
  Strategies for Uncertainty Reduction in Categorical Random Fields*.
  **Mathematical Geosciences**.
  [doi](https://doi.org/10.1007/s11004-018-09777-2)
- **Santibáñez-Leal, F.** (2019). *An information-theoretic sampling
  strategy for the recovery of geological images*. PhD dissertation,
  Universidad de Chile.
  [Repository handle](http://repositorio.uchile.cl/handle/2250/175050)
- **Santibáñez-Leal, F.**, Ortiz, J. M., Silva, J. F. (2020).
  *Ore-Waste Discrimination with Adaptive Sampling Strategy*. **Natural
  Resources Research**.
  [doi](https://doi.org/10.1007/s11053-020-09625-3)
- **Santibáñez-Leal, F.**, Jara, C. F., Ehrenfeld, A., Egaña, Á.,
  Vidal, C. (2020). *Multi Pixel Stochastic Approach to Mineral
  Samples Spectral Analysis for Geometallurgical Modeling*. **Procemin
  Geomet 2020**.
  [Gecamin proceedings](https://gecamin.com/procemin.geomet/index.php#home)

## 3. LDA / Topic Modelling Foundations

- Blei, D. M., Ng, A. Y., Jordan, M. I. (2003). *Latent Dirichlet
  Allocation*. **JMLR** 3, 993–1022.
  [doi](http://dx.doi.org/10.1162/jmlr.2003.3.4-5.993)
- Heinrich, G. (2005). *Parameter estimation for text analysis*.
  Technical Report.
- Hoffman, M., Blei, D., Bach, F. (2010). *Online Learning for Latent
  Dirichlet Allocation*. **NIPS 2010**.
- Rehurek, R., Sojka, P. (2010). *Software Framework for Topic
  Modelling with Large Corpora* (gensim). **LREC NLP frameworks
  workshop**.
- Sievert, C., Shirley, K. (2014). *LDAvis: A method for visualizing
  and interpreting topics*. **ACL Workshop on Interactive Language
  Learning**.
- Röder, M., Both, A., Hinneburg, A. (2015). *Exploring the Space of
  Topic Coherence Measures*. **WSDM 2015**.
- Greene, D., O'Callaghan, D., Cunningham, P. (2014). *How Many
  Topics? Stability Analysis for Topic Models*. **ECML-PKDD 2014**,
  LNCS 8724, 498–513.
  [doi](https://doi.org/10.1007/978-3-662-44848-9_32) ·
  [arXiv 1404.4606](https://arxiv.org/abs/1404.4606). Multi-seed
  Hungarian-matching topic-stability protocol used in the
  seed-stability validation step.
- Teh, Y. W., Jordan, M. I., Beal, M. J., Blei, D. M. (2006).
  *Hierarchical Dirichlet Processes*. **JASA** 101.
- Zhai, K., Boyd-Graber, J. (2013). *Online Latent Dirichlet
  Allocation with Infinite Vocabulary*. **ICML** 28(1), 561–569.
- Dieng, A. B., Ruiz, F. J. R., Blei, D. M. (2020). *Topic Modeling in
  Embedding Spaces*. **TACL** 8, 439–453.

## 4. PTM On Hyperspectral Data — Line Of Work

The active research-frontier line that this project tracks. Where a
DOI or arXiv ID is omitted below it should be filled in via the
[research memo](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/docs/research-memo-2026-05.md).

- Wahabzada, M., Mahlein, A.-K., Bauckhage, C., Steiner, U.,
  Oerke, E.-C., Kersting, K. (2015). *Plant Phenotyping Using
  Probabilistic Topic Models: Uncovering the Hyperspectral Language of
  Plants*. **Scientific Reports** 5, 22482.
  [doi](https://doi.org/10.1038/srep22482). The earliest LDA-style
  probabilistic topic model on hyperspectral plant-phenotyping data;
  superseded the earlier ``Scientific Reports / PLOS ONE lineage''
  framing in this list (disambiguated 2026-05-24).
- Zou, S., Zare, A. (2017). *Partial-Membership Latent Dirichlet
  Allocation* (PM-LDA) for hyperspectral unmixing.
- Zare, A. and follow-on works on semi-supervised PM-LDA.
- Borsoi, R. A., Imbiriba, T., Bermudez, J. C. M., Richard, C.,
  Chanussot, J., Drumetz, L., Tourneret, J.-Y., Zare, A.,
  Jutten, C. (2021). *Spectral Variability in Hyperspectral Data
  Unmixing: A Comprehensive Review*. **IEEE Geoscience and Remote
  Sensing Magazine** 9(4), 223–270.
  [doi](https://doi.org/10.1109/MGRS.2021.3071158). Consolidates the
  Samson / Jasper-Ridge / Urban unmixing benchmarks and the modern
  spectral-variability variants tracked by this project.
- Mantripragada, K. et al. (2024). *LDVAE / SpACNN-LDVAE: Latent
  Dirichlet Variational Autoencoders for hyperspectral imagery*.
  **IEEE TGRS** 2024 and arXiv 2311.10701, 2511.17757 (extension).

## 5. Hyperspectral / Multispectral Foundations

- Achanta, R., Shaji, A., Smith, K., Lucchi, A., Fua, P.,
  Susstrunk, S. (2012). *SLIC superpixels compared to state-of-the-art
  superpixel methods*. **IEEE TPAMI** 34(11), 2274–2282.
- Clark, R. N., Roush, T. L. (1984). *Reflectance Spectroscopy:
  Quantitative Analysis Techniques for Remote Sensing Applications*.
  **JGR** 89(B7), 6329–6340.
- Clark, R. N. (1999). *Spectroscopy of Rocks and Minerals, and
  Principles of Spectroscopy*. **USGS Open-File Report 03-395**.
  [pubs.usgs.gov](https://pubs.usgs.gov/of/2003/ofr-03-395/ofr-03-395.html).
  Canonical USGS reference for AVIRIS-Classic Cuprite (NV) f970619
  mineralogy and the absorption-feature catalogue used by the
  topic--USGS matching layer.
- Alain, G., Bengio, Y. (2014). *What Regularized Auto-Encoders
  Learn from the Data-Generating Distribution*. **JMLR** 15(1),
  3563–3593.
  [jmlr.org](https://jmlr.org/papers/v15/alain14a.html). Basis for
  the Deep-Representations argument that CAE / β-VAE reconstruction
  loss tracks data-manifold volume, not class discriminability.
- Schönemann, P. H. (1966). *A Generalized Solution of the
  Orthogonal Procrustes Problem*. **Psychometrika** 31(1), 1–10.
  [doi](https://doi.org/10.1007/BF02289451). Closed-form SVD
  solution for the orthogonal alignment of deep-latent matrices in
  Mathematical-Background §14.
- Munkres, J. (1957). *Algorithms for the Assignment and
  Transportation Problems*. **J. SIAM** 5(1), 32–38.
  [doi](https://doi.org/10.1137/0105003). $O(K^3)$ refinement of
  Kuhn's Hungarian method; the algorithm
  `scipy.optimize.linear_sum_assignment` implements.
- Kruse, F. A. (2012). *Spectral-feature-based analysis of reflectance
  and emission spectral libraries and imaging spectrometer data*.
  **SPIE** XVIII. [doi](https://doi.org/10.1117/12.918233)
- Tarabalka, Y., Benediktsson, J. A., Chanussot, J. (2009).
  *Spectral–spatial classification of hyperspectral imagery based on
  partitional clustering techniques*. **IEEE TGRS** 47(8), 2973–2987.
- Tarabalka, Y., Chanussot, J., Benediktsson, J. (2010). *Segmentation
  and classification of hyperspectral images using watershed
  transformation*. **Pattern Recognition** 43(7), 2367–2379.
  [doi](http://dx.doi.org/10.1016/j.patcog.2010.01.016)
- Theiler, J. P., Gisler, G. (1997). *Contiguity-enhanced k-means
  clustering algorithm for unsupervised multispectral image
  segmentation*. **SPIE**.
- Gersho, A., Gray, R. M. (1992). *Vector Quantization and Signal
  Compression*. **Kluwer Academic Publishers**, Springer International
  Series in Engineering and Computer Science 159.
  [doi](https://doi.org/10.1007/978-1-4615-3626-0). Source of the
  uniform-quantisation distortion bound `D ≤ 1/(12 Q²)` that bounds
  the wordification noise of the `Q`-level band-frequency tokens.
- Villa, A., Chanussot, J., Benediktsson, J. A. (2013). *Unsupervised
  methods for the classification of hyperspectral images with low
  spatial resolution*. **Pattern Recognition** 46(6), 1556–1568.
- Zhu, M. et al. (2020). *Application of hyperspectral technology in
  detection of agricultural products and food: A Review*. **Food Sci.
  Nutr.** 8(10), 5206–5214.
  [doi](https://doi.org/10.1002/fsn3.1852)

## 6. Public Datasets

- Kokaly, R. F. et al. (2017). *USGS Spectral Library Version 7*. USGS
  Data Series 1035. [doi](https://doi.org/10.3133/ds1035)
- ECOSTRESS Spectral Library (NASA/JPL, 2018; supersedes the
  ASTER + JHU spectral library lineage).
  <https://speclib.jpl.nasa.gov/>. Used as a cross-check companion
  to USGS splib07 v7 in the topic--library matching layer.
- Indian Pines — Baumgardner, M. F., Biehl, L. L., Landgrebe, D. A.
  (2015). *220 Band AVIRIS Hyperspectral Image Data Set: June 12,
  1992 Indian Pine Test Site 3*. Purdue University Research
  Repository. [doi](https://doi.org/10.4231/R7RX991C). Authoritative
  archive (the UPV/EHU GIC mirror linked below is the practical
  download point).
- Hyperspectral Remote Sensing Scenes — UPV/EHU GIC research group.
  <https://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes>
- Borsoi, R. et al. — public unmixing benchmarks
  ([github.com/ricardoborsoi](https://github.com/ricardoborsoi)).
- WHU-Hi (Wuhan University) — HanChuan, HongHu, LongKou benchmark
  scenes. Tracked.
- HyRANK Hyperspectral Benchmark Dataset (IEEE GRSS 2018).
- Houston 2013 / 2018 / 2020 — IEEE GRSS Data Fusion Contest. Tracked.
- EuroSAT (Sentinel-2) — Helber, P. et al. (2019). **JSTARS**.
- HIDSAG (this project) — see section 1.

## 6b. Bayesian Inference / Convergence Diagnostics

- Vehtari, A., Gelman, A., Simpson, D., Carpenter, B., Bürkner, P.-C.
  (2021). *Rank-Normalization, Folding, and Localization: An Improved
  R̂ for Assessing Convergence of MCMC (with Discussion)*. **Bayesian
  Analysis** 16(2), 667–718.
  [doi](https://doi.org/10.1214/20-BA1221). Basis for the 4-chain
  default in the Bayesian-method-comparison runs of this project.
- Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A.,
  Rubin, D. B. (2013). *Bayesian Data Analysis* (3rd ed.). Chapman &
  Hall / CRC. ISBN 978-1-4398-4095-5.
- Hoffman, M. D., Gelman, A. (2014). *The No-U-Turn Sampler:
  Adaptively Setting Path Lengths in Hamiltonian Monte Carlo*.
  **JMLR** 15, 1593–1623.
  [url](https://jmlr.org/papers/v15/hoffman14a.html)
- Salvatier, J., Wiecki, T. V., Fonnesbeck, C. (2016). *Probabilistic
  programming in Python using PyMC3*. **PeerJ Computer Science** 2,
  e55. [doi](https://doi.org/10.7717/peerj-cs.55)

## 7. Software Stack

- Backend: Python 3.12, FastAPI, uvicorn, ORJSON,
  `pydantic-settings`.
- Frontend: TypeScript, React 18, Vite, react-i18next, Zustand.
- Pipeline: numpy, scipy, scikit-learn, scikit-image, gensim, pyLDAvis,
  matplotlib (offline only).
- Plate-notation and SVG diagrams: hand-authored SVG using
  CSS variables for theme awareness.

## 8. Wiki Cross-Links

- [Home](Home)
- [Scientific Thesis and Method](Scientific-Thesis-and-Method)
- [Mathematical Background](Mathematical-Background)
- [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
- [Dataset Families and Sources](Dataset-Families-and-Sources)
- [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows)
- [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)
- [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
- [Public Interactive Subset Layer](Public-Interactive-Subset-Layer)
- [Local Reproduction Guide](Local-Reproduction-Guide)
- [Web App Workflow and GUI](Web-App-Workflow-and-GUI)

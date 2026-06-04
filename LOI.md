# Proposal

---

# Section 1: Applicant Information

## First Name

Ross

---

## Last Name

Barnowski

---

## Email

This email address will be used for all communications and notifications about this proposal.

rossbar@caltech.edu

---

## Organizational or Institutional Affiliation

The applicant's main organizational or institutional affiliation. Note that this may be different from the organization receiving the grant.

California Institute of Technology

---

## Country of Residence

United States

---

## Have you ever received funding as a grantee under the CZI EOSS program?

If you were previously funded by the Chan Zuckerberg Initiative as a PI/grant lead, please select Yes. This field does not impact the evaluation of your proposal.

- ( ) Yes
- (X) No

---

## Organization Name

If the proposal is considered for funding, this will be the organization receiving the grant. Note that this may be different from the main affiliation of the applicant. You will be able to provide additional information during the Full Proposal stage, if invited to apply.

California Institute of Technology

---

## Organization Website

https://www.caltech.edu

---

## Organization Country

United States

---

## Organization Type

- (X) Academic Institution
- ( ) Fiscal sponsor
- ( ) Other Non-profit
- ( ) Industry/company
- ( ) Government

---

# Section 2: Proposal Information

---

## Proposal Title

*60 characters maximum*

Scientific Python: Foundational Support for Life Sciences

---

## Short Summary

Briefly describe the purpose of the proposal and the software project(s) it involves.

*3,000 characters maximum*

Scientific Python (https://scientific-python.org) coordinates the open-source ecosystem at the heart of data-intensive research: NumPy, SciPy, scikit-image, NetworkX, and the hundreds of libraries built on them. In the life sciences, this stack is the foundation beneath scanpy and AnnData (single-cell genomics), napari, cellpose, and StarDist (bioimaging), nilearn and nibabel (neuroimaging), and Biopython. When a single-cell atlas is analyzed or a microscopy pipeline segments cells, foundational Scientific Python libraries do the work underneath.

This is a Track 2 ecosystem initiative. Scientific Python is the coordinating body for the ecosystem in which these projects reside. A single coordinated effort promotes interoperability and shared capabilities across all of them. We propose three axes along which to evolve the ecosystem, in response to new developments in AI, and the changing needs of life-science researchers.

1. Ecosystem coordination for the life sciences. We will convene life-science researchers and package maintainers in a series of summits — beginning with a domain-specific summit to surface concrete needs (missing functionality, performance bottlenecks, interoperability gaps), followed by developer summits that turn those needs into implemented solutions. This connects the researchers who rely on the stack with the people who build and maintain it.

2. Easing the maintenance burden with AI. Foundational libraries are chronically under-maintained relative to their importance. We will develop, document, and trial reusable AI "skills" — agent workflows for routine maintenance such as triage, testing, documentation, and release work — and disseminate them across life-science projects, so maintainers can spend scarce time on science rather than upkeep.

3. Hardware acceleration and AI-readiness. Life-science datasets — single-cell matrices, volumetric imaging — increasingly demand GPUs and integration into AI pipelines. We will advance a cohesive acceleration solution for the ecosystem, extending the Array API and the Scientific Python dispatching library (spatch) so that pure-Python and Cython code can dispatch to GPU and differentiable backends (e.g., JAX), and so the sparse-array workflows central to single-cell analysis scale on modern hardware.

Underpinning all three, we maintain shared community infrastructure: the SPEC process for propagating best practices, the Development Guide and repo-review for code quality and supply-chain security, and the tools at tools.scientific-python.org — which we will expand to serve life-science maintainers.

The PI, Ross Barnowski (Caltech), is a Scientific Python community manager and NetworkX/NumPy contributor, connected to life-science software through the Van Valen Lab (DeepCell). The work is co-developed with Stéfan van der Walt (scikit-image, NumPy), Henry Schreiner (Development Guide, repo-review), and other community members, always after seeking broader ecosystem alignment and core-maintainer buy-in.

---

## Expected Value

If the proposal is successfully funded, what does success look like? We're seeking to understand:
- what type of capabilities the proposal is unlocking for the scientific community;
- how upstream and downstream software will be improved by the proposal;
- how the proposed work supports or implements novel functionality for AI enablement and large-scale data analysis.

*1,500 characters maximum*

Success means the foundational libraries beneath life-science software are demonstrably easier to maintain, faster on modern hardware, and ready to act as components in AI-driven pipelines.

Concretely, we will deliver: (1) a recurring summit series pairing life-science researchers with ecosystem maintainers, producing a prioritized, community-owned roadmap of life-science needs; (2) a published, reusable library of AI maintenance "skills," trialed on real life-science projects, that measurably reduces maintainer effort on triage, testing, and documentation; and (3) ubiquitous hardware-acceleration — via modifications to Cython, the Array API, and spatch dispatching — that lets core libraries and downstream life-science tools run on GPUs and differentiable backends without rewrites.

Because these are upstream dependencies, every improvement propagates downstream: a faster scikit-image or sparse-array implementation accelerates scanpy, napari, and cellpose at once. This unlocks larger single-cell atlases and imaging datasets, GPU-native and differentiable workflows that slot into AI pipelines, and lower maintenance overhead so domain maintainers can focus on science. These accelerated, composable, AI-ready foundations reach the whole life-science community through the libraries they already use.

---

## Landscape Analysis

We are looking for proposals from software projects with demonstrated traction and adoption. Briefly describe other software tools that the audience for this proposal primarily uses (including proprietary alternatives, if they exist), and how the software project(s) in your proposal compare in terms of user base, adoption, functionality, and maturity relative to their target audience. You can add indicators of adoption and usage as needed. Please indicate if the software is used in AI applications and workflows.

*1,500 characters maximum*

For numerical and data-analysis work, life scientists' primary alternatives to the Scientific Python stack are proprietary environments — MATLAB and its toolboxes, commercial imaging suites such as Imaris — and the R/Bioconductor ecosystem for genomics. These are mature but either closed, costly, and hard to compose into AI pipelines, or domain-siloed.

The Scientific Python libraries are the de facto open standard for data-intensive life science. NumPy and SciPy are downloaded hundreds of millions of times per month and are dependencies of essentially every Python life-science tool; scikit-image, NetworkX, and the broader stack underpin scanpy/AnnData (single-cell), napari, cellpose, StarDist (imaging), and nilearn (neuroimaging). They are cited in tens of thousands of papers — the NumPy and SciPy papers (both in Nature) each have well over 30,000 citations.

Crucially for this call, this stack is the substrate of AI in the life sciences: model training and inference pipelines, data loaders, and tools like DeepCell are built on it, and ongoing Array API work already lets these libraries target the GPU and JAX backends used in ML. No proprietary alternative matches its openness, composability, and reach. The ecosystem is widely adopted, and the gap is sustained maintenance and AI-era modernization — addressed by this proposal.

---

## Software Projects to be Supported

In this section you can list up to five open source software projects that will participate in this proposal. You can add projects using the "+Create" button, and include links to their repositories.

<!-- TODO: confirm final slate (left open in planning). Draft recommended set below. -->

1. **scikit-image** — https://github.com/scikit-image/scikit-image
2. **NetworkX** — https://github.com/networkx/networkx
3. **NumPy** — https://github.com/numpy/numpy
4. **SciPy** — https://github.com/scipy/scipy
5. **Scientific Python tools & spatch** — https://github.com/scientific-python/spatch (and https://tools.scientific-python.org)

---

## Categories

Please check up to three tags describing the type of software and its target scientific audience.

**Software type:**
- [ ] Data formats and storage
- [ ] Knowledge representation and ontologies
- [ ] Scientific computing
- [ ] Statistical modeling
- [ ] Workflows and computational pipelines
- [ ] Data visualization
- [ ] Interoperability
- [X] Software ecosystem infrastructure
- [X] Hardware acceleration and scalability
- [ ] Machine learning frameworks
- [ ] Agentic frameworks
- [ ] Benchmarking and evaluation tools

**Scientific domain:**
- [ ] Genomics and transcriptomics
- [ ] Structural and molecular biology
- [ ] Cell and developmental biology
- [ ] Evolutionary biology
- [ ] Immunology
- [ ] Biological and biomedical imaging
- [ ] Bioinformatics and computational biology
- [ ] Synthetic biology
- [ ] Spatial biology
- [ ] Neuroscience
- [ ] Infectious disease and epidemiology
- [ ] Computational drug discovery
- [X] Other

---

## Funding Track

For full instructions about the track for this call, visit the provided link.

- ( ) Track 1: Domain-specific Tools
- (X) Track 2: Foundational Libraries and Ecosystem Initiatives

---

## Statement of PI Involvement

*(Required by the call: confirmation that the PI is a maintainer of the project(s) named, that the work is aligned with the project roadmap, and that it has support from the core maintainer community.)*

The PI, Ross Barnowski, is a community manager for Scientific Python and a contributor to NetworkX and NumPy; he works directly with life-science software through the Van Valen Lab at Caltech (DeepCell). The proposed work is co-developed with core maintainers of the named projects — including Stéfan van der Walt (scikit-image, NumPy) and Henry Schreiner (Scientific Python Development Guide, repo-review) — and is aligned with the published Scientific Python roadmap. The fundable activities have genuine buy-in from the core maintainer community.

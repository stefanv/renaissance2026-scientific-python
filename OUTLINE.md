# Scientific Python (https://scientific-python.org) proposal ideation

- PI: Ross Barnowski at Caltech
- Supported by: Stéfan van der Walt (BIDS, University of California) and Henry Schreiner (scikit-HEP, Princeton)

## Project goals

This proposal is centered around improving the scientific Python
ecosystem for life sciences.  Scientific Python is a project for
better coordinating and supporting the *maintainers* of packages.  We
propose doing this along three primary axes:

- Addressing field-specific deficiencies via coordination (supporting
  domain stacks)
- Easing maintenance burden
- Improving execution on modern hardware

### Ecosystem coordination

We want like to bring together researchers that do data-intensive
research in the life sciences, and learn about what their needs are:
around packages existing in the ecosystem, missing functionality, or
pathways towards utilizing new hardware or technologies. The primary
vehicle for this will be several summits; the first of these will be
domain-specific, whereas latter ones will be developer summits,
bringing developers together to resolve identified concerns & needs.

### AI skills development & dissemination

There is a large ecosystem of open source life science software in the
scientific Python ecosystem.  We know that library authors struggle to
maintain these. We want to help.  We believe one way to ease the
maintenance burden is to identify use cases for applying AI agents to
development.  An accessible mechanism for doing so is to write skills
and trial them in real world scenarios.  We envision helping life
science projects with maintenance, so they can focus on innovations in
their field.

### Technical coordination & quality assurance

It is important that packages stay up to date with latest practices,
technology, and information.  That includes packaging best practices,
supply chain security, new language features, testing & documentation
practices.  We have a community-wide SPEC mechanism whereby we can
write up and communicate such practices, but we also have tools (such
as repo-review) that can be used to propagate good practices across
the ecosystem. We want to better connect life science package authors,
help modernize their packages, and support them to accelerate their
research.

### Ecosystem tools

We develop tools and web infrastructure to support maintainers
(https://tools.scientific-python.org) in accordance to their needs.
We intend to continue maintaining those tools, but also to expand our
offering to better support library maintainers in the life sciences,
based on feedback received at the domain specific summit.

### Specific technical challenges

We constantly keep an eye out for general, acute concerns in the
ecosystem that deserve special attention.  At the moment, one such
concern is *hardware acceleration*. In order to integrate libraries
better into AI pipelines, they should ideally support GPU computing
and be differentiable (e.g., via Jax). Some progress has been made on
dispatching "pure Python" code through the Array API, but technical
barriers remain when dealing with Cython code. Other solutions to
further develop include
[`spatch`](https://github.com/scientific-python/spatch): the
Scientific Python Dispatching library. We plan to coordinate and work
on these efforts—complementing the work of the Array API team—to
widely implement a cohesive acceleration solution for the ecosystem.

## CVs

### Ross

- Long term community member
- NumPy, numpydoc contributor
- NetworkX core team
- Scientific Python community manager
- Biological connection: Van Valen lab (https://vanvalen.caltech.edu)
  which produces https://deepcell.org

### Stéfan

- Founder scikit-image, co-founder Scientific Python
- Core team member: NumPy, SciPy, scikit-image, NetworkX, Jupyter Book

### Henry Schreiner

- repo-review
- Scientific Python Development Guide
- scikit-HEP

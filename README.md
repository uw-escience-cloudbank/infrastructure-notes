# Computational Infrastructure for Data Science Workshops

This is a short guide to choosing computational infrastructure for week-long data science workshops. It is intended for workshop organizers who are planning to run hands-on sessions that require participants to work interactively with code and data. The goal is to provide a consistent and reproducible environment for all participants, while minimizing setup and management overhead.

## Choosing the Right Infrastructure

When selecting computational infrastructure for your workshop, consider the following factors:

- number of participants
- technical skill level of participants
- level of computational resources required (CPU, GPU, memory)
- use of large datasets hosted in specific data centers
- programming languages and software packages needed for the workshop
- amount of cognitive load to switch between multiple platforms and environments

## Option 1: Everyone brings a laptop

**This option is usually good for small groups of fairly technical participants.**

Pros:
- Participants are familiar with their own machines
- No need to manage or maintain additional infrastructure

Cons:
- Inconsistent performance across different machines
- Limited computational resources compared to dedicated infrastructure
- Potential compatibility issues with software requirements & time is better spent on teaching than troubleshooting

If you do go this route, we highly recommend using a 'locked' virtual environment if you want to ensure that all participants have the same software versions and dependencies. This can be achieved using tools like [Pixi](https://pixi.prefix.dev/latest/) for R and Python, or Docker containers for other programming languages (But Docker can be a bit more challenging for participants to set up).

Examples:
- Python Xarray Tutorial: https://tutorial.xarray.dev/overview/get-started.html#on-your-computer


## Option 2: Use a WebAssembly-based platform

**This option works well for workshops with emphemeral tutorial content that does not require large compute resources or persistent data storage needs**

Pros:
- No installation required for participants
- Consistent environment for all participants
- Can run in a web browser, making it accessible from any device

Cons:
- Limited computational resources compared to dedicated infrastructure
- May not support all programming languages or software packages needed. Creating a custom environment can be challenging and time-consuming.
- Hard WebAssembly constraints: ~2 GiB practical RAM limit, no GPU access, single-threaded only (no `multiprocessing`/`threading`), and all notebooks/files are stored in the browser's IndexedDB (ephemeral — lost on cache clears or after 7 days inactivity in Safari). See [WASM.md](WASM.md) for details.

Examples:
- JupyterLite https://jupyterlite.readthedocs.io/en/stable/
    - All the SciKit-Learn examples have a 'LaunchLite' Button https://scikit-learn.org/stable/auto_examples/bicluster/plot_spectral_biclustering.html


## Option 3: Use a custom cloud-based JupyterHub

**This option works well for participants that would benefit from a one-click setup into a differently sized VMs in a specific cloud data center or HPC - for example if your workshop is using NASA's Petabyte scale data hosted in AWS us-west-2.**

Pros:
- Custom reproducible environment encapsulated by a Docker image
- Can scale resources based on the number of participants and their needs
- Can be configured to use specific datasets hosted in cloud data centers
- Can be configured to use GPUs if needed for deep learning or other GPU-intensive tasks

Cons:
- Requires some technical expertise to set up and manage
- Incurs costs based on the number of participants and the resources used

Examples:
- NASA CryoCloud https://cryointhecloud.com
- EarthScope GeoLab https://www.earthscope.org/data/geolab/


## Option 4: Use a managed cloud-based JupyterHub

**This option works well if you do not need to customize the environment and want to minimize setup and management overhead.**

Pros:
    - No need to manage infrastructure or software updates
    - Limited GPU access for certain tutorials
Cons:
    - Limited control over the environment and software versions
    - Proprietary closed-source platforms without service level agreements (SLAs) for uptime and support
    - Time-limited free tiers, low resource limits, and limited storage
    - Limited selection over data center selection

There are a lot of options out there but all tend to provide very limited customization and have time-limited free tiers.

The following table summarizes the current resources and free tier limits of these platforms:

| Platform | Free Tier | CPU | RAM | GPU | Storage | Session / Monthly Limit | Account Required |
|---|---|---|---|---|---|---|---|
| [Google Colab](https://colab.research.google.com/) | ✅ Yes | 2 vCPU | ~12.7 GB | T4 (limited availability) | ~100 GB (temporary, resets per session) | ~12 hrs/session; 90 min idle timeout | Google account |
| [AWS SageMaker Studio Lab](https://studiolab.sagemaker.aws/) | ✅ Yes (manual approval*) | 4 vCPU | 16 GB | NVIDIA T4 | 15 GB persistent | CPU: 4 hrs/session, 8 hrs/day; GPU: 4 hrs/session, 4 hrs/day | Yes (approval required) |
| [GitHub Codespaces](https://github.com/features/codespaces) | ✅ 120 core-hrs/month | 2-core | 8 GB | ❌ None | 15 GB-month | 30 min idle timeout; 120 core-hrs/month (GitHub Free) | GitHub account |
| [Marimo Molab](https://molab.marimo.io/) | ✅ Yes | Browser (WASM) or cloud | Varies | None | Not publicly disclosed | Not publicly disclosed | None (for WASM notebooks) |

/* Use must be approved by AWS and Account requests are typically approved within 1 to 5 business days


Additional Notes:
- GitHub Codespaces can be paid for from an GitHub Organization Account to bypass per-user limits and provide more resources for participants. Codepaces can launch on larger machines with cost more / consume quota faster, but can be a good option for workshops that require more resources than the free tier provides. See [GitHub Codespaces Pricing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces).


Examples:
- Xarray Tutorial: https://tutorial.xarray.dev/overview/get-started.html#github-codespaces
- Scientific Software Engineering Center Agentic AI Workshop: https://github.com/schmidt-sciences/viss-agentic-ai-workshop-iss-2026

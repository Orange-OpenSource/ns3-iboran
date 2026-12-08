# Installation

This document describes how to build ib-ORAN on ns-3 and verify the installation. To run simulations, see [usage](usage.md). Paths are relative to the ns-3 root.

## Prerequisites

| Dependency | Tested version |
|---|---|
| [ns-3](https://gitlab.com/nsnam/ns-3-dev) | 3.48 |
| [ns3-ai](https://github.com/hust-diangroup/ns3-ai) | `main`, commit `b8c9858` |
| [5G-LENA nr](https://gitlab.com/cttc-lena/nr) | 5.1 |
| Python | 3.11+ |
| g++ or clang++ | 11.1+ or 17.0+ |
| CMake | 3.25+ |
| Boost C++ libraries | 1.89+ |
| Protocol Buffers | 6.33.0+ |
| pybind11 | 3.0+ |
| yaml-cpp | Any version found by CMake |

> [!IMPORTANT]
> ib-ORAN does not build with nr v5.2 or later yet. Each nr release supports one ns-3 release (see the [nr release timeline](https://5g-lena.cttc.es/features/roadmap/)). The ns3-ai release tags (1.0.0 to 1.2.0) predate the message interface ib-ORAN uses, so use the commit above.

The `nr` module is required for both RATs, since the ib-ORAN library links against it. The Python packages are listed in [`requirements.txt`](../requirements.txt) and installed by the setup script.

## Steps

### Step 1: Clone ns-3 and the contrib modules

```shell
git clone --branch ns-3.48 --depth 1 https://gitlab.com/nsnam/ns-3-dev.git ns-3
cd ns-3
git clone https://github.com/hust-diangroup/ns3-ai.git contrib/ai
git -C contrib/ai checkout b8c9858
rm -rf contrib/ai/examples
git clone --branch v5.1 --depth 1 https://gitlab.com/cttc-lena/nr.git contrib/nr
git clone https://github.com/Orange-OpenSource/ns3-iboran.git contrib/iboran
```

The ns3-ai examples do not build with ns-3.48 and ib-ORAN does not use them, hence the `rm`. Contributors clone ib-ORAN over SSH instead: `git@github.com:Orange-OpenSource/ns3-iboran.git`.

### Step 2: Set up the Python environment

Create a virtual environment in the ns-3 root and install the ns3-ai Python interfaces:

```shell
python3 -m venv .venv
source .venv/bin/activate
pip install -e contrib/ai/python_utils
pip install -e contrib/ai/model/gym-interface/py
```

> [!IMPORTANT]
> The setup script in step 4 expects the virtual environment at `.venv` in the ns-3 root.

### Step 3: Configure and build ns-3

```shell
./ns3 configure --enable-examples --enable-tests
./ns3 build
```

This also builds the two ib-ORAN simulation programs, `ns3iboran_lte` and `ns3iboran_nr`. To rebuild one of them later, run `./ns3 build ns3iboran_lte` or `./ns3 build ns3iboran_nr`.

### Step 4: Run the setup script

The `quick-setup.sh` script checks the prerequisites, installs the Python dependencies into the virtual environment, rebuilds the module and registers `contrib/iboran` on the Python path of the virtual environment:

```shell
cd contrib/iboran
bash quick-setup.sh
```

> [!TIP]
> To use ib-ORAN from an interpreter outside the virtual environment, such as a separate Jupyter kernel, add it to `PYTHONPATH`:
>
> ```shell
> export PYTHONPATH="/path/to/ns-3/contrib/iboran:$PYTHONPATH"
> ```

### Step 5: Verify the installation

Run one simulation with the default configuration:

```shell
cd model/iboran_campaign
python3 iboran_run.py --verbose=true
```

A successful run prints its statistics and KPI summary and writes `contrib/iboran/notebook/logs/kpi.json`.

## Troubleshooting

### pip reports "not a valid editable requirement"

pip found no Python project at `contrib/ai/python_utils` or `contrib/ai/model/gym-interface/py`. Run the commands from the ns-3 root, with ns3-ai at the commit above; the release tags lack these folders.

### ns3-ai examples fail to build

With ns-3.48, the ns3-ai `rl-tcp` examples fail with "declaration of 'GetInstanceTypeId' overrides a 'final' function". Delete `contrib/ai/examples`, then reconfigure and rebuild ns-3.

### Python cannot import ns3-ai or ib-ORAN

Activate the virtual environment used during installation, then repeat [step 2](#step-2-set-up-the-python-environment) for ns3-ai and [step 4](#step-4-run-the-setup-script) for ib-ORAN.

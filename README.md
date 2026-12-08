# ib-ORAN: Intent-Based Open RAN

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://spdx.org/licenses/MIT.html)
[![ns-3](https://img.shields.io/badge/ns--3-3.48-brightgreen)](https://www.nsnam.org)
[![RAT](https://img.shields.io/badge/RAT-LTE%20%7C%20NR-orange)](https://www.3gpp.org/)

ib-ORAN (`ns3-iboran`) is an [ns-3](https://www.nsnam.org) module for testing intent-based orchestration in Open RAN. You write the control logic in Python as Open RAN apps, and ib-ORAN runs it against a simulated LTE or 5G NR network. Alongside standard KPIs, it reports how well the expressed intent on each link is satisfied.

The apps follow the Open RAN control loops: dApps at the O-DU act in real time, below 10 ms, and xApps in the Near-RT RIC act between 10 ms and 1 s. rApps in the Non-RT RIC, above 1 s, are planned.

## Architecture

<div align="center">
  <img src="doc/architecture.png" alt="ib-ORAN architecture" width="70%"/>
</div>

The network simulator, written in C++ on ns-3, holds the RAN functions and the E2 and E3 agents that expose them. The dApps and the Near-RT RIC with its xApps run in Python and reach those agents through the shared-memory interface of [ns3-ai](https://github.com/hust-diangroup/ns3-ai). The Non-RT RIC, its rApps and the A1 interface are planned.

The Near-RT RIC uses the E2 service models E2SM-KPM, E2SM-RC and E2SM-DAPP, and the dApps use the E3 service model (E3SM). The E2-E3 bridge relays E2SM-DAPP messages between the two. The message fields are listed in [service models](doc/service-models.md).

## Installation

ib-ORAN builds as an ns-3 contrib module. Prerequisites, steps and troubleshooting are in [installation](doc/installation.md).

Clone ns-3 and the three contrib modules:

```shell
git clone --branch ns-3.48 --depth 1 https://gitlab.com/nsnam/ns-3-dev.git ns-3
cd ns-3
git clone https://github.com/hust-diangroup/ns3-ai.git contrib/ai
git -C contrib/ai checkout b8c9858
rm -rf contrib/ai/examples
git clone --branch v5.1 --depth 1 https://gitlab.com/cttc-lena/nr.git contrib/nr
git clone https://github.com/Orange-OpenSource/ns3-iboran.git contrib/iboran
```

> [!IMPORTANT]
> These are the tested versions. ib-ORAN does not build with nr v5.2 or later yet.

Create a Python virtual environment in the ns-3 root and install the ns3-ai Python interfaces:

```shell
python3 -m venv .venv
source .venv/bin/activate
pip install -e contrib/ai/python_utils
pip install -e contrib/ai/model/gym-interface/py
```

Configure and build ns-3:

```shell
./ns3 configure --enable-examples --enable-tests
./ns3 build
```

Run the setup script, which installs the Python dependencies of ib-ORAN, rebuilds the module and checks the installation:

```shell
cd contrib/iboran
bash quick-setup.sh
```

## Usage

From `contrib/iboran`, with the virtual environment active:

```shell
cd model/iboran_campaign
python3 iboran_run.py --rat_type="NR" --k=3 --dapp_algo_ue_selection="ibTopKCqi"
```

Parameters omitted on the command line take their values from [`iboranConfig.yaml`](model/iboran_campaign/iboranConfig.yaml). Parameters, campaigns and reproducibility are described in [usage](doc/usage.md).

For larger evaluations, [`iboran_campaign.py`](model/iboran_campaign/iboran_campaign.py) sweeps parameters and algorithms over Monte Carlo replications, and the notebook [`iboran_evaluation.ipynb`](notebook/iboran_evaluation.ipynb) compares the results.

Each run writes its [KPIs](doc/kpis.md), logs and a NetAnim animation to `notebook/` (see [simulation data](doc/simulation-data.md) and [visualization](doc/visualization.md)).

## Documentation

- [Installation](doc/installation.md): prerequisites, installation steps and troubleshooting
- [Usage](doc/usage.md): parameters, campaigns and reproducibility
- [Apps](doc/apps.md): dApps and xApps, and the planned rApps
- [Algorithms](doc/algorithms.md): dApp UE selection and xApp RBG bounding algorithms
- [Service models](doc/service-models.md): message fields of each E2 and E3 service model
- [Simulation data](doc/simulation-data.md): payload formats, datasets, embedding models and run outputs
- [Application layer](doc/application.md): content types, criticality, envelopes, packets, stream replay and reception
- [KPIs](doc/kpis.md): standard, intent-based and control KPIs
- [Visualization](doc/visualization.md): viewing runs in NetAnim
- [Changelog](CHANGELOG.md): changes in each release

## Contributing

Ask questions in [Discussions](https://github.com/Orange-OpenSource/ns3-iboran/discussions), and report bugs or request features in [Issues](https://github.com/Orange-OpenSource/ns3-iboran/issues). 

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Everyone taking part follows the [code of conduct](.github/CODE_OF_CONDUCT.md).

## Citation

If you use ib-ORAN in your research, cite the following paper:

```bibtex
@inproceedings{agheli2026iboran,
  author        = {Agheli, Pouya and Lefebvre, Gr{\'e}goire},
  title         = {Intent-Based Orchestration in Open RAN: An ns-3 Simulation Framework},
  booktitle     = {European Conference on Networks and Communications (EuCNC) \& 6G Summit},
  year          = {2026},
  url           = {https://ieeexplore.ieee.org/document/11577276},
  eprint        = {2605.30079},
  archivePrefix = {arXiv}
}
```

To cite the software itself:

```bibtex
@software{iboran,
  author  = {Agheli, Pouya and Lefebvre, Gr{\'e}goire},
  title   = {ib-ORAN: Intent-Based Open RAN},
  year    = {2026},
  version = {4.0.0},
  url     = {https://github.com/Orange-OpenSource/ns3-iboran},
  license = {MIT}
}
```

## Acknowledgment

ib-ORAN is developed within the ANR COMSEMA project, funded by the French National Research Agency (ANR).

## License

The original contributions in this repository are licensed under the [MIT License](LICENSE). Third-party components keep their own copyright notices and licenses, which are preserved in their directories and summarized in [THIRD-PARTY.txt](THIRD-PARTY.txt).

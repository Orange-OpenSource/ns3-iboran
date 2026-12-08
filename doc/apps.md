# Apps

This document lists the Open RAN apps of ib-ORAN by host and control timescale. To add an app, follow [CONTRIBUTING.md](../CONTRIBUTING.md#adding-an-app) and list it here.

| App type | Host | Control loop | Control period in ib-ORAN |
|---|---|---|---|
| dApp | O-DU | Below 10 ms | Multiple of a subframe (`--dapp_control_period_sf`) |
| xApp | Near-RT RIC | 10 ms to 1 s | Multiple of a frame (`--xapp_control_period_f`) |
| rApp | Non-RT RIC | Above 1 s | Planned |

## dApps

| Name | ID | Description | Interfaces | Parameters |
|---|---|---|---|---|
| dApp MAC scheduler | `MacScheduler` | At each control step, selects the UEs to serve in the TTI or slot and assigns their RBGs and MCS, within the per-UE RBG bounds set by the xApp. Reports its grants to the xApp. | E3SM, E2SM-DAPP | `--k`, `--dapp_algo_ue_selection` |

The UE selection algorithms are listed in [algorithms](algorithms.md#dapp-ue-selection).

## xApps

| Name | ID | Description | Interfaces | Parameters |
|---|---|---|---|---|
| xApp MAC scheduler | `MacScheduler` | At each control step, sets per-UE bounds on the RBGs the dApp may grant in one TTI or slot. | E2SM-KPM, E2SM-RC, E2SM-DAPP | `--xapp_algo_rbg_bounding` |

The RBG bounding algorithms are listed in [algorithms](algorithms.md#xapp-rbg-bounding).

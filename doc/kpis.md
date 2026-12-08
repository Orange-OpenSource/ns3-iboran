# KPIs

This document defines the KPIs that ib-ORAN reports for each run. KPIs are reported per link direction and written to `notebook/logs/kpi.json` after a successful run (see [outputs](simulation-data.md#outputs)). Paths are relative to `contrib/iboran`.

## Standard KPIs

| KPI | Definition | Unit |
|---|---|---|
| `PDR` | Received packets divided by transmitted packets | % |
| `Throughput` | Received bits over the active period of the link, from the first transmission to the last reception, divided by the number of data flows | kbps per UE |
| `Latency` | Mean delay of the received packets | ms |
| `Jitter` | Mean packet delay variation | ms |

These KPIs come from the ns-3 flow monitor and count the data flows only: remote host to UE port `2000 + i` on the downlink and UE to remote host port `4000 + i` on the uplink, for UE index *i* from 0. Core signaling and TCP acknowledgment flows are excluded. The KPIs are per packet: over TCP, a retransmission counts as an extra packet with its own delay, and the time spent recovering shows only in the [message log](application.md#message-log). Over TCP, the active period is read from the message log, from the first message sent to the last message received, so that it leaves out connection setup and teardown.

## Intent-based KPIs

| KPI | Definition | Unit |
|---|---|---|
| `FidelityScore` | Fidelity of the recovered payload to the original, computed per UE by the KPI module of the payload format in [`model/iboran_kpi/`](../model/iboran_kpi) and averaged over all UEs of the link; a UE without a usable output counts as 0 | - |
| `SatisfactionScore` | Sum of the `FidelityScore` of the intent-relevant UEs, divided by the number of UEs of the link. It never exceeds `FidelityScore` and is 0 on a link without an intent-relevant UE. | - |

Before scoring, the receiver fills the lost elements of a payload according to `appFillPolicy` (see [reception](application.md#reception)). `kpi.json` also holds the other metrics of the KPI module, averaged in the same way.

## Control KPIs

| KPI | Definition | Unit |
|---|---|---|
| `PRBUtilizationRatio` | PRBs allocated by the dApp divided by PRBs offered, over the dApp decision steps | % |
| `DAppDecisionTime` | Mean wall-clock time per dApp decision | ms |
| `XAppDecisionTime` | Mean wall-clock time per xApp decision | ms |

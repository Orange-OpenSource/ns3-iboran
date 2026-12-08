# Visualization

This document describes how to view ib-ORAN runs. Paths are relative to the ns-3 root.

## NetAnim

Each run writes an animation file for [NetAnim](https://www.nsnam.org/wiki/NetAnim), which shows node positions, mobility and packet transmissions: `contrib/iboran/notebook/netanim/iboran-lte-anim.xml` or `iboran-nr-anim.xml`, overwritten by the next run of the same RAT.

<div align="center">
  <img src="netanim.png" alt="NetAnim view of an NR run" width="45%"/>
</div>

The view shows an NR run with the default configuration: six UEs in a 500 m × 500 m area, with the gNB at its center. The UEs start at random positions, set by `--rng_run`, and move by random walk at about 3 km/h. The core network is the EPC on both RATs: the MME, the SGW and the PGW, with the PGW linked to the remote host. An LTE run shows an eNodeB in place of the gNB.

### Building NetAnim

NetAnim requires Qt; the [NetAnim wiki](https://www.nsnam.org/wiki/NetAnim) lists the supported versions. Build it in the ns-3 root:

```shell
git clone https://gitlab.com/nsnam/netanim.git
cd netanim
mkdir build && cd build
cmake .. && cmake --build .
```

### Opening an animation

Start NetAnim from `netanim/build` with `./netanim`, then open the animation file from `contrib/iboran/notebook/netanim/`.

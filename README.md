# PicoRV32 on sky130 — RTL to GDSII

I took the PicoRV32 RV32I core through a complete physical design flow on the
SkyWater sky130 PDK using OpenROAD-flow-scripts, and pushed the clock as far as
it would go.

![Routed layout](docs/final_all.webp)

## Where it landed

It closes at **4.2 ns, so 238 MHz**, with nothing outstanding:

| | |
|---|---|
| Clock period | 4.2 ns (238 MHz) |
| Critical path, post-route | 4.074 ns |
| Setup violations | 0 |
| Hold violations | 0 |
| DRC errors | 0 |
| Antenna violations | 0 |
| Core area | 0.211 mm², 47.3% utilization |
| Power | 36.7 mW |
| Worst IR drop | 549 µV (0.03% of VDD) |
| Flip-flops | 1600 |

All of that comes out of `reports/sweep/p4.2ns.json`, which ORFS generates
itself. I didn't type any of these numbers by hand — that was sort of the point.

## The sweep

My first run was at 10 ns and it closed with 4.2 ns of slack, which the tool
reported as an fmax of 173 MHz. I nearly stopped there. But that number is just
`1/(T - slack)`, and it assumes the critical path stays where it is when you
tighten the constraint. It doesn't.

So I ran the whole flow 15 times at different clock periods:

| Period | fmax | Critical path | Setup viol | DRC | |
|---|---|---|---|---|---|
| 10.0 ns | 173.08 MHz | 5.778 ns | 0 | 0 | ok |
| 8.0 ns | 187.36 MHz | 5.337 ns | 0 | 0 | ok |
| 7.0 ns | 193.79 MHz | 5.160 ns | 0 | 0 | ok |
| 6.5 ns | 199.84 MHz | 5.004 ns | 0 | 0 | ok |
| 6.0 ns | 193.79 MHz | 5.160 ns | 0 | 0 | ok |
| 5.8 ns | 202.41 MHz | 4.941 ns | 0 | 0 | ok |
| 5.5 ns | 201.35 MHz | 4.967 ns | 0 | 0 | ok |
| 5.2 ns | 199.96 MHz | 5.001 ns | 0 | 0 | ok |
| 5.0 ns | 214.89 MHz | 4.654 ns | 0 | 0 | ok |
| 4.8 ns | 216.45 MHz | 4.620 ns | 0 | 0 | ok |
| 4.6 ns | 220.78 MHz | 4.529 ns | 0 | 0 | ok |
| 4.4 ns | 233.92 MHz | 4.275 ns | 0 | 0 | ok |
| 4.2 ns | 245.46 MHz | 4.074 ns | 0 | 0 | **best** |
| 4.0 ns | 245.67 MHz | 4.070 ns | 2 | 0 | fails |
| 3.8 ns | 246.26 MHz | 4.061 ns | 6 | 0 | fails |

The critical path went from 5.778 ns to 4.074 ns. Same RTL, same config, only
the SDC changed. That's 29.5% off the critical path for free, and it happens
because at a loose constraint the tools have no reason to try — ABC picks
area-efficient logic, the resizer leaves cells at minimum drive. Squeeze the
constraint and synthesis starts choosing faster adder architectures and the
resizer starts sizing up the paths that matter.

The last three rows are the interesting part. Between 4.2 and 3.8 ns the
critical path barely moves (4.074 → 4.070 → 4.061, about 0.3%) but the
violations go 0 → 2 → 6. The design has run out of things to optimise; all the
tighter constraint does is turn slack into violations. That's how I know 4.07 ns
is the actual floor here and not just where I got bored.

A couple of other things fell out of the sweep:

Power tracks frequency almost exactly linearly — 15.20 mW at 100 MHz, 36.73 mW
at 238 MHz. That's 2.42× the power for 2.38× the frequency, which is about what
you'd expect for dynamic power. Area barely moved at all: utilization went from
46.0% to 47.3% and the die didn't change size. So 138% more frequency cost about
1.3 points of area.

Also worth flagging: the 6.0 ns run is *worse* than both 6.5 and 5.8 on either
side of it. Placement and resizing involve a lot of heuristics with fairly
arbitrary tie-breaking, so individual runs are noisy. It's a good argument for
sweeping rather than trusting one number.

## What's in here
## Running it

You'll need [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts).
Drop the `designs/` tree into the ORFS `flow/` directory and:

```bash
cd OpenROAD-flow-scripts/flow
source ../env.sh
make DESIGN_CONFIG=./designs/sky130hd/picorv32/config.mk
make DESIGN_CONFIG=./designs/sky130hd/picorv32/config.mk metadata
```

For a different clock period, change `set clk_period` in `constraint.sdc` and
add `FLOW_VARIANT=<something>` so the results go in their own directory instead
of overwriting `base/`.

One config line that matters more than it looks:

```makefile
export TNS_END_PERCENT = 100
```

This tells `repair_timing` to fix every violating endpoint instead of just the
worst path. The default stops early, which means you can report a nice WNS while
leaving plenty of TNS behind. If you're going to claim zero negative slack, this
needs to be set.

## Figures

`final_all.webp` is the whole chip. `final_worst_path.webp` highlights the path
that sets the 238 MHz limit, and `final_ir_drop.webp` is the power grid heatmap.
The rest are routing, congestion and the clock tree.

## Credit

The RTL is [PicoRV32](https://github.com/YosysHQ/picorv32) by Claire Wolf, used
as-is. I didn't write the core — this repo is the physical implementation and
sign-off around it.

Built with OpenROAD 26Q2-2145, Yosys 0.64, KLayout 0.28.16 and open_pdks
sky130A, on Ubuntu 24.04 (aarch64).

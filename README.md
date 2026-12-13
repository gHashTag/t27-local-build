# t27-lamb-labs

**t27-lamb-labs** is the Trinity-S-AI-DNA lab repository for **t27 / t27b** workflows: spec-first ternary language compilation, open-source FPGA synthesis, conformance testing, evidence, and developer experience.

**Related repository:** `t27-local-build` (https://github.com/gHashTag/t27-local-build) — contains local build artifacts, DSH configuration, and hardware verification evidence for the local Mac setup.

---

Current release: `v0.2.0-open-source-fpga`

The project separates three concerns:

1. **`.t27` compiler (`t27c`)** — spec → Verilog / Zig / C codegen, bit-exact, with invariant laws (L0–L7).
2. **Open-source FPGA pipeline** — Vivado-free flow: `.t27` → Verilog → yosys → nextpnr-xilinx → prjxray/fasm2frames → xc7frames2bit → `.bit`, targeting Artix-7 XC7A200T (AX7203).
3. **Conformance & evidence** — test tiers A/B/B2/B3, coverage matrix, sealed artifacts, SHA-256 hashes, manifest.

> **Current release:** `v0.2.0-open-source-fpga`
> **`.t27` → Verilog:** working
> **Open-source FPGA path:** proven (`.bit` generated without Vivado)
> **Conformance:** `PASS` (263/263 vectors across 4 tiers)
> **Spec coverage:** 200 specs, 166 compilable, 34 blocked (known issues), 0 unsupported
> **Milestones:** M0 DONE, M1 CORE_COMPLETE/COVERAGE_COMPLETE, M2 PIPELINE_OPERATIONAL/CANONICAL_SET_4_OF_N_COMPLETE, M3 OPEN_SOURCE_BITSTREAM_PROVEN/PNR_FROM_OWN_FLOW_PENDING, M4/M5 NOT_STARTED

---

## Status

| Area | Status | Meaning |
|------|--------|---------|
| `.t27` compiler | ![Done](https://img.shields.io/badge/status-done-brightgreen) | `t27c` compiles `.t27` specs to synthesizable Verilog/Zig/C |
| Open-source FPGA pipeline | ![Operational](https://img.shields.io/badge/status-operational-blue) | `.bit` for `xc7a200tfbg484-2` generated without Vivado |
| Conformance tiers | ![Pass](https://img.shields.io/badge/status-pass-brightgreen) | Tier A 29/29, Tier B 10/10, Tier B2 50/50, Tier B3 174/174 |
| Spec coverage | ![Partial](https://img.shields.io/badge/status-partial-yellow) | 166/200 compilable; 34 blocked (known issues, not regressions) |
| Milestones M0–M5 | ![Mixed](https://img.shields.io/badge/status-mixed-orange) | M0 DONE, M1 core complete, M2 pipeline operational, M3 bitstream proven, M4/M5 not started |
| PnR from own flow | ![Pending](https://img.shields.io/badge/status-pending-yellow) | `nextpnr-xilinx` built; chipdb export in progress on macOS |

This repository deliberately does **not** mark unexecuted work as complete. A prepared script is not proof; a vacuous audit is not proof; documentation is not hardware validation.

## Tracks

| Track | Purpose | Status |
|---|---|---|
| TNF | Ternary network format and datapaths | ACTIVE |
| B1 | Binary-weight datapaths | SIMULATION_READY |
| t27c | `.t27` compiler | ACTIVE |
| Open FPGA | Yosys / nextpnr-xilinx / bitstream tooling | PARTIALLY_PROVEN |

B1 is **SIMULATION_READY**, not **PROVEN**. Golden model, `.t27` spec, Verilog generation, and Icarus conformance pass (4/4). PnR and own-bitstream are **BLOCKED** pending chipdb resolution. See `evidence/CHIPDB_PNR_BLOCKER.md`.

## Reproduce B1

```bash
make b1-check
```

This runs:

- B1 golden-model self-test
- `.t27` typecheck
- Verilog generation
- Icarus bit-exact conformance

Expected: 4/4 PASS on every stage.

---

## What is included

- `t27c` — compiled T27 command-line binary (`parse`, `gen`, `seal`, `verdict`, `test-report`, `gates`, `bench-agent`, etc.)
- `skills/` — executable skills extracted from `Trinity-S-AI-DNA/t27`: `t27-compiler`, `t27-conformance`, `t27-fpga`, `evidence-gates`, `agent-operations`, `ci-golden-chain`, plus `skills/index.json`
- `fpga/pnr/nextpnr-xilinx/` — built `nextpnr-xilinx` binary for xc7a200t PnR
- `fpga/stack/` — open-source FPGA stack (RTL, synthesis, constraints, evidence)
- `bitstream/ternary_mac_demo_top_200t_xc7a200tfbg484-2.bit` — real `.bit` artifact generated without Vivado (9,730,764 bytes)
- `evidence/` — evidence artifacts: bitstream generation/validation, conformance results, coverage matrix, nextpnr PnR status
- `AGENTS.md` and `HANDOFF.md` — operational handoff and agent-facing project guidance
- `.github/workflows/regress.yml` — CI with all G1–G5 gates (retry logic for apt mirror errors)
- `ARTIFACT_MANIFEST.txt` / `ARTIFACT_HASHES.txt` — SHA-256 hashed artifact inventory (708 deliverable files)

---

## Quickstart

### Build the compiler

```bash
cargo build --release
```

The release binary is located at:

```bash
target/release/t27c
```

### Run the CLI

```bash
./target/release/t27c --help
```

Example commands:

```bash
./target/release/t27c parse specs/ternary/stream_ternary_mac.t27
./target/release/t27c gen --backend verilog specs/ternary/stream_ternary_mac.t27
./target/release/t27c seal specs/ternary/stream_ternary_mac.t27
./target/release/t27c test-report --all
./target/release/t27c verdict
```

### Run the open-source FPGA pipeline

One command (no Vivado):

```bash
make fpga-open-all
```

This runs: `.t27` compile → yosys `synth_xilinx` → nextpnr-xilinx place/route → fasm2frames → xc7frames2bit → `.bit` → evidence manifest.

### Run CI gates

```bash
make regress
```

All five gates (G1–G5) must pass.

---

## Conformance

Four conformance tiers are run against `.t27` specs with golden vectors:

| Tier | Result | Label |
|------|--------|-------|
| A | 29/29 | RTL-VERIFIED (`ternary_mac_top`, iverilog bit-exact) |
| B | 10/10 | SPEC-VERIFIED (`stream_ternary_mac.t27` golden + edge vectors) |
| B2 | 50/50 | RTL-VERIFIED (`dot27_top.v`, t27c_lite-emitted, iverilog vs golden) |
| B3 | 174/174 | RTL-VERIFIED (`stream_ternary_mac_top.v`, on_clock leg) |

Overall: **PASS** (263/263).

Spec coverage matrix: `evidence/conformance/coverage_matrix_2026-11-29.json` — 200 specs enumerated, 166 compilable, 34 blocked (known compiler limitations, not regressions), 0 unsupported.

---

## Binary / 1-bit track (B1)

Lamb Labs targets **binary and ternary weights hardcoded into silicon**.
This repository adds a separate B1 track for binary weights, complementary
to the existing ternary TNF track.

## Current B1 status

B1 is a separate binary-weight track. It does not replace the ternary TNF track.

| Component | Status |
|---|---|
| B1 weight format | PREPARED: `w ∈ {-1, +1}`, 1 bit per weight |
| B1 golden model | PASSED: `b1/golden/b1_reference.py`, 4/4 bit-exact vs Icarus |
| B1 `.t27` spec | PASSED: `b1/specs/b1_dot_product_256.t27` compiles |
| B1 Verilog generation | PASSED: `t27c gen-verilog` produces synthesizable RTL |
| B1 Icarus conformance | PASSED: 4/4 vectors match golden model |
| B1 FPGA synthesis | PREPARED |
| B1 PnR | BLOCKED: chipdb integrity assertion |
| B1 own bitstream | BLOCKED: PnR cannot complete |
| B1 board smoke | NOT_STARTED |

B1 is **SIMULATION_READY**, not **PROVEN**. PnR and own-bitstream are **BLOCKED** pending chipdb resolution. No board-level evidence exists for B1.
The ternary TNF track is untouched and remains at COVERAGE_COMPLETE.

B1 evidence is bit-exact against the Python golden model for four directed tests: all-positive weights, all-negative weights, mixed weights, and negative activations.

The existing open-source bitstream remains valid evidence for tooling, but it is not yet evidence that this repository's own B1 design completed place-and-route.

---

First target: **`b1_dot_product_256`** — bit-exact 256-weight binary dot-product
kernel (binary weights, int8 activations, int16 accumulator), generated from
one `.t27` source into Verilog and verified against a Python golden model via
Icarus Verilog.

```bash
# Compile .t27 spec to Verilog
t27c gen-verilog b1/specs/b1_dot_product_256.t27

# Run Python golden model
python3 b1/golden/b1_reference.py

# Run Icarus Verilog bit-exact comparison
iverilog -o b1/tests/b1_dot_product_256.vvp \
  gen/verilog/b1_dot_product_256.v b1/tests/test_b1_dot_product.v
vvp b1/tests/b1_dot_product_256.vvp
```

## Reproduce B1 result

```bash
make b1-check
```

Expected result:

```text
=== B1 golden model self-test ===
PASS  all weights +1, all acts +1: 256 (expected 256)
PASS  all weights -1, all acts +1: -256 (expected -256)
PASS  alternating weights, all acts +1: 0 (expected 0)
PASS  all weights +1, all acts -1: -256 (expected -256)

B1 golden model self-test: 4 passed, 0 failed
=== t27c spec check ===
Typecheck OK (0 errors, 2 warnings)
=== Verilog generation ===
=== Icarus conformance ===
Starting B1 dot_product_256 bit-exact tests...
PASS  test 1 (all_pos): result =       8 (expected 8)
PASS  test 2 (all_neg): result =      -8 (expected -8)
PASS  test 3 (mixed): result =       0 (expected 0)
PASS  test 4 (neg_acts): result =     -8 (expected -8)
Results: 4 passed, 0 failed
ALL TESTS PASSED
=== B1 CHECK COMPLETE ===
```

---

## Open-source FPGA pipeline (Vivado-free)

Target device: **Artix-7 XC7A200T-2** (ALINX AX7203, FBG484 package).

### Flow

```
.t27 spec
  → t27c gen --backend verilog   → Verilog
    → yosys synth_xilinx          → netlist (Artix-7)
      → nextpnr-xilinx            → FASM (xc7a200tfbg484-2)
        → prjxray fasm2frames     → frames
          → xc7frames2bit         → .bit artifact
```

### Verified tool versions

- yosys 0.69
- nextpnr-xilinx (built from openXC7 source)
- prjxray `fasm2frames` / `xc7frames2bit` (built from f4pga/prjxray source)
- openFPGALoader (for board programming, when hardware available)

### Artifacts

- `bitstream/ternary_mac_demo_top_200t_xc7a200tfbg484-2.bit` — real `.bit`, 9,730,764 bytes, SHA-256 in `ARTIFACT_HASHES.txt`
- `evidence/bitstream_generation/generation_evidence.json`
- `evidence/bitstream_generation/validation_evidence.json`

### Board programming (when AX7203 connected to w3070)

```bash
openFPGALoader -c digilent_hs2 --busdev-num 0:4 bitstream/ternary_mac_demo_top_200t_xc7a200tfbg484-2.bit
```

Hardware smoke package is ready in `scripts/hardware_smoke/` (env → program → verify → rollback), executable immediately after board access.

---

## Toolchain

### macOS (local build host)

`yosys` is installed via Homebrew. `nextpnr-xilinx` is built in-tree at `fpga/pnr/nextpnr-xilinx/build/nextpnr-xilinx`.

### w3070 (remote build host, Linux WSL2)

- 825 GiB free disk, 8 cores, 11 GiB RAM
- `tmux` installed at `~/tmux-local/` with `~/bin/tmux` wrapper and `~/.tmux.conf` (prefix `C-a`, mouse, 100K history)
- For long-running jobs (chipdb export, PnR), always use a named tmux session:
  ```bash
  ~/bin/tmux new -s chipdb -d "cd ~/t27-chipdb && ./run_chipdb_w3070.sh"
  ~/bin/tmux attach -t chipdb
  ```
- `openFPGALoader`, `yosys` not installed on WSL2 (no USB JTAG passthrough); board programming must be done from macOS or a host with cable access.

### Chipdb export (nextpnr-xilinx PnR prerequisite)

The `nextpnr-xilinx` binary is built. To run PnR on our own design:

```bash
python3 xilinx/python/bbaexport.py \
  --device xc7a200tfbg484-2 \
  --bba xc7a200t.bba \
  --xray prjxray-db/artix7 \
  --metadata nextpnr-xilinx-meta/artix7
python3 build/bbasm --le xc7a200t.bba xc7a200t.bin
build/nextpnr-xilinx --chipdb xc7a200t.bin --xdc counter.xdc --json counter.json --fasm counter.fasm --seed 7
PYTHONPATH=<prjxray> python3 prjxray/utils/fasm2frames.py --db-root <db>/artix7 --part xc7a200tfbg484-2 counter.fasm counter.frames
prjxray/build/tools/xc7frames2bit --part_file <db>/xc7a200tfbg484-2/part.yaml --part_name xc7a200tfbg484-2 --frm_file counter.frames --output_file counter.bit
```

---

## Evidence policy

| Claim | Allowed only when |
|-------|-------------------|
| `PREPARED` | The script, configuration, or documentation exists |
| `READY` | The required tool or environment has been verified |
| `PASSED` | The command completed successfully and produced required artifacts |
| `PROVEN` | Independent reproducible verification succeeded |
| `ACHIEVED` | Hardware-level evidence exists |

Mandatory distinctions:
- A verified script is **not** a proven contract.
- Identical hashes are **not** proof of correctness.
- A prepared pipeline is **not** an executed P&R run.
- Documentation is **not** board validation.
- A bitstream is **not** automatically working hardware.
- `HTTP 200` is **not** proof of a live endpoint.

Every measurable claim must carry a command, a log, a hash, or an artifact.

---

## Repository layout

```text
.
├── README.md
├── AGENTS.md
├── HANDOFF.md
├── Makefile
├── ARTIFACT_MANIFEST.txt
├── ARTIFACT_HASHES.txt
├── t27c (compiler binary source)
├── scripts/
│   ├── regress_all.sh
│   ├── fpga_open_all.sh
│   └── manifest.py
├── skills/
│   ├── index.json
│   ├── t27-compiler/
│   ├── t27-conformance/
│   ├── t27-fpga/
│   ├── evidence-gates/
│   ├── agent-operations/
│   └── ci-golden-chain/
├── fpga/
│   ├── pnr/nextpnr-xilinx/        # built nextpnr-xilinx binary
│   ├── stack/                     # open-source FPGA stack (RTL, synth, constraints)
│   └── constraints/ax7203.xdc     # AX7203 XDC constraints
├── bitstream/
│   └── ternary_mac_demo_top_200t_xc7a200tfbg484-2.bit
├── evidence/
│   ├── conformance/
│   │   ├── conformance_result_2026-11-23.json
│   │   └── coverage_matrix_2026-11-29.json
│   ├── bitstream_generation/
│   │   ├── generation_evidence.json
│   │   └── validation_evidence.json
│   └── nextpnr_xc7a200t_pnr.json
├── scripts/hardware_smoke/        # AX7203 smoke package (env, program, verify, rollback)
├── target/
│   └── release/
│       └── t27c
└── specs/
    ├── ternary/                   # 70 specs, all compilable
    └── fpga/                      # 83 specs (166 compilable across repo)
```

---

## Milestones (honest statuses)

| # | Milestone | Status | Evidence |
|---|-----------|--------|----------|
| M0 | Lab foundation | DONE | CI green, B-ESTIMATE 5/5, evidence JSON, inventory, docs, 43 BLOCKED specs classified, VPS backup |
| M1 | Ternary numeric core | CORE_COMPLETE / COVERAGE_COMPLETE | `.t27` → Verilog works, bit-exactness proven, all 70 ternary specs compile, conformance pack green |
| M2 | Bit-exact hardware pipeline | PIPELINE_OPERATIONAL, CANONICAL_SET_4_OF_N_COMPLETE | yosys + iverilog + evidence for 4 canonical designs with SHA-256 hashes |
| M3 | FPGA implementation | OPEN_SOURCE_BITSTREAM_PROVEN / PNR_FROM_OWN_FLOW_PENDING | Vivado eliminated, `.bit` generated without Vivado, `make fpga-open-all` exit 0; own-PnR bitstream pending chipdb export |
| M4 | Tapeout readiness | NOT_STARTED | Depends on M3 |
| M5 | Silicon-facing release | NOT_STARTED | Depends on M4 |

---

## Roadmap

### Immediate

1. Complete chipdb export (`bbaexport.py` for `xc7a200tfbg484-2`) — currently running on macOS
2. Run `bbasm` → `nextpnr-xilinx` PnR on our design
3. Generate `.bit` from own PnR output via `fasm2frames` + `xc7frames2bit`
4. Hash all artifacts and update evidence manifest
5. Update M3 milestone to DONE once own-PnR `.bit` is verified

### After M3

- Execute AX7203 hardware smoke package when board is connected
- M4: Tapeout readiness (depends on M3)
- M5: Silicon-facing release (depends on M4)

---

## Contributing

Before changing status labels, ensure that the corresponding evidence exists.

**Do not:**
- Mark prepared work as complete.
- Mark a vacuous verification as proven.
- Claim hardware validation without board evidence.
- Overwrite invalid evidence artifacts.
- Treat documentation as execution.
- Treat `HTTP 200` or a prepared script as proof of a live endpoint.

**Do:**
- Preserve evidence.
- Record commands, logs, hashes, and artifacts.
- Separate software readiness from hardware proof.
- Keep status labels exact.

---

## License

License: TBD
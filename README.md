# open-eda-runtime / images

Reproducible, open-source EDA toolchain container images published to GitHub Container Registry (`ghcr.io/open-eda-runtime/*`) with immutable `@sha256:` digests.

## Images

| Image | Toolchain & PDKs |
| --- | --- |
| `ghcr.io/open-eda-runtime/opensource-hdl` | Ubuntu 24.04, Verilator 5.036, Icarus Verilog, GHDL, Yosys, nextpnr-ice40/ecp5, OpenSTA 2.2.0, cocotb 2.0.1, pytest 8.4.2 |
| `ghcr.io/open-eda-runtime/ppa` | Ubuntu 24.04, Yosys 0.67 + EQY + SBY, Yosys 0.23, OpenSTA 3.2.0 (CUDD 3.0.0), Icarus Verilog, Z3, ASAP7 PDK, SKY130 HD PDK (TT/SS/FF + Verilog models), cocotb 2.0.1, pytest 8.4.2 |
| `ghcr.io/open-eda-runtime/ppa-asap7` | Ubuntu 24.04, Yosys 0.23, OpenSTA 3.2.0 (CUDD 3.0.0), Icarus Verilog, cocotb 2.0.1, pytest 8.4.2 |
| `ghcr.io/open-eda-runtime/ppa-sky130` | Ubuntu 24.04, Yosys 0.67 + EQY + SBY, OpenSTA 3.2.0 (CUDD 3.0.0), Icarus Verilog, Z3, SKY130 HD PDK (TT/SS/FF + Verilog models), cocotb 2.0.1, pytest 8.4.2 |

## Upstream Licenses & Provenance

All bundled tools and PDKs are open source; license texts and commit provenance are installed inside each image:

- **ASAP7 PDK** (`The-OpenROAD-Project/asap7`): BSD-3-Clause (`/opt/pdk/asap7/LICENSE`)
- **SKY130 HD PDK** (`google/skywater-pdk-libs-sky130_fd_sc_hd`, `google/skywater-pdk`): Apache-2.0 (`/opt/pdk/sky130/sky130_fd_sc_hd/LICENSE`)
- **Yosys / EQY / SBY** (`YosysHQ/yosys`, `openroad/orfs`): ISC (`/opt/ppa/yosys/LICENSE` when built from source)
- **OpenSTA** (`parallaxsw/OpenSTA` / `The-OpenROAD-Project/OpenSTA`): GPL-3.0 (`/opt/ppa/opensta/LICENSE` or `/usr/local/share/doc/opensta/LICENSE` + source provenance)
- **CUDD 3.0.0** (`ivmai/cudd`), **cocotb** (`cocotb/cocotb`): BSD-3-Clause
- **Verilator** (`verilator/verilator`): LGPL-3.0 / Artistic-2.0
- **Icarus Verilog**, **GHDL**, **Ubuntu 24.04** packages: GPL-2.0+ / standard Ubuntu licenses
- **Z3**, **pytest**, **pytest-json-ctrf**: MIT; **requests**: Apache-2.0

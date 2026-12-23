<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN FRC Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Closed magnetic contours and a separatrix define a field-reversed configuration.">
</div>

# SCPN FRC Core

[![CI](https://github.com/anulum/scpn-frc-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-frc-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-frc-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-frc-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-frc-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-frc-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-frc-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-frc-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-frc-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-frc-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-frc-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-frc-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908780.svg)](https://doi.org/10.5281/zenodo.24908780)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20FRC%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for field-reversed configuration (FRC)
fusion systems within the SCPN Reactor Systems Research Group. This
repository is the designated owner of device-level truth for the
`field_reversed_configuration` configuration of the SCPN Phase Orchestrator
reactor registry (field-reversed compact toroid).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Five capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`); the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`); and level-0 device
physics — the radial pressure balance across the separatrix and the
empirical `S* / E` kinetic-scale bound, evaluated in closed form on a
validated configuration and anchored on dimensions a filed source prints
(ADR 0005, evidence: `VALIDATION.md#level-0-device-physics`); and the
device model at both tiers — five bodies tessellated on the shared kernel
library and built again as exact solids of revolution, with the plasma
separatrix as the closed surface its own literature publishes rather than
as a column (ADR 0006, contract:
`docs/DEVICE_3D_MODEL_CONTRACT.md`, evidence:
`VALIDATION.md#device-3d-model` and `VALIDATION.md#device-cad-model`). No
parameter set, channel, number or body describes any real machine or
diagnostic; the claim inventory is empty and verified by the domain
validator.

## Scope

This repository owns, for the FRC device family:

- the device boundary: plant and experiment truth, shot lifecycle, and
  configuration policy for elongated compact toroids confined almost
  entirely by poloidal field, with negligible toroidal field, closed-field
  core inside a separatrix embedded in an open-field scrape-off region, and
  volume-averaged beta near unity;
- FRC equilibrium, transport, and stability physics **as device truth**
  (parameter envelopes, regime identification, stability boundaries such as
  the internal tilt and rotational modes and their kinetic stabilisation
  margins) — while the corresponding solver mathematics remains with the
  solver owner;
- formation and sustainment semantics at device level (field-reversed
  theta-pinch class formation, rotating-magnetic-field current drive,
  neutral-beam sustainment) as configuration facets;
- diagnostic semantics, reference frames (separatrix-relative labels,
  excluded-flux reconstruction), and clock identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification;
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Pulsed FRC/MIF merge-compression workflow, trigger decision, and RTL**:
  `SCPN-MIF-CORE` (accepted existing owner). This repository owns FRC
  physics truth; the merge/compression integration lifecycle stays there.
- **Plasma-jet liner compression**: `SCPN-MIF-PLASMA-JET-CORE`.
- **Spheromak** (comparable toroidal field, Taylor relaxation):
  `SCPN-SPHEROMAK-CORE`.
- **Theta-pinch compression devices**: `SCPN-THETA-PINCH-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` —
  explicitly including its current FRC solver surfaces — until an exact
  surface passes the reactor family migration gate. No solver code exists
  in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no published
artefact, and no parameter set describes or validates any real machine. Formation-method and fuel-cycle choices (including
aneutronic ambitions) are configuration facets, not separate claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.13 or later. It is installed from this
repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-frc-core @ git+https://github.com/anulum/scpn-frc-core.git@v0.1.0"
```

The optional CAD back-end (B-rep geometry and STEP export) is the `cad`
extra; it also needs the host's OpenGL utility library (`libglu1-mesa` on
Debian and Ubuntu):

```bash
python -m pip install "scpn-frc-core[cad] @ git+https://github.com/anulum/scpn-frc-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and both packages are then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-frc-core.git
cd scpn-frc-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --require-hashes -r requirements-kernels.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic field-reversed configuration and read its level-0
radial pressure balance for a deuterium plasma. The parameter set describes
no real machine; the registry pin is the one this repository binds to.

```python
from scpn_frc_core import configuration_from_record
from scpn_frc_core.physics import DEUTERON_MASS_KG, ModelInputs, level0_physics

record = {
    "identifier": "field_reversed_configuration",
    "geometry": {
        "coil_radius_m": 0.5,
        "separatrix_length_m": 2.4,
        "separatrix_radius_m": 0.3,
    },
    "limits": {"external_field_t": 0.5, "pulse_duration_s": 0.005},
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
inputs = ModelInputs(particle_density_per_m3=1.0e20, ion_mass_kg=DEUTERON_MASS_KG)
balance = level0_physics(configuration, inputs).balance
print(configuration.digest_sha256())
print(f"beta {balance.average_beta:.2f}, {balance.total_temperature_ev:.0f} eV")
```

It prints the configuration digest, the average beta and the total
temperature that the pressure balance implies:

```text
5042e256d9e7d1788c04a9467293686ae167fa28a14d116b614a2c92d79c5490
beta 0.82, 5091 eV
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check, ruff format --check, pydoclint
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage on src/ and tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24908780](https://doi.org/10.5281/zenodo.24908780), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24908781](https://doi.org/10.5281/zenodo.24908781).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.

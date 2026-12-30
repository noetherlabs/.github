# Noether Labs developer guide

The first two examples read saved simulations using Git and Python 3.11 or later. Both use only the Python standard library. Start each in an empty directory on macOS or Linux.

## ProbeBench

**What does a sharper image cost during calibration?** A probe is a deliberate change to the optics. It can reveal which way to move the mirror while temporarily increasing the wavefront error.

```sh
git clone --depth 1 https://github.com/noetherlabs/probebench.git
cd probebench
python3 scripts/compare_probes.py
```

The [comparison script](https://github.com/noetherlabs/probebench/blob/main/scripts/compare_probes.py) checks that every policy gets three exposures and 600,000 expected incident photons. Compare two policies for negative defocus. Both start at 45 nm of wavefront error.

```text
Fixture            Policy             Final nm   Peak +nm
negative_defocus   coordinate_search     5.000      40.000
negative_defocus   phase_diversity       0.427      80.000
```

The last column gives the increase above the starting error. Phase diversity finishes with less error, but its [peak error](https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/evaluator/episode_0007.json) reaches **125 nm** during probing. Coordinate search peaks at 85 nm.

[Inspect the images](https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/report.md) · [Run the simulator](https://github.com/noetherlabs/probebench#run)

## Noether Twin

**How often does calibration improve the prediction?** Noether Twin uses eight images to estimate a mirror shift, then predicts four new images. Compare the fitted model with a model that assumes the mirror stayed in its nominal position.

```sh
git clone --depth 1 https://github.com/noetherlabs/noether-twin.git
cd noether-twin
python3 scripts/compare_grids.py
```

For a shift of −0.10 actuator pitch, the `vs 128` column shows a lower mean loss after calibration. In the same directory, count the individual cases behind that mean. Both models use 128 samples across the pupil. A negative difference means the fitted model predicted the images more accurately.

```sh
python3 - <<'PY'
import json
from pathlib import Path

path = Path("results/registration_development_v1/summary.json")
units = json.loads(path.read_text())["units"]
cases = [u for u in units if u["kind"] == "poisson" and u["true_registration_pitch"] == -0.1]
assert len(cases) == 16
key = "estimated128_minus_nominal128"
loss = [u["scores"]["contrasts"][key]["observed_difference"] for u in cases]
print("Lower", sum(x < 0 for x in loss))
print("Equal", sum(x == 0 for x in loss))
print("Higher", sum(x > 0 for x in loss))
PY
```

```text
Lower 7
Equal 9
Higher 0
```

Calibration lowered the mean loss, yet the prediction stayed the same in 9 of 16 cases. In each tie, the fit failed its acceptance check and the model kept the nominal alignment.

Try changing the key to `estimated128_minus_nominal256` to compare against a finer grid. The finer model wins 9 cases. [Read the comparison](https://github.com/noetherlabs/noether-twin/blob/main/results/registration_development_v1/README.md) across all three offsets.

## HCIPy

**Can you see a mirror shift in a single image?** In our [mirror registration example](https://github.com/noetherlabs/hcipy/tree/noether/registration-example/examples/noether), two simulated mirrors sit a tenth of an actuator pitch apart. With both mirrors flat, the images match. Move the same actuator by 30 nm on each mirror and the images differ. The example uses Git and [uv](https://docs.astral.sh/uv/) to load Noether Twin’s [reference model](https://github.com/noetherlabs/noether-twin/blob/9cc854ea2b48e815badf72f7099deff851e6f512/src/noether_optics/bench/twin_intervention.py#L791-L867) with HCIPy 0.7.0.

For a separate example of contributing upstream, see the [merged fix for phase and polarization in fiber coupling](https://github.com/ehpor/hcipy/pull/405). It postdates the HCIPy release used here.

## Optical software

The examples below use synthetic inputs. Each link opens a short experiment with its own setup instructions and expected output.

| Library | How we use it | Try the example |
| --- | --- | --- |
| [dLux](https://github.com/LouisDesdoigts/dLux) | Model how a mirror changes the image in Noether Twin. | [Compare the predicted response of each pixel with two simulated exposures.](https://github.com/noetherlabs/dLux/tree/noether/example/examples/noether) |
| [abcdLux](https://github.com/LouisDesdoigts/abcdLux) | Reuse diffraction kernels when benchmarking propagation. | [Tilt a wavefront and predict the displacement of the focal spot.](https://github.com/noetherlabs/abcdLux/tree/noether/example/examples/noether) |
| [Optax](https://github.com/google-deepmind/optax) | Apply gradient updates during controller training. | [Use the same optimizer to fit the centre of a synthetic spot.](https://github.com/noetherlabs/optax/tree/noether/example/examples/noether) |
| [SPECULA](https://github.com/ArcetriAdaptiveOptics/SPECULA) | Check wavefront sensor calibration against an independent simulation. | [Compare the detector signals for opposite tilts.](https://github.com/noetherlabs/SPECULA/tree/noether/example/examples/noether) |

Use the linked upstream projects for library releases and updates. Our forks preserve the versions used by the examples. To report a concern about an example, follow our [security policy](SECURITY.md).

## First contribution

Add a count of lower, equal and higher losses beside each mean in [compare_grids.py](https://github.com/noetherlabs/noether-twin/blob/main/scripts/compare_grids.py). Test that each group includes all 16 noisy cases and excludes the noiseless diagnostic. Follow the [Noether Twin contribution guide](https://github.com/noetherlabs/noether-twin/blob/main/CONTRIBUTING.md) for tests and source tracking.

These examples measure simulated wavefront error and image prediction. For a station pass, start with the [link audit guide](https://www.noether.one/docs/link-audit).

[Optics documentation](https://www.noether.one/docs) · [Contributing](CONTRIBUTING.md)

<p align="center">
  <a href="https://www.noether.one">
    <img src="https://raw.githubusercontent.com/noetherlabs/.github/4808528fb982fb54c6d24ea83d836aeebc90ae23/assets/noether-labs.png" alt="Noether Labs" width="100%">
  </a>
</p>

<p align="center"><strong>Noether Labs develops adaptive optics and calibration software for optical ground stations.</strong></p>

<p align="center">
  <a href="https://www.noether.one">Website</a> &nbsp;·&nbsp;
  <a href="https://www.noether.one/docs">Docs</a> &nbsp;·&nbsp;
  <a href="https://www.noether.one/research">Research</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/noetherlabs">Datasets</a> &nbsp;·&nbsp;
  <a href="mailto:founders@noether.one">Contact</a>
</p>

<p align="center">
  <a href="https://github.com/noetherlabs/probebench/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/noetherlabs/probebench/validate.yml?branch=main&amp;label=ProbeBench" alt="ProbeBench checks"></a>
  <a href="https://github.com/noetherlabs/noether-twin/actions/workflows/registration.yml"><img src="https://img.shields.io/github/actions/workflow/status/noetherlabs/noether-twin/registration.yml?branch=main&amp;label=Noether%20Twin" alt="Noether Twin checks"></a>
</p>

**How much more data could a telescope receive from orbit if we changed only its software?**

Turbulence distorts a satellite’s laser beam as it passes through the atmosphere. At the ground station, some of that light misses the receiving fiber. We build software to estimate that distortion and adjust a mirror to bring more light into the fiber.

We use station telemetry to trace interruptions in satellite laser downlinks and model how mirror alignment and control affect the light coupled into the receiving fiber.

Follow our [developer guide](https://www.noether.one/docs/developer-guide) to compare calibration methods and run a simulated mirror probe. The [optical software examples](https://github.com/noetherlabs/.github/blob/main/DEVELOPER_GUIDE.md#optical-software) cover dLux, abcdLux, Optax and SPECULA.

## Research Index

### [ProbeBench](https://github.com/noetherlabs/probebench)

**Which measurement should a controller take next?** Two wavefronts can produce the same image and need opposite corrections. ProbeBench lets you apply a known change to the optics, take another exposure and see what the new image reveals.

In a [288-episode simulation](https://github.com/noetherlabs/probebench/blob/main/docs/scalar-command-response-results.md), a fixed sequence gave the lowest average residual error when the mirror responded as expected. When the response was 10% weaker or stronger, an adaptive sequence did better on average. The fixed sequence still gave lower mean error for small initial aberrations.

[See the images](https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/report.md) · [Run the experiment](https://github.com/noetherlabs/probebench#run) · [Get the data](https://huggingface.co/datasets/noetherlabs/probebench)

### [Noether Twin](https://github.com/noetherlabs/noether-twin)

**Can eight images make a coarser optical model as accurate as a finer one?** We simulated a shift between the mirror and the telescope pupil. Fitting that shift improved predictions on the 128-sample grid in both shifted cases. The uncalibrated 256-sample model still had lower mean loss in all three cases.

[Read the study](https://github.com/noetherlabs/noether-twin/blob/main/results/registration_development_v1/README.md) · [Reproduce the figures](https://github.com/noetherlabs/noether-twin#install-and-check) · [Get the data](https://huggingface.co/datasets/noetherlabs/twin-registration-development-v1)

### [HCIPy](https://github.com/noetherlabs/hcipy)

**How can you tell whether a mirror has shifted?** In our simulation, two alignments produce the same image when the mirror is flat. Move one actuator by 30 nm and the images differ. This example uses HCIPy as the optical reference for Noether Twin.

[Run the mirror probe](https://github.com/noetherlabs/hcipy/tree/noether/registration-example/examples/noether) · [Explore the reference model](https://github.com/noetherlabs/noether-twin/blob/9cc854ea2b48e815badf72f7099deff851e6f512/src/noether_optics/bench/twin_intervention.py#L791-L867) · [Contribute](https://github.com/noetherlabs/.github/blob/main/CONTRIBUTING.md)

These experiments use simulations. The open question for a ground station is how much additional data reaches the modem during a pass with the same telescope.

<p align="center"><sub>ProbeBench and Noether Twin · <a href="https://github.com/noetherlabs/probebench/blob/main/LICENSE">Apache 2.0</a> &nbsp;·&nbsp; HCIPy · <a href="https://github.com/noetherlabs/hcipy/blob/noether/registration-example/LICENSE">MIT</a><br>Built in Bengaluru, India.</sub></p>

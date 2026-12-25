<p align="center">
  <a href="https://www.noether.one">
    <img src="https://raw.githubusercontent.com/noetherlabs/.github/4808528fb982fb54c6d24ea83d836aeebc90ae23/assets/noether-labs.png" alt="Noether Labs" width="100%">
  </a>
</p>

<p align="center"><strong>Noether Labs builds adaptive optics software for satellite laser links.</strong></p>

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

Turbulence distorts a satellite’s laser beam as it passes through the atmosphere. At the ground station, some of that light misses the receiving fiber. Noether Labs builds software to estimate the distortion and adjust a mirror to bring more light into the fiber.

## Research Index

### [ProbeBench](https://github.com/noetherlabs/probebench)

**Which measurement should a controller take next?** Two wavefronts can produce the same image and need opposite corrections. ProbeBench lets you apply a known change to the optics, take another exposure and see what the new image reveals.

In a [288-episode simulation](https://github.com/noetherlabs/probebench/blob/main/docs/scalar-command-response-results.md), a fixed sequence gave the lowest average residual error when the mirror responded as expected. When the response was 10% weaker or stronger, an adaptive sequence did better on average. The fixed sequence still gave lower mean error for small initial aberrations.

[See the images](https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/report.md) · [Run the experiment](https://github.com/noetherlabs/probebench#run) · [Get the data](https://huggingface.co/datasets/noetherlabs/probebench)

### [Noether Twin](https://github.com/noetherlabs/noether-twin)

**Can eight images make a coarser optical model as accurate as a finer one?** We simulated a shift between the mirror and the telescope pupil. Fitting that shift improved predictions on the 128-sample grid in both shifted cases. The uncalibrated 256-sample model still had lower mean loss in all three cases.

[Read the study](https://github.com/noetherlabs/noether-twin/blob/main/results/registration_development_v1/README.md) · [Reproduce the figures](https://github.com/noetherlabs/noether-twin#install-and-check) · [Get the data](https://huggingface.co/datasets/noetherlabs/twin-registration-development-v1)

Both studies use simulations. The open question for a ground station is how much additional data reaches the modem during a pass with the same telescope.

<p align="center"><sub><a href="https://github.com/noetherlabs/probebench/blob/main/LICENSE">Apache 2.0</a>. Built in Bengaluru, India.</sub></p>

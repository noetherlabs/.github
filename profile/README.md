<p align="center">
  <a href="https://www.noether.one">
    <img src="https://raw.githubusercontent.com/noetherlabs/.github/4808528fb982fb54c6d24ea83d836aeebc90ae23/assets/noether-labs.png" alt="Noether Labs" width="100%">
  </a>
</p>

<h3 align="center">Keeping satellite laser links in focus.</h3>

<p align="center">
  <a href="https://www.noether.one/research">Research</a> ·
  <a href="https://www.noether.one/docs">Documentation</a> ·
  <a href="https://huggingface.co/noetherlabs">Datasets</a> ·
  <a href="https://github.com/noetherlabs/.github/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

How much more data could a telescope receive from orbit if we changed only its software?

At a ground station, turbulence bends the incoming wavefront. Some of the laser light misses the receiving fiber. We build adaptive control and calibration software that estimates how to move a mirror to get more of that light into the fiber.

Two questions guide our open work. You can check either result with Python and the files in the repository.

<p align="center">
  <a href="https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/report.md"><img src="https://raw.githubusercontent.com/noetherlabs/probebench/3be18c5fcb6289a69364418dfc7c23aa84b806fe/results/development-20261014/ambiguity.png" width="48%" alt="Two signs of defocus before and after probing"></a>
  <a href="https://github.com/noetherlabs/noether-twin/blob/main/results/registration_development_v1/README.md"><img src="https://raw.githubusercontent.com/noetherlabs/noether-twin/b1a357dfd83ce94668a4b0e34d4d415e67868624/results/registration_development_v1/predictive-loss.png" width="48%" alt="Paired predictive loss at three mirror offsets"></a>
</p>

### [ProbeBench](https://github.com/noetherlabs/probebench) &nbsp;·&nbsp; Which image should we take next?

Two equally blurred stars can need opposite corrections. A small, deliberate change to the mirror reveals which way to move it. The cost is another exposure, and sometimes a much worse image while the mirror moves.

[Compare four ways to spend the same photons](https://github.com/noetherlabs/probebench#start-with-the-data) · [See the optical images](https://github.com/noetherlabs/probebench/blob/main/results/development-20261014/report.md) · [Contribute](https://github.com/noetherlabs/probebench#contribute)

### [Noether Twin](https://github.com/noetherlabs/noether-twin) &nbsp;·&nbsp; When does a finer model beat calibration?

We used eight images to estimate how far a mirror had shifted. Fitting that shift improved the coarse model in both shifted cases. A finer model with no adjustment still predicted the next images better on average in all three cases.

[Recompute the comparison](https://github.com/noetherlabs/noether-twin#check-the-result) · [Read the study](https://github.com/noetherlabs/noether-twin/blob/main/results/registration_development_v1/README.md) · [Contribute](https://github.com/noetherlabs/noether-twin#contribute)

Both studies use simulations. The field test we care about is how much useful data reaches the modem during a clear satellite pass.

---

<p align="center">
  <a href="https://www.noether.one">Website</a> ·
  <a href="https://github.com/noetherlabs">GitHub</a> ·
  <a href="https://huggingface.co/noetherlabs">Hugging Face</a> ·
  <a href="https://x.com/n01labs">X</a> ·
  <a href="mailto:founders@noether.one">Contact</a>
</p>

<p align="center"><sub><a href="https://github.com/noetherlabs/probebench/blob/main/LICENSE">Apache 2.0</a>. Designed in Bengaluru, India.</sub></p>

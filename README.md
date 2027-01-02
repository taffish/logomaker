# Logomaker

Logomaker draws sequence logos from character matrices or aligned FASTA sequences.

Logomaker is developed by the [Logomaker project](https://logomaker.readthedocs.io/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `logomaker` · `0.8.7-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/logomaker/0.8.7-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/logomaker) and [GHCR](https://github.com/taffish/logomaker/pkgs/container/logomaker).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Logomaker 0.8.7** is available as a Python library and through the `logomaker` command-line helper. Give the helper name before its subcommand, as in `logomaker matrix`. To write your own plotting script, choose `python` after the launcher and use `import logomaker` in **Python 3.12.13**. Plotting is headless.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install logomaker 0.8.7-r1
```

## Quick Start

Use a writable directory with no existing `demo.pdf`. This built-in example needs no input file and can overwrite a previous figure.

```sh
taf-logomaker-v0.8.7-r1 logomaker demo --name logo --output demo.pdf
```

Open `demo.pdf` to see the packaged example logo.

## Usage

Use `logomaker matrix` for tab-separated values or `logomaker alignment` for equal-length FASTA sequences.

Show TAFFISH package help:

```sh
taf-logomaker --help
```

Show helper help or version:

```sh
taf-logomaker -- --help
taf-logomaker -- --version
taf-logomaker logomaker matrix --help
taf-logomaker logomaker alignment --help
taf-logomaker logomaker demo --help
```

Run a Python script using the full upstream API:

```sh
taf-logomaker python plot_logo.py
```

Run a Python one-liner:

```sh
taf-logomaker python -c '"import logomaker; print(logomaker.__version__)"'
```

For `python -c`, keep the code string quoted as a literal argument as shown
above. For multi-line analysis, a script file or standard input is clearer.

### Matrix TSV Example

Input `matrix.tsv`:

```text
pos	A	C	G	T
0	0.70	0.10	0.10	0.10
1	0.10	0.70	0.10	0.10
2	0.10	0.10	0.70	0.10
3	0.10	0.10	0.10	0.70
```

Render an SVG:

```sh
taf-logomaker logomaker matrix \
  --input matrix.tsv \
  --output logo.svg \
  --matrix-type probability \
  --color-scheme classic \
  --title "Example logo"
```

The helper expects a tab-separated matrix. The optional first column may be
`pos`, `position`, or `index`; remaining columns must be single characters.
If `--to-type` is provided, the helper calls Logomaker's matrix transformation
API before drawing.

### Alignment Example

Input `aligned.fa`:

```text
>s1
ACGTAC
>s2
ACGTTC
>s3
ACGTGC
>s4
ACGTAC
```

Render a PNG information logo:

```sh
taf-logomaker logomaker alignment \
  --input aligned.fa \
  --output logo.png \
  --to-type information \
  --color-scheme classic
```

All sequences must have the same length. By default, `.` and `-` are ignored
when building the alignment matrix.

### Demo Example

```sh
taf-logomaker logomaker demo --name logo --output demo.pdf
```

The available upstream demo names are `fig1b`, `fig1c`, `fig1d`, `fig1e`,
`fig1f`, and `logo`.

### TAFFISH help

```sh
taf-logomaker-v0.8.7-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/logomaker/0.8.7-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

The helper writes matplotlib figures. Use `.png`, `.pdf`, `.svg`, or another
format supported by matplotlib. Existing output files may be overwritten by
matplotlib `savefig`.

TAFFISH does not impose an output directory for this tool app. Your helper
command or Python script controls output paths, so use explicit paths in
larger workflows.

## Technical Details

Release: [v0.8.7-r1](https://github.com/taffish/logomaker/tree/v0.8.7-r1) · [Package manifest](https://github.com/taffish/logomaker/blob/41819342a9540d71ffd745e39ad38893a6c39d1a/taffish.toml) · Image: `ghcr.io/taffish/logomaker:0.8.7-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Logomaker](https://logomaker.readthedocs.io/) 0.8.7, a
Python package for creating publication-quality sequence logos with matplotlib.

</details>

<details>
<summary>Package Identity</summary>

- name: `logomaker`
- command: `taf-logomaker`
- kind: `tool`
- TAFFISH version: `0.8.7-r1`
- container image: `ghcr.io/taffish/logomaker:0.8.7-r1`
- upstream: `jbkinney/logomaker` tag `v0.8.7`
- runtime: Python 3.12 with Logomaker 0.8.7
- app license: Apache-2.0
- upstream license: MIT

</details>

<details>
<summary>What Is Included</summary>

The image installs Logomaker from PyPI and includes its normal Python runtime
dependencies: NumPy, pandas, matplotlib, and the packages pulled in by those
libraries. It sets matplotlib to the headless `Agg` backend and bundles DejaVu
fonts so PNG, PDF, and SVG rendering works in containerized jobs.

Logomaker itself is primarily a Python API rather than a traditional CLI suite.
This TAFFISH app therefore provides a small convenience command named
`logomaker` for common shell workflows:

- `logomaker matrix` renders a logo from a TSV matrix.
- `logomaker alignment` renders a logo from aligned FASTA.
- `logomaker demo` renders one of the upstream demo figures.

The complete upstream API remains available through command mode with
`taf-logomaker python script.py`.

</details>

<details>
<summary>Boundaries</summary>

r1 is an offline Logomaker runtime plus a small TAFFISH helper CLI. It does not
bundle JupyterLab, notebook servers, external motif databases, online download
workflows, WebLogo, MEME Suite, or workflow-specific reporting templates.

The helper CLI is intentionally small and does not expose every `Logo`,
`Glyph`, matrix, or styling option. Those upstream features are available
through Python scripts:

```sh
taf-logomaker python custom_logo.py
```

Because TAFFISH command mode is enabled, helper subcommands should be called as
`taf-logomaker logomaker matrix ...`, `taf-logomaker logomaker alignment ...`,
or `taf-logomaker logomaker demo ...`. A call such as `taf-logomaker matrix ...`
would be interpreted as a request to run a container executable named `matrix`.

Network access is not required for the packaged smoke path. User scripts may
use the network only if the selected container backend and site policy allow
it; online resources are not part of the reproducible r1 contract.

</details>

<details>
<summary>Platform Notes</summary>

Native `linux/amd64` and `linux/arm64` builds are intended. No GPU runtime
arguments are configured. The image uses Python wheels and a headless
matplotlib backend.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Citation

Tareen A, Kinney JB. Logomaker: beautiful sequence logos in Python.
Bioinformatics 36(7):2272-2274 (2020). doi:
`10.1093/bioinformatics/btz921`; PMID: `31821414`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

taf-logomaker 0.8.7-r1

Purpose:
  Python 3.12 Logomaker runtime for publication-quality DNA, RNA, and protein
  sequence logos, plus a small TAFFISH helper command named logomaker.

Usage:
  taf-logomaker --help
  taf-logomaker --version
  taf-logomaker -- --help
  taf-logomaker -- --version
  taf-logomaker logomaker matrix --help
  taf-logomaker logomaker alignment --help
  taf-logomaker logomaker demo --help
  taf-logomaker python plot_logo.py

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   helper command, logomaker.

Default helper command:
  logomaker

Command mode:
  This app keeps TAFFISH command mode enabled. Non-option-leading arguments run
  commands inside the same container.

  Examples:
    taf-logomaker python script.py
    taf-logomaker python -c '"import logomaker; print(logomaker.__version__)"'
    taf-logomaker logomaker matrix --help
    taf-logomaker pip list

Common helper workflows:
  Matrix TSV to SVG:
    taf-logomaker logomaker matrix \
      --input matrix.tsv \
      --output logo.svg \
      --matrix-type probability \
      --color-scheme classic

  Aligned FASTA to PNG:
    taf-logomaker logomaker alignment \
      --input aligned.fa \
      --output logo.png \
      --to-type information \
      --color-scheme classic

  Upstream demo figure:
    taf-logomaker logomaker demo --name logo --output demo.pdf

Input formats:
  matrix    Tab-separated matrix. Columns after an optional pos, position, or
            index column must be single characters, for example A, C, G, T.
  alignment Aligned FASTA with all sequences the same length.
  python    Any input that your Python script reads through the upstream
            Logomaker, pandas, NumPy, or matplotlib APIs.

Output formats:
  The helper writes matplotlib figures. Use .png, .pdf, .svg, or another
  format supported by matplotlib. Existing output files may be overwritten by
  matplotlib savefig.

Packaged Python stack:
  Python 3.12, Logomaker 0.8.7, NumPy, pandas, matplotlib, and their required
  runtime dependencies.

Boundaries:
  Logomaker is primarily a Python API, not a large command-line suite. The
  helper CLI is a TAFFISH convenience layer for common matrix/alignment/demo
  figure generation. For full upstream functionality, run Python scripts with
  taf-logomaker python script.py.

  Because command mode is enabled, helper subcommands should be written as
  taf-logomaker logomaker matrix ..., not taf-logomaker matrix ... .

  r1 does not bundle JupyterLab, notebook servers, external motif databases,
  online downloads, WebLogo, MEME Suite, or workflow-specific reporting. The
  packaged smoke path is offline and uses synthetic matrices/alignment data.

Platform:
  Native linux/amd64 and linux/arm64 builds are intended. The image uses a
  headless matplotlib Agg backend and does not configure GPU runtime options.

Upstream:
  project: Logomaker
  homepage: https://logomaker.readthedocs.io/
  source:   https://github.com/jbkinney/logomaker
  version:  v0.8.7
  package:  pypi://logomaker==0.8.7
  license: MIT
  citation: Tareen A and Kinney JB. Logomaker: beautiful sequence logos in
            Python. Bioinformatics 36(7):2272-2274 (2020).
            doi: 10.1093/bioinformatics/btz921; PMID: 31821414.

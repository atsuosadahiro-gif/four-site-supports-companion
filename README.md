# Counting four-site supports at zero baseline increment

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · [Hexagon 2612.05382v1](https://hexagonmath.org/2612.05382v1)

Version 1.0.0 includes the submitted main.tex. See the manuscript for proofs and the disclosure of AI assistance. These checks do not establish the theorems.

[Zenodo archive v1.0.0](https://doi.org/10.5281/zenodo.25492695)

## Reproduction

Extract QSPACE-Unification-P4-v1.0.0.zip. From the extracted directory first run `sha256sum -c SHA256SUMS`. Use Python 3.12 with assertions enabled.

Run `python3 -EB check.py` and compare stdout with verification.txt. The script checks the manuscript digest, labels, references, bibliography keys, range syntax and selected rational exponent identities. It does not count supports or prove the conditional upper bound.

P3-map.csv indexes 25 dependencies by section and line in the source of [P3](https://hexagonmath.org/2612.04824v1) (reference SHA-256 9c475dba53602dad909fbbee889db5fe41e2f082b6e4ba9c2d3e1267c67a635b). Line numbers depend on that exact file. The separate editorial replay against earlier drafts is excluded.

## License

© 2026 Atsuo Sadahiro. [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit the author, provide the license link and indicate changes.

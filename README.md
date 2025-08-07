# Creyon25: A General Force Field for RNA, DNA, and Chemically-Modified Nucleic Acids

Welcome to the GitHub repository for **Creyon25**, a next-generation force field designed to enable accurate molecular dynamics (MD) simulations of RNA, DNA, and a wide range of chemically modified nucleic acids. This repository contains the parameter sets, documentation, and usage examples associated with our recent publication:

"A Generalized Framework for Developing Dihedral Torsion Energy Terms in Nucleic Acids Force Fields"

Chungwen Liang, David Pekker, Alessio Valentini, and Swagatam Mukhopadhyay

Journal of Chemical Theory and Computation Article ASAP

DOI: 10.1021/acs.jctc.5c00602

---

## Overview

Creyon25 is a generalizable force field framework specifically developed to model:

- **Canonical RNA and DNA duplexes**
- **RNA/DNA hybrid structures**
- **Chemically modified nucleotides** (Future work)

Key features of Creyon25:

- **Data-driven torsion parameterization** using QM reference data
- **Generalizable parameterization procedure** enabling extension to novel modifications
- **Benchmarking and validation** against solution NMR data and structural ensembles

---

## Usage

- ** Specific dihedral parameters for each residue are provided in ffbonded_define_XXXX.itp
- ** Through gromacs define tags, all dihedral parameters can be imported in the topology after gmx grompp



## Questions and Comments

- ** Contact: Chungwen.Liang@gmail.com

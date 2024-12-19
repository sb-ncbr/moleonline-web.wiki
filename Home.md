# Overview

**[MOLEonline](https://moleonline.biodata.ceitec.cz/)** web interface provides direct access to [MOLE](https://webchem.ncbr.muni.cz/Platform/App/Mole) functionality and enables online and easy-to-use detection and characterization of channels (pores and tunnels) within biomacromolecular structures. The web-based application enables two calculation modes: i) one is dedicated to analysing channels, while ii) the other is specifically designed for transmembrane pores. The tool is interconnected with other bioinformatics tools (e.g., [PDBe](https://www.ebi.ac.uk/pdbe/), [CSA](https://www.ebi.ac.uk/thornton-srv/m-csa/), [ChannelsDB 2.0](https://channelsdb2.biodata.ceitec.cz/), [OPM](https://opm.phar.umich.edu/), [UniProt](https://www.uniprot.org/), [PDBsum](https://www.ebi.ac.uk/thornton-srv/databases/pdbsum/), and [PDBe-KB](https://www.ebi.ac.uk/pdbe/pdbe-kb/)) to help set up and analyse acquired results. MOLEonline provides unprecedented analytics for the detection and structural characterization of channels and information about their numerous physicochemical features.

## Table of contents

* [User guide](https://github.com/sb-ncbr/moleonline-web/wiki/User-guide) step-by-step guide to using the MOLEonline web application
* [Documentation](https://github.com/sb-ncbr/moleonline-web/wiki/Documentation) information about the features and functionality of the web application
* [Method ](https://github.com/sb-ncbr/moleonline-web/wiki/Methods) describes the channel detection algorithm used in MOLE
* [FAQ](https://github.com/sb-ncbr/moleonline-web/wiki/FAQ) Frequently Asked Questions to address common queries
* [About](https://github.com/sb-ncbr/moleonline-web/wiki/About) contains contact information, limitations and references related to the wiki

# MOLEonline Features

**Channel calculation**
* Tunnels from the starting point to the surface or any other endpoint
* Automatic transmembrane Pores
* Help form with integrated submission for easier support

**Input**
* PDB and mmCIF files
* [PDBe](https://www.ebi.ac.uk/pdbe/) integration
* [PatternQuery](https://webchem.ncbr.muni.cz/Platform/PatternQuery) language support (ignore residues, start points)

**Parameters of calculation**
* Automatic starting points from cavities in 3D structure - Origin points
* Selection of starting/end points in sequence, residue selection, or XYZ point
* Selection of endpoints (It is possible to compute tunnels to only one user-specified exit) with Ctrl+left click
* Several weight functions for computing tunnels (Length, Voronoi scale weight functions)
* Computation of "User Pores" now works for any cavity, not just the "surface"

**Pore mode**
* Enhancement of transmembrane pore calculations with the use of the OPM database or MEMEMBED program
* Visualization of membrane region

**Visualization**
* [Mol* Viewer](https://molstar.org/) for visualization of structure
* Colouring of channels based on physicochemical properties
* Layered Channel profile with physicochemical properties and residue lists
* Multiple layers can be selected/deselected to show average properties and a list of residues only around important areas of the channel
* Connectivity to [ChannelsDB](https://channelsdb2.biodata.ceitec.cz/)
* 2D diagrams of secondary structures using [2DProts](https://2dprots.ncbr.muni.cz/)

**Properties of channels**
* Geometrical properties
   * Length, Radius, Free Radius and BRadius
* Physicochemical properties
   * Charge, Mutability, Polarity, Hydropathy, Hydrophobicity, Lipophilicity, Water solubility

**Export of results**
* Output of visualisation of channel analysis in mmCIF format
* Export parameter for calculation of channel - JSON
* Properties of channels - CSV, XML, JSON
* Channel profile in PNG or SVG format
* Output visualization to PyMOL, VMD, and Chimera
* PDF report or within ZIP archive

**Previous versions**
* [MOLEonline (2018)](https://mole.upol.cz/) - Pravda L, Sehnal D, Toušek D, Navrátilová V, Bazgier V, Berka K, Svobodová Vařeková R, Koča J, Otyepka M: [MOLEonline: a web-based tool for analyzing channels, tunnels and pores (2018 update).](https://academic.oup.com/nar/article/46/W1/W368/4990029) Nucleic Acids Research, 46(W1), W368–W373, 2018. ([DOI](https://doi.org/10.1093/nar/gky309))
* [MOLEonline 2.0](http://old.mole.upol.cz/) - Berka K, Hanák O, Sehnal D, Banáš P, Navrátilová V, Jaiswal D, Ionescu CM, Svobodová Vařekova R, Koča J, Otyepka M: [MOLEonline 2.0: interactive web-based analysis of biomacromolecular channels.](https://academic.oup.com/nar/article/40/W1/W222/1071280) Nucleic Acids Res., 40(W1), W222-W227, 2012. ([DOI](https://doi.org/10.1093/nar/gks363))

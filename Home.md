# Overview

**[MOLEonline](https://moleonline.biodata.ceitec.cz/)** web interface provides direct access to MOLE functionality and enables online and easy-to-use detection and characterization of channels (pores and tunnels) within biomacromolecular structures. The web-based application enables two modes of calculation: one is dedicated to the analysis of channels, while the other is specifically designed for transmembrane pores. The tool is interconnected with other bioinformatics tools (e.g., PDBe, CSA, ChannelsDB, OPM, UniProt) to help set up and analyse acquired results. MOLEonline provides unprecedented analytics for the detection and structural characterization of channels, as well as information about their numerous physicochemical features.

## Table of contents

* [User guide](https://github.com/sb-ncbr/moleonline-web/wiki/User-guide) step-by-step guide to using the MOLEonline web application
* [Documentation](https://github.com/sb-ncbr/moleonline-web/wiki/Documentation) information about the features and functionality of the web application
* [Method ](https://github.com/sb-ncbr/moleonline-web/wiki/Methods) describes the channel detection algorithm used in MOLE
* [FAQ](https://github.com/sb-ncbr/moleonline-web/wiki/FAQ) Frequently Asked Questions to address common queries
* [About](https://github.com/sb-ncbr/moleonline-web/wiki/About) contains contact information, limitations and references related to the wiki

# MOLEonline Features

**Channel calculation**
* Tunnels from the starting point to the surface or any other end point
* Automatic transmembrane Pores
* Help form with integrated submission for easier support

**Input**
* PDB and mmCIF files
* [PDBe](https://www.ebi.ac.uk/pdbe/) integration
* [PatternQuery](https://webchem.ncbr.muni.cz/Platform/PatternQuery) language support (ignore residues, start points)

**Parameters of calculation**
* Automatic starting points from cavities in 3D structure - Origin points
* Selection of starting/end points in sequence, residue selection, or XYZ point
* Selection of end points (It is possible to compute tunnels to only one user-specified exit) with Ctrl+left click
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
* Connectivity to [ChannelsDB](http://ncbr.muni.cz/ChannelsDB/)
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
* User contributions to ChannelsDB annotations




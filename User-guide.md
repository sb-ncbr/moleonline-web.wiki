# User guide

## Initialisation 
The Initialisation Panel is located on the Home page, enabling the user to upload the structure to MOLEonline. 

![moleonline_Initialisation](https://github.com/user-attachments/assets/3c82c7a0-5a59-4c82-9a96-62e7be8f4f3a)

Figure 1. Initialization panel on the Home page

**PDBID** - The PDBID menu is used to access the structure directly from the Protein Data Bank in Europe using the [CoordinateServer](http://www.ebi.ac.uk/pdbe/coordinates/) service. It is possible to import only one structure at a time. Optionally, an Assembly ID can be used to upload the targeted part of the structure.

**File** - The File menu is used to upload structure from computer files. The molecular structures can be uploaded in PDB or mmCIF formats. ZIP and GZIP archives are supported up to the maximum file size of 100 MB. For example, you can prepare structure only with chain A with removed ligand molecule. 

**Last session** - The Last session menu is used to access the previous session. Each session has a random ID assigned to ensure private access. 

## Submission

### MOLEonline result webpage

### Choosing a starting point

Firstly, you can choose from the automatic starting points. Loading a structure will trigger the automatic detection procedure. Once the structure is loaded, you can click on one of these options on the Compute panel on the left side.		
* CSA – residues from the Catalytic Site Atlas (http://www.ebi.ac.uk/thornton-srv/databases/CSA/) 				
* Origins – either CSA Origins (green balls) or Computed origins in each cavity (blue balls) 				
* Cofactor starting points 			

Or use your own starting point:
* Exact residue, atom or point – you can choose it directly in the structure by clicking on the position 				
* Choose residue in the Protein Sequence 	
* Using PatternQuery language			
* Choose the tetrahedron on the structure's surface by clicking Ctrl + left mouse if you intend to compute pores or paths. 

![result](https://github.com/user-attachments/assets/718971c9-ea3c-4ade-9df0-2670c57699f1)
_Figure xx:_

The submit button is situated in the bottom left corner. 

### Load parameters
TODO

## Visualisation
Interactive channel visualisation runs in Mol* Viewer. Here, you can visualise various graphical elements, such as loaded structures or any cavities, tunnels, and pores that have been found. Additional graphical elements include the molecular surface, along with tunnel start points and tunnel exit points. Mol* Viewer allows using several representations, such as sticks, cartoons, lines, etc., to visualise the structure and the computed channels or pores. 	

Channels can be coloured according to their physicochemical properties. We significantly enhance our understanding of molecular interactions by visualising these channels based on attributes such as charge and hydrophobicity.

Visualising 2D diagrams of secondary structures of domains in structures is possible using the 2DProts button on the right side. Offered diagrams visualise the relative distance between single secondary structure elements, as well as the position of amino acids that comprise each element in the sequence of the domain.

## Export Data

You can download the report of the computed channels or pores by clicking the Download Report button in several formats in the upper left corner of the visualisation window. You can choose from mmcif, Molecule, PyMol, VMD, PDB, Chimera, JSON, PDF Report or the whole report (all computed data, including structures, channel profiles and physicochemical properties) in zip format. 

You can also download the profile of the individual channel by clicking on the Export button next to the profile and choosing if you want to obtain the PNG or SVG. 	

Export parameters for submission. TODO
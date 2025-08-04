# Loading structure
The Initialisation Panel (see Figure 1) is located on the Home page, enabling the user to upload the structure to MOLEonline. 

* **PDBID** - access the structure directly from the Protein Data Bank in Europe using the [CoordinateServer](http://www.ebi.ac.uk/pdbe/coordinates/) service. It is possible to import only one structure at a time. Optionally, an Assembly ID can be used to upload the targeted part of the structure.

* **File** - upload structure from computer files. The molecular structures can be uploaded in PDB or mmCIF formats. ZIP and GZIP archives are supported up to the maximum file size of 100 MB. For example, you can prepare structure only with chain A with removed ligand molecule. 

* **Last session** - access the previous session. Each session has a random ID assigned to ensure private access. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/5c8a0698-b57e-4900-85c6-cb526bd7e36a" alt="moleonline_Initialisation" width="400">


  <p>Figure 1. Initialisation panel on the Home page</p>
</div>



# Submission

## MOLEonline Computation detail webpage

The interface is structured with the following components. On the left, you can find a panel where switching between the Compute and Channels panels is possible. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/462122d1-7fd3-4dfb-b7ab-66ced0527943"  alt="moleonline_result" width="1000">
  <p>Figure 2 – MOLEonline Computation detail webpage of resting state of proline utilization A (PDB ID 4nm9)</p>
</div>

## Mode selection and Channel calculation parameters

Users can switch the submission settings to **Pore mode** and **Channels mode** in the Compute panel.

* **Pore mode** focuses on detecting transmembrane pores using membrane positioning data from the [OPM database](http://opm.phar.umich.edu/) or the [MEMEMBED program](http://bioinfadmin.cs.ucl.ac.uk/downloads/memembed/). Parameters include the option to calculate pores only within the transmembrane region and settings tailored for β-barrel structures.

* **Channels mode** enables the identification of channels and other pore types. Users can define start and end points manually or use automatic definitions. Adjustable parameters include probe radius, surface coverage, bottleneck tolerance and more. 

For a comprehensive description of all parameters and options, please refer to the [Documentation](https://github.com/sb-ncbr/moleonline-web/wiki/Documentation#mode-selection-and-channel-calculation-parameters).

## Choosing a starting point

Firstly, you can choose from the automatic starting points. Loading a structure will trigger the automatic detection procedure. Once the structure is loaded, you can click on one of these options on the Compute panel on the left side.		
* **CSA** – residues from the [Catalytic Site Atlas](https://www.ebi.ac.uk/thornton-srv/m-csa/) 				
* **Origins** – either CSA Origins (green balls) or Computed origins in each cavity (blue balls) 				
* **Cofactor** starting points 			

Or use your own starting point (see Figure 3):
* Exact **residue**, **atom** or **point** – you can choose it directly in the structure by clicking on the position 				
* Choose residue in the **Protein Sequence**	
* Using **PatternQuery language**			
* Choose the tetrahedron on the structure's surface by **Ctrl + left mouse** if you intend to compute pores or paths 

The _Submit_ button is in the Compute panel's bottom left corner. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/d693071c-a3be-4f89-bedc-cc16cbc49258" alt="submit" width="400">
  <p>Figure 3 – Interactive selection of start and end points via residues or XYZ coordinates. The endpoint can be selected as a facet on the surface with a Ctrl + left mouse click.</p>
</div>


## Load parameters

Parameters from previous calculations can be easily reloaded. Once the channels are calculated, the submission parameters for the macromolecular structure can be exported in JSON format (see Figure 4). These parameters can be reloaded in future sessions using the _Load params_ button, enabling a new calculation to determine the channels. 

The _Load params_ is in the Compute panel's bottom right corner. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/cb2b4d95-9b31-4362-8b6a-1caf173aa52b" alt="Load params" width="400">
  <p>Figure 4 – Example of settings used for submission of calculation of channels at result webpage for PDB ID 1TQN.</p>
</div>


# Visualisation
Interactive channel visualisation runs in **Mol\* Viewer**. Here, you can visualise various graphical elements, such as loaded structures or any cavities, tunnels, and pores that have been found. Additional graphical elements include the molecular surface, along with tunnel start points and tunnel exit points. Mol* allows using several representations, such as sticks, cartoons, lines, etc., to visualise the structure and the computed channels or pores. 	

**Channels can be coloured** according to their physicochemical properties (see Figure 5). We significantly enhance our understanding of molecular interactions by visualising these channels based on attributes such as charge or hydrophobicity.

<div align="center">
  <img src="https://github.com/user-attachments/assets/b1dc28a1-0fd3-454e-8447-174fbf5749a2" alt="channel_prop" width="1000">
  <p>Figure 5 – The channel is displayed with colour coding based on hydrophobicity on the results webpage for PDB ID 1K4C.</p>
</div>

Visualizing 2D diagrams of secondary structures within domains is possible using **2DProts** (see Figure 6). Offered diagrams visualise the relative distance between single secondary structure elements and the position of amino acids that comprise each element in the sequence of the domain. The 2D diagram contains two types of symbols that represent secondary structures:

* **Arrow**: represents a strand
* **Bar**: represents a helix

Users can view the diagram by clicking on _2DProts_ at the bottom left of the visualisation window. The diagram can be exported by clicking on _Download SVG_.


<div align="center">
  <img src="https://github.com/user-attachments/assets/f7e676df-fe8e-41ec-9d9c-bd476a2e7ffc" alt="2Dprot_viz" width="1000">
  <p>Figure 6 – Visualization of 2D diagram computed by 2DProts on the results webpage for PDB ID 1K4C.</p>
</div>

# Export Data

Users can download the report of the computed channels or pores by clicking the _Download_ button in several formats in the upper left corner of the visualisation window. You can choose from **Molecule (cif), PyMol, VMD, PDB, Chimera, JSON, PDF Report** or as a complete **zip file** containing all computed data (structures, channel profiles, and physicochemical properties).

The mmCIF files offer a detailed overview of each channel. A comprehensive reference to the contents can be found in the mmCIF extension dictionary: [https://github.com/sb-ncbr/tunnels-schema](https://github.com/sb-ncbr/tunnels-schema).  

Additionally, individual channel profiles can be downloaded by clicking the _Export_ button next to the profile and selecting either **PNG** or **SVG** format.


# MOLEonline Usage Examples

We have created a comprehensive step-by-step guide to showcase the diverse functionalities of MOLEonline with two usage examples.


## I. Visualisation of the membrane pore
### Pentameric ligand-gated ion channels with PDB ID 6hzw

To load a structure into MOLEonline, use the initialisation panel located on the homepage.

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/6ff4ddd2-9e69-4ac7-8e7d-52d8de18d5fc" />
</div>

Once the structure is loaded into MOLEonline, switch to pore mode (marked in red) in the left panel and click "submit" (marked in red). 

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/de9572f1-b3ab-4570-a241-555b03ca5010" />
</div>

After the computation is complete, the structure with the pore will be visualised by Mol* in the centre. The submission and computed pore options will be available in the left panel. Click on the pore in the visualised structure to display the channel profile and properties.

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/503cfac5-a80e-4cf8-b339-0ec4596b2541" />
</div>

To change the colour of the visualised pore based on its properties, click the box next to "Colour the channel in Mol*" (marked in red).

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/243f70b5-2b27-441d-b1c9-b0de12c35650" />
</div>

To change the colour of the visualised pore in submissions in the left panel. Click on the square situated to the right of the tunnel's name (marked in red). 

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/b521e3ba-bac9-454a-9901-5c56b56ae885" />
</div>

To change the background colour, select the Mol* settings icon (marked in red) on the right side of the screen. 

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/b4d259b6-60a9-4eee-a657-3339606e7b78" />
</div>

You can also modify the visualisation of the structure using the Mol* Viewer, which is accessible via the icon located on the right side of the screen (marked in red). This allows you to adjust various settings, such as the colour and type of visualisation for the structure.

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/c39926e7-b0ce-4a79-8549-f2e062670232" />
</div>

## II. Visualisation of the secondary structure
### Cytochrome P450 2C8 with PDB ID 2nnj

To load a structure into MOLEonline, use the initialisation panel located on the homepage.

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/758f0ae2-dc79-48ba-b9b8-2c3183bd8970" />
</div>

Once the structure is loaded into MOLEonline, click the "2DProts" button (marked in red) on the right side of the interface to begin the computation. This will trigger the processing of your structure, generating a 2D representation. 

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/093e340d-640f-4647-845f-46abf325e874" />
</div>

Click to start computing icon. The computation may take a few moments, depending on the complexity of the structure.

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/99410032-aca1-4d8d-a5c6-509a034b8a98" />
</div>

Once the computation is complete, the resulting 2DProts visualisation will be available for viewing, or you can download the generated 2DProts as an SVG file (marked in red).

<div align="center">
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/102a2988-8301-408a-b78c-0c1b4e34953d" />
</div>



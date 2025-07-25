# Initialization

* Upload from the PDBe database via **PDB ID** with **Assembly ID** (optional) or as a biological unit (recommended).
* Upload **PDB** or **mmCIF** formats.

# Mode selection and Channel calculation parameters

The interface is structured with the following components.
On the left, you can find a panel where switching between the _Compute_ and _Channels panels_ is possible. In the compute panel, you can switch the submission settings to **Pore mode** and **Channels mode**.


<div align="center">
  <img src="https://github.com/user-attachments/assets/4853feca-4eaf-42cc-a3fd-d004c60155d4" alt="submit_results" width="1000">
  <p>Figure 1 – MOLEonline result webpage for PDB ID 1TQN.</p>
</div>

**Pore mode** - transmembrane pores
* Membrane position from the  [Orientations of Proteins in Membranes (OPM) database](http://opm.phar.umich.edu/) or calculated with the [MEMEMBED](http://bioinfadmin.cs.ucl.ac.uk/downloads/memembed/) program
* _Membrane region parameter_ - calculate pore in the transmembrane region only
* _Beta structure parameter_ - recommended for transmembrane regions formed by β-barrel structure


**Channels mode** - identification of channels and other types of pores

* Start and end point user definition. 						
   * list of residues (selectable from sequence or 3D structure)
   * XYZ coordinates							
   * using [PatternQuery language](http://ncbr.muni.cz/PatternQuery/)
   * on the surface using Ctrl + left mouse click (Figure 1)

<div align="center">
  <img src="https://github.com/user-attachments/assets/d693071c-a3be-4f89-bedc-cc16cbc49258" alt="submit" width="400">
  <p>Figure 3 – Interactive selection of start and end points via residues or XYZ coordinates. End point can be selected as a facet on the surface with Ctrl + left mouse click.</p>
</div>

* Automatic Start points definition in the deepest points within cavities - 
   * **Origins** 
   * CSA -residues from the [Catalytic Site Atlas (CSA)](https://www.ebi.ac.uk/thornton-srv/m-csa/)
   * Cofactor

* Cavity parameters 						
   * _Probe Radius_ (default 5 Å) - define coarseness of the surface (larger values are recommended for the detection of larger channels, e.g. 20 Å for detection of peptide channel in ribosome) 				
   * _Interior Threshold_ (default 1.1 Å) - define the minimal size of tetrahedrons (smaller allows detection of channels with smaller bottlenecks) 	
	
* Channel parameters 						
   * _Origin Radius_ (default 5 Å) - optimisation of starting point within the sphere 
   * _Surface Cover Radius_ (default 10 Å) - only channels with endpoints further than this parameter apart are shown 	
   * _Weight Function_ selection of priority among channels 
      * **Voronoi scale** (default) - adds to the original Length and Radius weight function and the differences between the geometrical centres of tetrahedrons and resulting channel spheres. As such, the Voronoi scale weight function prefers inward-facing tetrahedrons. Weight is calculated as W = (L/(D*D+ε))*(S(a)+S(b)), where L is the length of the edge, D is the distance to the closest vdW sphere, ε is a small number to avoid division by zero and S(a) and S(b) is the distance between the centre of geometrical centres of two closest tetrahedrons and resulting channel spheres. 					
      * **Length+Radius** (original in previous MOLEonline version) - the weight of edges for channels are calculated as W = L/(D*D+ε), 		
      * **Length** - weight is calculated just as W = L. This function does not take into account bottlenecks. 					
   * Merge Pores (disabled on default) - merge tunnels starting from the same starting point to form pores 							
   * Automatic Pores (disabled on default) - compute pores in all cavities 	

* Channel Advanced parameters 						
   * _Bottleneck Radius_ (default 1.2 Å) - minimum radius of the channel 		
   * _Bottleneck Tolerance_ (default 3 Å) - maximum length of channel segment narrower than bottleneck radius. It can be used for closed-channel detection
   * _Max Tunnel Similarity_ (default 0.7) - limit of similarity of tetrahedrons between channels. A longer, similar channel is discarded.


Calculated channels are sorted according to their type in the Channel panel:	
* Tunnels (from starting point to surface endpoint)
* Pores (from surface to surface through structure)
* Paths (between two defined points)	

Channels are further sorted according to their cavities by their lengths.

Interactive **channel visualisation runs in Mol\***.

The **channel profile** can be seen in the bottom right corner of the webpage. Two profiles can be visualised simultaneously, showing physicochemical properties along channel length (on the x-axis):

* by colour filling (for more, see [methods](https://github.com/sb-ncbr/moleonline-web/wiki/Methods))
   * _charge_ 		
   * _hydrophobicity_
   * _hydropathy_	
   * _polarity_ 
   * _lipophilicity_ - logP-scale and logD-scale 
   * _solubility_ - logS-scale 
   * _mutability_

* by y-axis value 				
   * _Radius_ - radius of maximum sphere in this layer.
   * _Free Radius_ - channel radius to only main chains of the lining amino acids. It may represent the maximal radius given by the position of the protein backbone, which can be achieved by reconformation of the amino acid side chain aside from the channel or virtual glycine mutation. 		
   * _BRadius_ – Radius + RMSF calculated from B-factors of residues within individual layers	

Overall results for all considered channels are also summarised in **Channels properties**. Also, channels can be coloured according to their physicochemical properties.

<div align="center">
  <img src="https://github.com/user-attachments/assets/48389607-6d5b-4fba-ab5b-4b4de9325510" alt="docum_profile" width="800">
  <img src="https://github.com/user-attachments/assets/0d2e7321-194d-4803-982c-f58127f302e1" alt="docum_proper" width="800">
  <p>Figure 2 – Example of channel profile and tunnel properties.</p>
</div>

# Submissions

Each submitted job is assigned a unique random job ID to ensure private and secure access to the results. Users can easily browse the history of their submissions by accessing the history located in the bottom left corner.

Users can compare their computed channels with the annotated channels stored in the [ChannelsDB 2.0](https://channelsdb2.biodata.ceitec.cz/) database if such annotations are available. This feature provides valuable insights by allowing users to evaluate their findings against previously characterized channels.


# Export of results

### mmCIF format

The results of calculations can be downloaded in mmCIF format, which provides a detailed overview of each channel, containing various information essential for tunnel identification and analysis. It includes the ID by which the tunnel can be identified and the type of tunnel (e.g. pore, path, etc.).  The calculation method and software used in the analysis, such as MOLE or Caver, are included.

Each tunnel has its profile, containing the XYZ coordinates defining the tunnel's centre and radius. Another part of the file includes the channel profile layers, which detail the individual layers of the tunnel along with their calculated physicochemical properties.

The complete reference can be found in the mmCIF extension dictionary: [https://sb-ncbr.github.io/tunnels-schema/schemas/mmcif_tunnels_v10.dic](https://sb-ncbr.github.io/tunnels-schema/schemas/mmcif_tunnels_v10.dic)

**Results can be downloaded in other formats:**
* Channel coordinates in **mmCIF** and **PDB** format
* **PyMol**, **VMD**, and **Chimera** visualisation scripts
* All information as rich **JSON** or **ZIP** (containing CSV, XML) files for further textual analysis
* Channel profiles in **PNG** or **SVG** format
* Report for individual channels can be downloaded in **PDF** format




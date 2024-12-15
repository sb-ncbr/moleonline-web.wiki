# Initialization

* Upload from the PDBe database via PDBID with Assembly ID (optional) or as a biological unit (recommended).
* Upload PDB or mmCIF formats.

# Mode selection and Channel calculation parameters

The interface is structured with the following components.
On the left, you can find a panel where switching between the Compute and Channels panels is possible. In the compute panel, you can switch the submission settings to Pore mode and Channels mode.

**Pore mode** - transmembrane pores
* membrane position from[ the Orientations of Proteins in Membranes (OPM) database](http://opm.phar.umich.edu/) or calculated with[ the MEMEMBED program](http://bioinfadmin.cs.ucl.ac.uk/downloads/memembed/) 
* Membrane region parameter - calculate pore in the transmembrane region only
* Beta structure parameter is recommended for transmembrane regions formed by β-barrel structure


**Channels mode** - identification of channels and other types of pores

* Start and end point user definition. 						
   * list of residues (selectable from sequence or 3D structure)
   * XYZ coordinates							
   * using[ PatternQuery language](http://ncbr.muni.cz/PatternQuery/)
   * on the surface using Ctrl + left mouse click (Figure 1)

<div align="center">
  <img src="https://github.com/user-attachments/assets/d693071c-a3be-4f89-bedc-cc16cbc49258" alt="submit" width="400">
  <p>Figure 3 – Interactive selection of start and end points via residues or XYZ coordinates. End point can be selected as a facet on the surface with Ctrl + left mouse click.</p>
</div>

* Automatic Start points definition in the deepest points within cavities - 
   * Origins 
   * CSA -residues from the[ Catalytic Site Atlas (CSA)](https://www.ebi.ac.uk/thornton-srv/databases/CSA/)
   * Cofactor

* Cavity parameters 						
   * Probe Radius (default 5 Å) - define coarseness of the surface (larger values are recommended for the detection of larger channels, e.g. 20 Å for detection of peptide channel in ribosome) 				
   * Interior Threshold (default 1.1 Å) - define the minimal size of tetrahedrons 	(smaller allows detection of channels with smaller bottlenecks) 	
	
* Channel parameters 						
   * Origin Radius (default 5 Å) - optimisation of starting point within the sphere 
   * Surface Cover Radius (default 10 Å) - only channels with endpoints further than this parameter apart are shown 	
   * Weight Function selection of priority among channels 
      * Voronoi scale (default) - adds to the original Length and Radius weight function and the differences between the geometrical centres of tetrahedrons and resulting channel spheres. As such, the Voronoi scale weight function prefers inward-facing tetrahedrons. Weight is calculated as W = (L/(D*D+ε))*(S(a)+S(b)), where L is the length of the edge, D is the distance to the closest vdW sphere, ε is a small number to avoid division by zero and S(a) and S(b) is the distance between the centre of geometrical centres of two closest tetrahedrons and resulting channel spheres. 					
      * Length+Radius (original in previous MOLEonline version) - the weight of edges for channels are calculated as W = L/(D*D+ε), 		
      * Length-weight is calculated just as W = L. This function does not take into account bottlenecks. 					
   * Merge Pores (disabled on default) - merge tunnels starting from the same starting point to form pores 							
   * Automatic Pores (disabled on default) - compute pores in all cavities 	

* Channel Advanced parameters 						
   * Bottleneck Radius (default 1.2 Å) - minimum radius of the channel 		
   * Bottleneck Tolerance (default 3 Å) - maximum length of channel segment narrower than bottleneck radius. It can be used for closed channel detection
   * Max Tunnel Similarity (default 0.7) - limit of similarity of tetrahedrons between channels. A longer, similar channel is discarded.

![Channel_submit](https://github.com/user-attachments/assets/80b9b184-f1d9-420e-8bde-757a85f3148a)

Calculated channels are sorted according to their type in the Channel panel:	
* Tunnels (from starting point to surface endpoint)
* Pores (from surface to surface through structure)
* Paths (between two defined points)	

Channels are further sorted according to their cavities by their lengths.

Interactive channel visualisation runs in Mol* Viewer.

The channel profile can be seen in the bottom right corner of the webpage. Two profiles can be visualised simultaneously, showing physicochemical properties along channel length (on the x-axis):

* by colour filling (for more, see methods)
   * charge 			
   * hydrophobicity
   * hydropathy 	
   * polarity 
   * lipophilicity - logP-scale and logD-scale 
   * solubility - logS-scale 
   * mutability 	

* by y-axis value 				
   * Radius - radius of maximum sphere in this layer.
   * Free Radius - channel radius to only main chains of the lining amino acids. It may represent the maximal radius given by the position of the protein backbone, which can be achieved by reconformation of the amino acid side chain aside from the channel or virtual glycine mutation. 			
   * BRadius - adds to the Radius value RMSF of the residues along the channel (calculated from B-factors stored with the structure) to reflect local flexibility.

Overall results for all considered channels are also summarised in Channels properties. Also, channels can be coloured according to their physicochemical properties.

![channel_profile](https://github.com/user-attachments/assets/48389607-6d5b-4fba-ab5b-4b4de9325510)
![chennel_property](https://github.com/user-attachments/assets/0d2e7321-194d-4803-982c-f58127f302e1)


Figure xx: Channel profile and channels properties of tunnel.

# Submissions

Each job has a random job ID to ensure private access.

The history of individual submissions within job ID can be browsed in the bottom left corner.

The user can compare their own results with the annotated channels deposited in ChannelsDB if available.

The user can also send the results as input for channel annotation to ChannelsDB using a simple form available at the top panel of the page.

# Export of results

Results can be downloaded in various formats:
* macromolecule and channels in mmCIF format
* channel coordinates in PDB format
* PyMol, VMD, and Chimera visualisation scripts
* all information as rich JSON or ZIP (containing CSV, XML) files for further textual analysis
* Channel profiles in PNG or SVG format
* Report for individual channels can be downloaded in PDF format.




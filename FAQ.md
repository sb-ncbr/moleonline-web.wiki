# General


### Q: Do you have a question?

Please don’t hesitate to ask! You can reach us by email: [mole@upol.cz](mailto:mole@upol.cz). 
You can also use the Help button in your session, which will directly point us to the problem at hand.


### Q: I am a first-time user. What do I do to find channels in my structure?

First, at least briefly skim through the documentation, as this will give you a better idea of who this service is meant for and how you can make the best of it. To begin, try the automatic detection of starting points (just press submit). This might give you a clue where there are channels in your structure, and then you can select those closest to the site of your interest (i.e. active site, cofactors, etc.) or try to select end points of the pore by clicking on the molecular surface. Alternatively, load any existing channels deposited in the [ChannelsDB](http://ncbr.muni.cz/ChannelsDB/).


# Tunnel detection


### Q: What should the user do to overcome the program's limitations?

Here, we provide several tips on how some of the limitations of the implemented algorithms could be overcome as well.

* The first limitation is that the tunnel is shown only as balls of maximum size along the centerline. This limitation can be overcome when starting points are put along the channel to find whether there are bulges along the central line. However, the centerline provides a good measure to actually show where the channels are localized in the structure.

* The second limitation is the use of atom-centered Voronoi mesh. It is difficult to overcome, and the real improvement is debatable. The atom-centered Voronoi mesh can be replaced, e.g., by a power diagram, which will improve precision. However, such improvement is small compared to the uncertainties associated with the chosen structures (e.g. X-ray structures with finite resolution, which is generally higher than 0.8 Å).

However, we are certain that a user can face many problems trying to analyze his/her specific molecule. We are ready to help users, and we provide feedback via email: [mole@upol.cz](mailto:mole@upol.cz) to resolve specific problems.


### Q: I have tried to find tunnels, but I could not get any, or they do not seem relevant to my query. What should I do?

A number of reasons can cause this. Always bear in mind that we are happy to help you with any issues you might encounter, so don’t be shy and ask for help! Here is a list of the most common issues:

**1. The setup of ProbeRadius, InteriorThreshold, or filtering criteria was wrong.**

Setting up the two key parameters can be, at times, critical for the proper identification of channels. These parameters can be thought of as a lower bound (_InteriorThreshold_) and an upper bound (_ProbeRadius_) threshold for a channel radius. Therefore, if the expected channel is supposed to be wide in its radius, the _ProbeRadius_ parameter needs to be increased, preferably above the expected channel radius. Likewise, if the channel is expected to pass through a constringency region with a local narrowing, the _InteriorThreshold_ needs to be set below the expected minimal channel radius.

Finally, all the channels are the subject of the filtering step. Try adjusting the values of _MaxTunnelSimilarity_, _BottleneckRadius_ or _BottleneckLength_. It is always good practice to set _BottleneckRadius_ a little lower than _InteriorThreshold_ and allow _BottleneckLength_ to cover for small local narrowings beyond this threshold.

Example:
<div align="center">
  <img src="https://github.com/user-attachments/assets/6eb259d2-d790-4ad2-9884-9a06366681ae" alt="faq_a_example" width="1000"> 
  <p>Left - Channel of PLP-dependent Acetyl-CoA transferase CqsA (PDB ID: 3KKI) ProbeRadius set to value 5. Right - ProbeRadius set to 20 showed an overestimation of the parameter.</p>
</div>

**2. The location of the active site (channel starting point) is wrong.**

Even if the two major parameters are set correctly, the deemed channels still cannot be seen in certain cases. The MOLE algorithm is designed to identify channels leading to the buried sites inside the protein structure. Therefore, if your active site is located in a shallow pocket or even on the protein surface, the channel analysis will not help here.

Alternatively, if your active site is buried within a protein body, you can enlarge the space to search for potential channel starts by increasing the _OriginRadius_ parameter.

Example:
<div align="center">
  <img src="https://github.com/user-attachments/assets/0cde803b-e7af-4812-b1ed-b08d9518bf30" alt="faq_b_example" width="1000"> 
  <p>Tyrosine kinase EphB4 (pdb id: 2vwx) with a shallow open pocket, for which the channel analysis is pointless.</p>
</div>


**3. Substrate is blocking the channel.**

MOLE, in its default settings, considers only protein/DNA/RNA atoms, effectively discarding any het groups and solvent molecules prior to the calculation. However, even this can be modified in order to keep, for instance, cofactors in the structure prior to the calculation. The algorithm heavily relies on the correct annotation in the input structure. That is the annotation of the _atom_site.group_PDB field, which is set to either ATOM or HETATM in the mmcif/PDB language.

Example:
<div align="center">
  <img src="https://github.com/user-attachments/assets/30fc8f13-dcce-4fa3-bf41-af8f88f53fc8" alt="faq_c_example" width="1000"> 
  <p>Structure of CYP3A4 with bound erythromycin (PDB ID: 2J0D; left), which is blocking the opening of the access channels. Discarding of the erythromycin molecule allows the proper calculation of access channels (right).</p>
</div>

In case you are required to switch off a certain part of the structure (residues or even certain atom groups) prior to the calculation. You can select those in the active atoms/residues section. We strongly encourage you to try the PatternQuery syntax, as this is the most flexible option. For example, to discard all the alanine residues, you just type in: Residues('ALA'). To discard the ammonium group of lysine residues capable of carrying protons, simply add: AtomNames('NZ').Inside(Residues('LYS')). If you want to combine both, just join them to: Or(Residues('ALA'), AtomNames('NZ').Inside(Residues('LYS'))). 

**4. There is no channel at all.**

The final option, if none of the above helped. There is always a possibility that there are no reasonably sized channels in the protein conformation you provided. Drop us an email: [mole@upol.cz](mailto:mole@upol.cz) so we can take a look at whether or not this is the case!


### Q: I cannot detect my transmembrane pore. Or the result is unlikely to be of biological relevance.

Give it a go in the **pore mode**. This is the most comfortable option for the majority of transmembrane molecular pores, as it requires almost no setup. After the calculation, check the position of the membrane. If the position is not of biological relevance, the pore will not be found, and it will likely be wrong. If the pore module fails, please let us know. There is always room for improvement.

In most of the transmembrane channel structures, the putative centerline can be seen by the naked eye. In this case, switch back to the **channels mode**, display the cavity from the upper right panel, and select pore end points using the Ctrl + left click option. Lastly, identify them as channel end points in the menu. Do not forget to change the parameters of _ProbeRadius_ and _InteriorThreshold_, as those are different in **Pore** and **Channels mode**.


### Q: My channel is visibly present, and MOLEonline cannot detect it. Why?

If the channel is large enough to be visible to the naked eye, it can be larger, usually shown as a part of the surface. Consequently, it is necessary to enlarge the Probe radius to cover such a structure.


### Q: My channel probably has too small radius to be detected or not?

When the channel is too narrow in a certain part, it sometimes helps to lower the _InteriorThreshold_ parameter.


# Physicochemical Properties

### Q: It is unclear whether reporting the averages of some channel properties will be that useful?

MOLEonline enables analysis of some basic physicochemical properties - hydropathy, hydrophobicity, polarity, lipophilicity, solubility and mutability, lipophilicity (logP and logD), water solubility (logS-like scale of channel-lining residues). We believe that this is a step forward in channel analysis. Still, we are certain that it will take some time to optimize the analysis of these features and to fully understand their biological relevance. Considering all the pros and cons, we decided to keep this functionality in the current version to enable “experiments” with this feature for a broad scientific community.


### Q: Regarding relative mutability. Isn't any residue mutatable?

Every amino acid can be mutated; however, some amino acids can be mutated more safely with respect to a protein's structure/stability/folding. The relative mutability index reflects this feature, e.g. PRO and TRP residues are typically structurally important, and their mutations often lead to unstable proteins or proteins with alternated structures. The relative mutability index which we employ is based on the analysis of the protein sequences (similar to well-known BLOSUM and PAM matrices used in sequence alignments), and it was taken from ([Jones1992](http://bioinformatics.oxfordjournals.org/content/8/3/275.short)). 
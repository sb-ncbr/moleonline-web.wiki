# Bug reporting

If you encounter an error or have an idea for an improvement, please send us an email: [mole@upol.cz](mailto:mole@upol.cz) or open a [GitHub issue](https://github.com/sb-ncbr/moleonline-web/issues). Thank you!

# Limitations

Despite improvements in the latest version, MOLEonline has certain inherent limitations. Calculations are performed by an API server that processes tasks sequentially, meaning users may experience longer wait times under high load. For a single computation, proteins with up to 60,000 residues are manageable. The 3D visualisation runs in the client’s browser, so channel colouring may take longer on older hardware. Pore calculations using the Memembed software for membrane orientation prediction are not deterministic, potentially yielding slightly different results across multiple runs. Finally, MOLEonline cannot generate mmCIF data if the input is in the deprecated PDB format.


# Browser compatibility

| OS      | Version      | Chrome | Firefox | Edge | Safari |
|---------|--------------|--------|---------|------|--------|
| Linux   | Fedora 42    |   ✓    |    ✓   |  N/A |   N/A  |
| Windows | Windows 11   |   ✓    |    ✓   |  ✓   |   N/A  |
| MacOS   | Big Sur 11.6 |        |         |  X   |        |



# References

[Cid1992]  (Cid, H., Bunster, M., Canales, M. and Gazitúa, F. (1992) Hydrophobicity and structural classes in proteins. Protein Eng. Des. Sel., 5, 373–375. https://doi.org/10.1093/protein/5.5.373

[Jones1992] Jones, D.T., Taylor, W.R. and Thornton, J.M. (1992) The Rapid Generation of Mutation Data Matrices from Protein Sequences. Bioinformatics, 8, 275–282. https://doi.org/10.1093/bioinformatics/8.3.275

[Kyte1982] (Kyte, J. and Doolittle, R.F. (1982) A Simple Method for Displaying the Hydropathic Character of a Protein. J. Mol. Biol., 157, 105–132. https://doi.org/10.1016/0022-2836(82)90515-0

[Lomize2006]Lomize, M.A., Lomize, A.L., Pogozheva, I.D. and Mosberg, H.I. (2006) OPM: Orientations of Proteins in Membranes Database. Bioinformatics, 22, 623–625. https://doi.org/10.1093/bioinformatics/btk023

[Nugent2013] Nugent, T. and Jones, D.T. (2013), Membrane protein orientation and refinement using a knowledge-based statistical potential. BMC Bioinformatics, 14, 276.  https://doi.org/10.1186/1471-2105-14-276

[Zimmerman1968] Zimmerman, J.M., Eliezer, N. and Simha, R. (1968) The Characterization of Amino Acid Sequences in Proteins by Statistical Methods. J. Theor. Biol., 21, 170–201.  https://doi.org/10.1016/0022-5193(68)90069-6

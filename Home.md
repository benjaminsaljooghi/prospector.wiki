# Data



```
https://www.ebi.ac.uk/genomes/phage.html
```




# Dev

### HPC

```
http://eresearch-info.qut.edu.au/Guides/HPC/Connecting/

/work/cripsr_bio
```


### NCBI toolkit

NCBI = ncbi_cxx--22_0_0

Configure toolkit to build only what is required for BLAST project.
```
NCBI/configure --with-projects=NCBI/scripts/projects/blast/project.lst
```

Compile toolkit for configured project.
```
cd NCBI/GCC700-DebugMT64/build && make all_p
```

Get source code for BLAST app
```
mkdir foo
NCBI/scripts/common/new_project.sh foo app/blast NCBI/GCC700-DebugMT64/build/
```

```
cd foo
# At this point you need to configure the makefiles so that they point to to the built NCBI toolkit.
```

Compile your BLAST app.
```
make -f Makefile.foo_app
./foo -help
```

# Tools

- French CRISPR database and analysis tools which may be a good start. The URL is - https://crisprcas.i2bc.paris-saclay.fr
- CRISPR finder and CRISPR Viewer can be downloaded for use offline from the same site - https://crisprcas.i2bc.paris-saclay.fr/Home/Download.

# Literature

### Dimitri

- Science paper from Jennifer Doudna’s group on the miniature Cas14: http://doi.org/10.1126/science.aav4294. The method described in the supplementary materials could be useful. 
- CasX: https://www.nature.com/articles/s41586-019-0908-x
- Paper discussing CasX identification: (you will see that, unsurprisingly, the methods are similar to the Science above, which is more recent): https://www.nature.com/articles/nature21059
- New paper: https://www.nature.com/articles/s42003-018-0184-6
- Discovery of SaCas9: https://www.nature.com/articles/nature14299
- CRISPR family overview: https://royalsocietypublishing.org/doi/10.1098/rstb.2018.0087
- CRISPR Disco - https://www.liebertpub.com/doi/10.1089/crispr.2017.0022
- Structure and variation of CRISPR and CRISPR-flanking regions in deleted-direct repeat region Mycobacterium tuberculosis complex strains - https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-3560-6
- Bacterial CRISPR Regions: General Features and their Potential for Epidemiological Molecular Typing Studies - https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5925864/
- https://science.sciencemag.org/content/362/6411/236

### Jake

- See G Drive for PhD PPT
- Classic Doudna paper: http://science.sciencemag.org/content/337/6096/816
- Jansen, R., van Embden, J. D. A., Gaastra, W., & Schouls, L. M. (2002). Identification of a Novel Family of Sequence Repeats among Prokaryotes. OMICS: A Journal of Integrative Biology, 6(1), 23–33. https://doi.org/10.1089/15362310252780816
- Mojica, F. J. M., Díez-Villaseñor, C., Soria, E., & Juez, G. (2000). Biological significance of a family of regularly spaced repeats in the genomes of Archaea, Bacteria and mitochondria. Molecular Microbiology, 36(1), 244–246. https://doi.org/10.1046/j.1365-2958.2000.01838.x
- Kunin, V., Sorek, R., & Hugenholtz, P. (2007). Evolutionary conservation of sequence and secondary structures in CRISPR repeats. Genome Biology, 8(4). https://doi.org/10.1186/gb-2007-8-4-r61
- Godde, J. S., & Bickerton, A. (2006). The repetitive DNA elements called CRISPRs and their associated genes: Evidence of horizontal transfer among prokaryotes. Journal of Molecular Evolution, 62(6), 718–729. https://doi.org/10.1007/s00239-005-0223-z (edited) 
- https://en.wikipedia.org/wiki/Dyad_symmetry
- https://academic.oup.com/nar/article/35/suppl_2/W52/2923246

# HPC

```
Hi Benjamin,

I have added you to the HPC cluster group, which will enable to to login. Instructions for connecting are here:

http://eresearch-info.qut.edu.au/Guides/HPC/Connecting/

Please note that this url only works if you are logged into QUT and on their network. When accessing remotely please first establish a VPN connection via sas.qut.edu.au.

Desmond Schmidt
Senior Research Support Specialist
eResearch Office, Research and Commercialisation
Queensland University of Technology (QUT)
```
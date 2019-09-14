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
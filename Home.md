# Reference list backup

```
loaded 131 profiles
loaded: TIGR02582
loaded: TIGR02564
loaded: TIGR03638
loaded: TIGR02563
loaded: TIGR03489
loaded: COG2254
loaded: TIGR02562
loaded: TIGR01866
loaded: TIGR02592
loaded: COG1343
loaded: TIGR04106
loaded: TIGR01870
loaded: COG3337
loaded: COG4006
loaded: TIGR03157
loaded: TIGR01875
loaded: COG3649
loaded: PF09344
loaded: COG1567
loaded: TIGR02710
loaded: TIGR03174
loaded: TIGR01876
loaded: TIGR01903
loaded: TIGR02807
loaded: TIGR01895
loaded: TIGR02581
loaded: TIGR02583
loaded: PF09827
loaded: PF09614
loaded: COG1518
loaded: TIGR03637
loaded: TIGR01896
loaded: COG1517
loaded: TIGR01898
loaded: TIGR01596
loaded: COG1332
loaded: TIGR02548
loaded: COG1353
loaded: TIGR01897
loaded: TIGR03642
loaded: TIGR03485
loaded: TIGR02672
loaded: TIGR04329
loaded: TIGR01894
loaded: TIGR03115
loaded: TIGR01914
loaded: TIGR02566
loaded: TIGR01899
loaded: TIGR04113
loaded: TIGR02591
loaded: TIGR02585
loaded: TIGR01888
loaded: TIGR02670
loaded: TIGR03159
loaded: TIGR02674
loaded: COG3513
loaded: TIGR02579
loaded: TIGR01863
loaded: PF09704
loaded: TIGR02580
loaded: COG1857
loaded: TIGR01881
loaded: PF09707
loaded: TIGR03640
loaded: TIGR03985
loaded: COG4343
loaded: COG1468
loaded: TIGR03487
loaded: PF09611
loaded: TIGR01868
loaded: COG1769
loaded: TIGR03117
loaded: COG1203
loaded: PF09618
loaded: TIGR01595
loaded: TIGR02221
loaded: TIGR02165
loaded: TIGR02577
loaded: PF09485
loaded: COG1367
loaded: TIGR01587
loaded: TIGR02565
loaded: TIGR04328
loaded: TIGR03641
loaded: TIGR04330
loaded: TIGR03984
loaded: COG1688
loaded: TIGR02584
loaded: TIGR02620
loaded: TIGR02590
loaded: TIGR02578
loaded: TIGR02586
loaded: TIGR03158
loaded: TIGR01907
loaded: TIGR00372
loaded: COG1337
loaded: TIGR03114
loaded: TIGR03031
loaded: TIGR03486
loaded: TIGR01873
loaded: TIGR03986
loaded: TIGR02619
loaded: TIGR04093
loaded: TIGR02549
loaded: COG1336
loaded: TIGR00287
loaded: TIGR01877
loaded: PF09615
loaded: TIGR02621
loaded: TIGR03983
loaded: COG1604
loaded: TIGR01878
loaded: TIGR02556
loaded: TIGR02593
loaded: COG1421
loaded: TIGR03876
loaded: TIGR02570
loaded: COG5551
loaded: TIGR01573
loaded: TIGR01869
loaded: TIGR02547
loaded: TIGR03116
loaded: TIGR03639
loaded: TIGR02682
loaded: TIGR03488
loaded: TIGR01874
loaded: TIGR01908
loaded: TIGR01865
loaded: COG1583
loaded: TIGR01884
loaded: TIGR02589
```

# Data

    https://www.ebi.ac.uk/genomes/phage.html

# NCBI toolkit

[book](https://ncbi.github.io/cxx-toolkit/)

NCBI = ncbi_cxx--22_0_0

Configure toolkit to build only what is required for BLAST project.

    scripts/projects/blast/project.lst

    ./configure --with-projects=scripts/projects/blast/project.lst

Compile toolkit for configured project.

    cd GCC700-DebugMT64/build && make all_p

Get source code for BLAST app

    mkdir foo
    NCBI/scripts/common/new_project.sh foo app/blast NCBI/GCC700-DebugMT64/build/
    cd foo

At this point you need to configure the makefiles so that they point to to the built NCBI toolkit.

Compile your BLAST app.

    make -f Makefile.foo_app
    ./foo -help

# HPC

    <http://eresearch-info.qut.edu.au/Guides/HPC/Connecting/>
    
    /work/cripsr_bio
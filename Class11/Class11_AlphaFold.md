# Class 11: AlphaFold Analysis
Tyler Takeshima TSN: 200166223

- [Background](#background)
- [1. HIV-PR Monomer](#1-hiv-pr-monomer)
  - [Residue conservation](#residue-conservation)
- [AF Scores (plDDT & PAE score
  plots)](#af-scores-plddt--pae-score-plots)
- [2. HIV-PR Dimer](#2-hiv-pr-dimer)
  - [RMSD](#rmsd)
  - [RMSF](#rmsf)
  - [Residue Conservation](#residue-conservation-1)
  - [AF scores (pLDDT & PAE score
    plots)](#af-scores-plddt--pae-score-plots-1)
- [3. My Find-A-Gene Sequence](#3-my-find-a-gene-sequence)
  - [Read file](#read-file)
  - [RMSD](#rmsd-1)
  - [RMSF](#rmsf-1)
  - [Conservation](#conservation)
  - [AF_Scores](#af_scores)

## Background

We ran 3 AlphaFold2 predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My find-a-gene protein sequence

Here we analyze the resulting modles and make some diagnostic plots that
inform on model reliability

## 1. HIV-PR Monomer

``` r
list.files(path = "HIV_monomer_94b5b",
           full.names = F,
           pattern = ".pdb")
```

    [1] "HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
pdb_files <- list.files(path = "HIV_monomer_94b5b",
                        full.names = T,
                        pattern = ".pdb")
```

``` r
library(bio3d)
```

    Warning: package 'bio3d' was built under R version 4.6.1

``` r
pdbs <- pdbaln(pdb_files, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

Calculate the RMSD of all models to each other

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.238

``` r
library(pheatmap)
```

    Warning: package 'pheatmap' was built under R version 4.6.1

``` r
colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-5-1.png)

Calculate RMSF - how far apart each amino-acid is from

``` r
rf <- rmsf(pdbs$xyz)

plot.bio3d(rf)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIV_monomer_94b5b",
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "HIV_monomer_94b5b/HIV_monomer_94b5b.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, type = "h")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

## AF Scores (plDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ = "l", lwd = 2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
#plot(m1.pdb$atom$b[m1.pdb$calpha], typ = "h")
```

## 2. HIV-PR Dimer

``` r
list.files(path = "HIV_dimer_23119",
           full.names = F,
           pattern = ".pdb")
```

    [1] "HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
pdb_files2 <- list.files(path = "HIV_dimer_23119",
                        full.names = T,
                        pattern = ".pdb")
```

``` r
library(bio3d)

pdbs2 <- pdbaln(pdb_files2, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
pdbs2
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files2, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

``` r
rd2 <- rmsd(pdbs2, fit=T)
```

    Warning in rmsd(pdbs2, fit = T): No indices provided, using the 198 non NA positions

``` r
range(rd2)
```

    [1]  0.000 14.423

``` r
library(pheatmap)

colnames(rd2) <- paste0("m",1:5)
rownames(rd2) <- paste0("m",1:5)
pheatmap(rd2)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-17-1.png)

### RMSF

``` r
rf2 <- rmsf(pdbs2$xyz)

plot.bio3d(rf2)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-18-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file2 <- list.files(path="HIV_dimer_23119",
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file2
```

    [1] "HIV_dimer_23119/HIV_dimer_23119.a3m"

``` r
aln2 <- read.fasta(aln_file2[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim2 <- conserv(aln2)
```

Plot this conservation result

``` r
plot(sim2, type = "h")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-21-1.png)

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs2$b[1,], typ = "l", lwd = 2)
points(pdbs2$b[2,], typ="l", col="red")
points(pdbs2$b[3,], typ="l", col="blue")
points(pdbs2$b[4,], typ="l", col="darkgreen")
points(pdbs2$b[5,], typ="l", col="orange")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
#plot(m1.pdb$atom$b[m1.pdb$calpha], typ = "h")
```

## 3. My Find-A-Gene Sequence

### Read file

``` r
list.files(path = "Gene_Project_50ab9_0",
           full.names = F,
           pattern = ".pdb")
```

    [1] "Gene_Project_50ab9_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "Gene_Project_50ab9_0_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb"
    [3] "Gene_Project_50ab9_0_unrelaxed_rank_003_alphafold2_ptm_model_5_seed_000.pdb"
    [4] "Gene_Project_50ab9_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "Gene_Project_50ab9_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files3 <- list.files(path = "Gene_Project_50ab9_0",
                        full.names = T,
                        pattern = ".pdb")
```

``` r
library(bio3d)

pdbs3 <- pdbaln(pdb_files3, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb
    Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_003_alphafold2_ptm_model_5_seed_000.pdb
    Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 3   name: Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_003_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 4   name: Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: Gene_Project_50ab9_0/Gene_Project_50ab9_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs3
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]Gene_Proje   MESTERSQYVCTLGPELIKKAEQELNEKPQWRERDIQALRDMVLKHQGLN
    [Truncated_Name:2]Gene_Proje   MESTERSQYVCTLGPELIKKAEQELNEKPQWRERDIQALRDMVLKHQGLN
    [Truncated_Name:3]Gene_Proje   MESTERSQYVCTLGPELIKKAEQELNEKPQWRERDIQALRDMVLKHQGLN
    [Truncated_Name:4]Gene_Proje   MESTERSQYVCTLGPELIKKAEQELNEKPQWRERDIQALRDMVLKHQGLN
    [Truncated_Name:5]Gene_Proje   MESTERSQYVCTLGPELIKKAEQELNEKPQWRERDIQALRDMVLKHQGLN
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]Gene_Proje   ARTDDAFLLRFLRARKFDYDRAYNLLLNFYKMKAENRELFVHLKPSTVRH
    [Truncated_Name:2]Gene_Proje   ARTDDAFLLRFLRARKFDYDRAYNLLLNFYKMKAENRELFVHLKPSTVRH
    [Truncated_Name:3]Gene_Proje   ARTDDAFLLRFLRARKFDYDRAYNLLLNFYKMKAENRELFVHLKPSTVRH
    [Truncated_Name:4]Gene_Proje   ARTDDAFLLRFLRARKFDYDRAYNLLLNFYKMKAENRELFVHLKPSTVRH
    [Truncated_Name:5]Gene_Proje   ARTDDAFLLRFLRARKFDYDRAYNLLLNFYKMKAENRELFVHLKPSTVRH
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]Gene_Proje   VLDSDVISPLENRDREGRRIILIKPGKLHPDEFPLFDNYKTWFVILSKLI
    [Truncated_Name:2]Gene_Proje   VLDSDVISPLENRDREGRRIILIKPGKLHPDEFPLFDNYKTWFVILSKLI
    [Truncated_Name:3]Gene_Proje   VLDSDVISPLENRDREGRRIILIKPGKLHPDEFPLFDNYKTWFVILSKLI
    [Truncated_Name:4]Gene_Proje   VLDSDVISPLENRDREGRRIILIKPGKLHPDEFPLFDNYKTWFVILSKLI
    [Truncated_Name:5]Gene_Proje   VLDSDVISPLENRDREGRRIILIKPGKLHPDEFPLFDNYKTWFVILSKLI
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .         200 
    [Truncated_Name:1]Gene_Proje   EDEETQVNGIIAIIDMKDFGWAQAKAMSPFYAKKLNSLIQECFPLRIKGI
    [Truncated_Name:2]Gene_Proje   EDEETQVNGIIAIIDMKDFGWAQAKAMSPFYAKKLNSLIQECFPLRIKGI
    [Truncated_Name:3]Gene_Proje   EDEETQVNGIIAIIDMKDFGWAQAKAMSPFYAKKLNSLIQECFPLRIKGI
    [Truncated_Name:4]Gene_Proje   EDEETQVNGIIAIIDMKDFGWAQAKAMSPFYAKKLNSLIQECFPLRIKGI
    [Truncated_Name:5]Gene_Proje   EDEETQVNGIIAIIDMKDFGWAQAKAMSPFYAKKLNSLIQECFPLRIKGI
                                   ************************************************** 
                                 151        .         .         .         .         200 

                                 201        .         .         .         .  243 
    [Truncated_Name:1]Gene_Proje   HYINEPSMFDLVFSIMRPFLKKIVKRLHFHGQNVKALHEFVSP
    [Truncated_Name:2]Gene_Proje   HYINEPSMFDLVFSIMRPFLKKIVKRLHFHGQNVKALHEFVSP
    [Truncated_Name:3]Gene_Proje   HYINEPSMFDLVFSIMRPFLKKIVKRLHFHGQNVKALHEFVSP
    [Truncated_Name:4]Gene_Proje   HYINEPSMFDLVFSIMRPFLKKIVKRLHFHGQNVKALHEFVSP
    [Truncated_Name:5]Gene_Proje   HYINEPSMFDLVFSIMRPFLKKIVKRLHFHGQNVKALHEFVSP
                                   ******************************************* 
                                 201        .         .         .         .  243 

    Call:
      pdbaln(files = pdb_files3, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 243 position columns (243 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

``` r
rd3 <- rmsd(pdbs3, fit=T)
```

    Warning in rmsd(pdbs3, fit = T): No indices provided, using the 243 non NA positions

``` r
range(rd3)
```

    [1] 0.000 0.655

``` r
library(pheatmap)

colnames(rd3) <- paste0("m",1:5)
rownames(rd3) <- paste0("m",1:5)
pheatmap(rd3)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-27-1.png)

### RMSF

``` r
rf3 <- rmsf(pdbs3$xyz)

plot.bio3d(rf3)
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-28-1.png)

### Conservation

Read the AF MSA

``` r
aln_file3 <- list.files(path="Gene_Project_50ab9_0",
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file3
```

    [1] "Gene_Project_50ab9_0/Gene_Project_50ab9_0.a3m"

``` r
aln3 <- read.fasta(aln_file3[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim3 <- conserv(aln3)
```

Plot this conservation result

``` r
plot(sim3, type = "h")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
con3 <- consensus(aln3, cutoff = 0.9)
con3$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [217] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [235] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [253] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [271] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [289] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [307] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [325] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [343] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [361] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"

### AF_Scores

``` r
plotb3(pdbs3$b[1,], typ = "l", lwd = 2)
points(pdbs3$b[2,], typ="l", col="red")
points(pdbs3$b[3,], typ="l", col="blue")
points(pdbs3$b[4,], typ="l", col="darkgreen")
points(pdbs3$b[5,], typ="l", col="orange")
```

![](Class11_AlphaFold_files/figure-commonmark/unnamed-chunk-33-1.png)

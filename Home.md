In this project you will compare the genome assemblies of two closely-related species of the genus _Primula_ (_Primula veris_ and _Primula edelbergii_), and 1) identify similarities and differences in the distribution of several genomic features, and search for evidence of a whole-genome duplication.

# Genome assembly evaluation (Quast)
Files required:
* `pveris_genome`: FASTA file of the _Primula veris_ genome assembly
* `pedelbergii_genome`: FASTA file of the _Primula edelbergii_ genome assembly 

As a first step, you should obtain basic statistics on the genome assemblies you are going to compare. Do this by running Quast, in the same way you did in [LAB3](https://training.galaxyproject.org/training-material/topics/assembly/tutorials/assembly-quality-control/tutorial.html#evaluation-of-assembly-contiguity-and-correctness-with-quast).

Questions:
* What are the basic statistics of the two assemblies (genome size, N50, L50, etc. - select the most significant to you)?
* Knowing that _P. veris_ has a basal chromosome number of 11, while _Primula edelbergii_ has 9 chromosomes, can we define any/both these two assemblies as "chromosome-scale"?

# Circle plots (Circos)
A widely-used way of summarizing different features o a genome is circle plot (for a general tutorial see [this link](https://training.galaxyproject.org/training-material/topics/visualisation/tutorials/circos/tutorial.html) - your job today will be similar to the "Cancer Genomics" example). Here you will generate a circle plot for _Primula veris_, one for _Primula edelbergii_, and one representing the syntenyc blocks identified between _Primula veris_, one for _Primula edelbergii_.

## Circle plot of _P. veris_
Files required:
* `pveris_karyotype.tsv`: set of chromosomes to represent
* `pve_ltr.500000.perc.txt`: % of bp represented by LTR retrotransposons in 500-kbp windows across the genome
* `pve_geneDensity.500000.perc.txt`: % of bp represented by genes in 500-kbp windows across the genome
* `pve_te.500000.perc.txt`: % of bp represented by repeats in 500-kbp windows across the genome
* `pve_tandem.500000.perc.txt`: % of bp represented by tandem repeats in 500-kbp windows across the genome
* `pve_gc.500000.txt`: % of bp represented by cytosines or guanines in 500-kbp windows across the genome
* `pve_circos_sv.tsv`: table indicating all connections between _P. veris_ paralogs

### Ideogram
1. On "Tools" (top-left of the page) search for  "circos" and select "**Circos** visualizes data in a circular layout" and run it with the following parameters:
* In "Versions" (logo with three boxes on the top bar): Switch to `0.69.8+galaxy12`
* In “Karyotype”:
  * “Reference Genome Source”: `Custom Karyotype`
    * “Karyotype Configuration”: `pveris_karyotype.tsv`
* In “Ideogram”:
    * “Spacing Spacing Between Ideograms (in chromosome units)”: `5`
    * “Thickness”: `45`
2. Rename the output `P. veris plot ideogram`

#### Note on the karyotype file
Chromosome definitions are formatted as follows: `chr - ID LABEL START END COLOR`. In `pveris_karyotype.tsv` the last column specifies a different colour for each chromosome - if you want, you can edit the last column of this file, for instance by specifying the same color for all chromosomes. To do so, you can download `pveris_karyotype.tsv`, edit it with a text editor or Excel, save it and upload it.

### Add a heatmap track

1. Click Re-run on `P. veris plot ideogram`
2. Add a new track to the image
* In “2D Data Tracks”:
  * “Insert 2D Data Plot”
    * “Outside Radius”: 0.99
    * “Inside Radius”: 0.9
    * “Plot Type”: Heatmap
      * “Heatmap Data Source”: select the track you want to visualize
      * In “Plot Format Specific Options”:
        * "Fill Color": select the color you prefer, but best results are obtained with `Sequential` colors
        * "Stroke Thickness": `0`
        * "Scale Log Base": changing this value will increase/decrease the dynamic range of small/large values
3. Rename the output `P. veris plot ideo + heat`
4. Examine the resulting plot

### Add a histogram track

1. Click Re-run on `P. veris plot ideogram`
2. Add a new track to the image
* In “2D Data Tracks”:
  * “Insert 2D Data Plot”
    * “Outside Radius”: 0.89
    * “Inside Radius”: 0.8
    * “Plot Type”: Histogram
      * “Histogram Data Source”: select the track you want to visualize
      * In “Plot Format Specific Options”:
        * "Stroke Thickness": `0`
3. Rename the output `P. veris plot ideo + heat + histo`
4. Examine the resulting plot

### Add a link track connecting syntenic blocks

1. Click Re-run on the previous Circos tool run (for example `P. veris plot ideo + heat + histo`)
2. Add a new Link Track for the synteny data
* In “Link Tracks”:
  * In “Link Data”:
    * “Insert Link Data”
      * “Inside Radius”: 0.79
      * “Link Data Source”: `pve_circos_sv.tsv`
      * "Link Color Transparency": `0.5`
      * "Thickness": `5`
3. Rename the output `P. veris plot ideo + heat + histo + syn`
4. Examine the resulting plot

## Circle plot of _P. edelbergii_
Files required:
* `pedelbergii_karyotype.tsv`: set of chromosomes to represent
* `ped_ltr.500000.perc.txt`: % of bp represented by LTR retrotransposons in 500-kbp windows across the genome
* `ped_geneDensity.500000.perc.txt`: % of bp represented by genes in 500-kbp windows across the genome
* `ped_te.500000.perc.txt`: % of bp represented by repeats in 500-kbp windows across the genome
* `ped_tandem.500000.perc.txt`: % of bp represented by tandem repeats in 500-kbp windows across the genome
* `ped_gc.500000.txt`: % of bp represented by cytosines or guanines in 500-kbp windows across the genome
* `ped_circos_sv.tsv`: table indicating all connections between _P. edelbergii_ paralogs

Do the same you did for _P. veris_ also for _P. edelbergii_. Make sure that in the two resulting plots you are representing the same tracks, in the same order and with the same parameters (Radius Size, Scale Log Base, etc).

## Notes on circle plots
* In the representation of syntenic regions, you can also use two different colors for interchromosomal and intrachromosomal connections (see [tutorial](https://training.galaxyproject.org/training-material/topics/visualisation/tutorials/circos/tutorial.html#example-cancer-genomics)).
* Of the tracks you have, select those you think are worth representing - you don't have to include them all. For instance select only the most interesting among repeats, tandem repeats, and LTRs.
* In this tutorial I showed you how to represent histograms and heatmaps, but there are 9 plot types available on Circos. If you have time, try other plot types too.

## Questions on _P. veris_ and _P. edelbergii_ circle plots
* Do you see a pattern in the distribution of the various genomic features?
* Do you detect any difference between the two species in the distribution of the various genomic features?
* It has been proposed that a whole-genome duplication occurred in the Primulaceae family (https://doi.org/10.1002/ajb2.1469). Do you think that the synteny plots you generated for the two species confirm this hypothesis or not?

## Circle plot of _P. veris_ vs _P. edelbergii_
Files required:
* `pve_ped_karyotype.tsv`: set of chromosomes to represent
* `pve_ped_circos_sv_simple.tsv`: table indicating all connections between _P. veris_ and _P. edelbergii_ orthologs

In this plot, you will just represent the links connecting syntenic blocks between the two species.

### Ideogram
1. On "Tools" (top-left of the page) search for  "circos" and select "**Circos** visualizes data in a circular layout" and run it with the following parameters:
* In "Versions" (logo with three boxes on the top bar): `Switch to 0.69.8+galaxy12`
* In “Karyotype”:
  * “Reference Genome Source”: `Custom Karyotype`
    * “Karyotype Configuration”: `pve_ped_karyotype.tsv`
* In “Ideogram”:
    * “Spacing Spacing Between Ideograms (in chromosome units)”: `5`
    * “Thickness”: `45`
2. Rename the output `Pve-Ped plot ideogram`

### Add link track connecting syntenic blocks

1. Click Re-run on the previous Circos tool run (for example `P. veris plot ideo + heat + histo`)
2. Add a new Link Track for the synteny data
* In “Link Tracks”:
  * In “Link Data”:
    * “Insert Link Data”
      * “Inside Radius”: `0.9`
      * “Link Data Source”: `pve_ped_circos_sv_simple.tsv`
      * "Link Color Transparency": `0.5`
      * "Thickness": `5`
3. Rename the output `Pve-Ped plot ideo + syn`
4. Examine the resulting plot

Question:
* We know that _P. edelbergii_ has 2 chromosomes less than _P. veris_; is this due to two chromosome fusions or do the two genomes show more diffused rearrangements.
* Can you detect which chromosome(s) of one species correspond to which chromosome(s) of the other species?

# Whole genome alignment (Chromeister)
Generate a dot-plot from the alignemnt of the two genomes using Chromeister.

Files required:
* `pveris_genome`: FASTA file of the _Primula veris_ genome assembly
* `pedelbergii_genome`: FASTA file of the _Primula edelbergii_ genome assembly

1. On "Tools" (top-left of the page) search for  "chromeister" and select "**Chromeister**
ultra-fast pairwise genome comparisons" and run it with the following parameters:
* In "Tool Parameters":
  * "Query sequence": `pveris_genome`
  * "Reference sequence": `pedelbergii_genome`
  * "Output dotplot size" 2000
2. Examine the resulting plot title `Comparison dotplot`

Question: can you identify which chromosome(s) of one species correspond to which chromosome(s) of the other species?

# Whole-genome duplication (R)
As said before, it has been proposed that a whole-genome duplication occurred in the Primulaceae family (https://doi.org/10.1002/ajb2.1469). Here we ask ourselves:
* Can we detect a WGD in _P. veris_?
* Can we detect a WGD in _P. edelbergii_?
* If we can detect a WGD in both species, does it precede the split between the two species or not?

To answer these questions, we plot the distribution of synonymous substitutions per synonimous site (Ks; see lecture on Comparative Genomics) calculated between paralogous gene pairs in the two species searately, and calculated between orthologous gene pairs of the two species. This analysis will be performed in Rstudio.


As a first step, download from Galaxy the file `all_ks2.tsv`. Then open Rstudio and, as first step, set up the directory where you have stored the file you have just downloaded by clicking 'Session > Set Working Directory > Choose Directory ...'. Alternatively, you can use the following command:
```R
setwd('~/where/ever/directory/your/data/is/')
```
I suggest you create an Rscript (Ctrl+Shift+N) so that you keep track of everything that you are doing today.

Load the `ggplot2` library that we will need to plot our results:
```R
library(ggplot2)
```
Read the table containing the Ks values for _P. veris_ vs _P. veris_, _P. edelbergii_ vs _P. edelbergii_, and _P. veris_ vs _P. edelbergii_, and store it in a variable called `all_ks`:
```R
all_ks  <- read.delim("all_ks2.tsv", header = FALSE)
```
You can check what the table looks like by typing one of the two following commands:
```R
head(all_ks)
View(all_ks)
```
As you can see, the table consists of two columns:
* column 1: Ks value
* column 2: comparison from which the Ks value was obtained (`pve_pve`=_P. veris_ vs _P. veris_, `ped_ped`=_P. edelbergii_ vs _P. edelbergii_, or `pve_ped`=_P. veris_ vs _P. edelbergii_)
To make the table more user-friendly, change the column names:
```R
colnames(all_ks) <- c("ks", "comparison")
```
Now we can plot the three Ks distributions with a single command (we make a so-called "density plot", but we could also do a histogram):
```R
ggplot(all_ks, aes(x=ks, color=comparison)) +
  geom_density()
```
As you can see, the plot is quite ugly as it is, because we have some Ks value >100 that make the x-axis to extend too much. We can limit the x-axis between 0 and 3:
```R
ggplot(all_ks, aes(x=ks, color=comparison)) +
  geom_density() +
  xlim(0,3)
```
Now the plot is quite clear, and we can already answer our questions. One nice addition would be to add a vertical line per each peak. This can be done with:
```R
geom_vline(xintercept = 1, linetype="dotdash") +
```
Try different values of `xintercept` until you identify at which Ks value each peak is centered.

If you have time, you can make the plot nicer by changing [title and axes labels](http://www.sthda.com/english/wiki/ggplot2-title-main-axis-and-legend-titles), [theme and back ground color](http://www.sthda.com/english/wiki/ggplot2-themes-and-background-colors-the-3-elements), colors (I'd recommend to chose three colors and use `scale_fill_manual()`), etc.
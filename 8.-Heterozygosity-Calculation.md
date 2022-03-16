
> Based on **Dataset VI** and using [ANGSD--v0.931](http://www.popgen.dk/angsd/index.php/ANGSD), we calculate the percentage of heterozygous genotypes of each sample.

##### Generates a `.bed` file based on the `.mafs` file:

```
zcat /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article--AllSamples_NoKbraNoKgra_SITES.mafs.gz | cut -f1,2 | tail -n +2 | awk '{print $1"\t"$2-1"\t"$2}' | bedtools merge -i - > /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.bed
```

##### Creates a position file based on this new `.bed`:

```
awk '{print $1"\t"($2+1)"\t"$3}' /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.bed > /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.pos
```

##### Indexs the `.pos` file created above:

```
/home/waldirmbf/Software/angsd/angsd sites index /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.pos
```

##### Gets files:

```
parallel --plus --dryrun /home/waldirmbf/Software/angsd/angsd -i {} -ref /home/waldirmbf/ES-Article_REFGenome/GCA_007896545.1_ASM789654v1_genomic.Edited.fasta -anc /home/waldirmbf/ES-Article_REFGenome/GCA_007896545.1_ASM789654v1_genomic.Edited.fasta -sites /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.pos -GL 1 -doSaf 1 -fold 1 -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 30 -minQ 20 -out /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/{/...} :::: /scratch/waldirmbf/ES-Article_Lists/ES-Article--AllSamples_NoKbraNoKgra_SITES.BAMlist
```

##### Gets fractions:

```
parallel --plus "/home/waldirmbf/Software/angsd/misc/realSFS {} > /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/{/..}.het" ::: /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/*.saf.idx
```

##### Calculates the percentage of heterozygous sites:

```
fgrep '.' *.het | tr ":" " " | awk '{print $1"\t"$3/($2+$3)*100}' | gawk '{print $1"\t"$2"\t"lol[1]}' | sort -k 1,1gr | awk '{split($0,a,"."); print a[1]"\t"$2"\t"$3'} > /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article_Het/ES-Article--AllSamples_NoKbraNoKgra_SITES.Heterozygosity.txt
```

##### These results were plotted using the Rscript below:

> PBGP--ToPlotProportionOfHeterozygousSites.R
***
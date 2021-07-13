> Based on [`Dataset II`](https://github.com/layka-pacheco/FeralPigeonGenomics/wiki/8.-Creation-of-Specific-Datasets#82-dataset-ii) and through the use of [ngsDist--v1.0.6](https://github.com/fgvieira/ngsDist), [FASTme--v2.1.5](http://www.atgc-montpellier.fr/fastme/) + [RAxML-NG--v0.5.1b](https://github.com/amkozlov/raxml-ng), we reconstruct the phylogenetic relationships.

##### Converts the `.haplo` file into a `.fasta` file:

```
zcat /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article--AllSamples_SITES.haplo.gz | cut -f 4- | tail -n +2 | perl /home/waldirmbf/Software/Scripts/tsv_merge.pl --transp --ofs '' - | awk 'NR==FNR{id=$1; sub(".*\\/","",id); sub("\\..*","",id); x[FNR]=id} NR!=FNR{ print ">"x[FNR]"\n"$1}' /scratch/waldirmbf/ES-Article_Lists/ES-Article--AllSamples_NoHybrids_SITES.labels - > /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_NoHybrids_SITES.fasta
```

##### Searches for an ML Phylogeny (10 Random & 10 Parsimony) using the `.fasta` files created above:

```
/home/waldirmbf/Software/RAxML-NG/raxml-ng --threads 10 --search --tree pars{100},rand{100} --model GTR+G --site-repeats on --log PROGRESS --msa /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES.fasta --prefix /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s
```

##### Bootstraps the BEST ML Phylogeny found above:

```
/home/waldirmbf/Software/RAxML-NG/raxml-ng --threads 10 --bootstrap --model GTR+G --bs-trees 100 --site-repeats on --log PROGRESS --msa /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES.fasta --tree /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s.raxml.bestTree --prefix /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s.BOOTs
```

##### Adds the bootstrap values to the generated ML phylogeny:

```
/home/waldirmbf/Software/RAxML-NG/raxml-ng --threads 2 --support --tree /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s.raxml.bestTree --bs-trees /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s.BOOTs.raxml.bootstraps --prefix /scratch/waldirmbf/ES-Article_Phylogenies/ES-Article_ML/ES-Article--AllSamples_SITES_100s.SUPPORTED
```
***
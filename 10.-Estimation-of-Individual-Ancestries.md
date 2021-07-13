> Based on [`Dataset III`](https://github.com/layka-pacheco/FeralPigeonGenomics/wiki/8.-Creation-of-Specific-Datasets#83-dataset-iii), we perform an _Analysis of Estimation of Individual Ancestries_.

##### Runs [ngsAdmix--v32](http://www.popgen.dk/software/index.php/NgsAdmix) on the `.beagle` file using the [`wrapper_ngsAdmix`](https://github.com/layka-pacheco/KryptolebiasGenomics/blob/main/KG--Pipeline/KG--Scripts/wrapper_ngsAdmix.sh):

```
export N_REP=100

for K in `seq -w 2 3`
do
    NGSADMIX_BIN=/home/waldirmbf/Software/ngsAdmix/NGSadmix/NGSadmix /home/waldirmbf/Software/Scripts/wrapper_ngsAdmix.sh -P 7 -likes /scratch/waldirmbf/ES-Article_ANGSDRuns/ES-Article--AllSamples_NoKbraNoKgra_WithWGSs_SNPs.beagle.gz -K $K -minMaf 0 -tol 1e-6 -tolLike50 1e-3 -maxiter 10000 -o /scratch/waldirmbf/ES-Article_ngsAdmix/ES-Article--AllSamples_NoKbraNoKgra_WithWGSs_SNPs.${K}

done
```

##### Creates `.annot` file:

```
cat /scratch/waldirmbf/ES-Article_Lists/ES-Article--AllSamples_NoKbraNoKgra_SITES.labels | awk '{split($0,a,"_"); print $1"\t"a[1]"_"a[3]}' > /scratch/waldirmbf/ES-Article_ngsAdmix/ES-Article--AllSamples_NoKbraNoKgra_WithWGSs_SNPs.annot
```
***
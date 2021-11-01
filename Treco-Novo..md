### Novo Treco:

```
zcat OnlyKherANDKsp.geno.gz | awk '$5 != "1"' | awk '$6 == $5 && $7 == $5 && $8 == $5 && $11 == $5' | awk '$9 == "1"' | awk '$10 == $9 && $12 == $9 && $13 == $9 && $14 == $9 && $15 == $9 && $16 == $9 && $17 == $9 && $18 == $9 && $19 == $9 && $20 == $9 && $21 == $9' | wc -l

zcat OnlyKherANDKsp.geno.gz | awk '$5 != "1"' | awk '$6 == $5 && $7 == $5 && $8 == $5 && $11 == $5' | awk '$9 != "1"' | awk '$10 == $9 && $12 == $9 && $13 == $9 && $14 == $9 && $15 == $9 && $16 == $9 && $17 == $9 && $18 == $9 && $19 == $9 && $20 == $9 && $21 == $9; END {print "Number of Lines: " NR}'



$6 == "1" && $7 == "1" && $8 == "1" && $11 == "1"' | less -S    



' | awk 'NR == 1 || $4 == "0/0" || $4 == "1/1"' | cut -f 1-2,4- > ./allMerged_biSNPs_LG10_DP5_NoMissing.tsv
```

bcftools view ./allMerged_biSNPs.vcf.gz --regions LG10 | bcftools filter - -e 'FORMAT/DP<5' | bcftools view - -e 'QUAL<25' | bcftools view - -i 'F_MISSING=0' | bcftools query - -H -f "%CHROM\t%POS\t%FILTER\t[%GT\t]\n" | sed -r 's/\|/\//g' | sed -r 's/# //g; s/\[[0-9]+\]//g; s/:GT//g' |
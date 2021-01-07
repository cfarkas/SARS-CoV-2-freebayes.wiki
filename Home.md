## Welcome to the SARS-CoV-2-freebayes wiki!

This page contains analysis of GISAID genomes until November 30, 2020 (229116 FASTA sequences), available in GISAID database (https://www.gisaid.org/). GISAID encourages to be aware of metadata and acknowledgements to the submitter laboratories, but currently only accepts downloads of no more than 10000 sequences. For that, we stored these 229116 FASTA sequences including metadata/acknowledgements as chunks of <10000 fasta sequences here: https://usegalaxy.org/u/carlosfarkas/h/human-gisaid-sequences-jan-nov-2020. 
The merge is also included (all_seqs_human_GISAID_Nov_30_2020.fasta). 

## I) Two-Step Full pipeline
  Using the provided merge file and specifiying full path to covid19-refseq.fasta contained in SARS-CoV-2 repository (as dummy example: /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta), users can obtain a single worldwide VCF with calculated viral frequencies in two steps (3 and 4) after downloading this repository and the GISAID sequences as follows:

``` 
# (1) Clone Repository
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/SARS-CoV-2* ./SARS-CoV-2-freebayes/covid19-refseq.fasta*

# (2) Donwload and split GISAID genomes until November 30, 2020. We will split all the data in three pieces with pyfasta.  
wget -O all_seqs_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b523c5f87fbb2ad179/display?to_ext=fasta 
pyfasta split -n 3 all_seqs_human_GISAID_Nov_30_2020.fasta && gzip all_seqs_human_GISAID_Nov_30_2020.fasta && rm *.fasta.flat *.fasta.gdx

# (3) Processing fasta chunks using 10 threads. Provide full path to covid19-refseq.fasta 
ulimit -n 1000000 && ulimit -s 299999  # increase stack size and open file limit, see README_ulimit for details.
for fasta in *.fasta; do
./SARS-CoV-2-freebayes/SARS-CoV-2-processing-fasta.sh ${fasta} /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta 10
done

# (4) Merging variants. Copy VCF files in the processed folders and execute SARS-CoV-2-merge-variants.sh
mkdir all_variants
cp ./all_seqs_human_GISAID_Nov_30_2020.0/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.1/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.2/*vcf ./all_variants/
cd all_variants
ulimit -n 1000000 && ulimit -s 299999  # increase stack size and open file limit, see README_ulimit for details.
../SARS-CoV-2-freebayes/SARS-CoV-2-merge-variants.sh /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta
```
Merging 229116 genomes in a single VCF takes ~48 hrs using a single core. 

### Number of variants per genome

Calculate number of variants per genome. Inside all_variants folder, do:

```
ulimit -n 1000000 && ulimit -s 299999 
{
vcf= ls -1 EPI_*.vcf
for vcf in EPI_*.vcf; do grep -P 'NC_045512.2\t' ${vcf} -c
done
#
} | tee logfile_variants_GISAID_freebayes
#
grep "EPI_ISL_" logfile_variants_GISAID_freebayes > vcf_files
grep -v "EPI_ISL_" logfile_variants_GISAID_freebayes > variants_per_sample
paste vcf_files variants_per_sample > logfile_variants_GISAID
rm vcf_files variants_per_sample
sed -i 's/.fa.left.vcf//'g logfile_variants_GISAID
rm logfile_variants_GISAID_freebayes
```

logfile_variants_GISAID file contains the GISAID accession along with the number of detected variants.


## II) Collecting variants per geographical region (Nov 2020)
- By using freebayes we can call variants from GISAID SARS-CoV-2 FASTA genomes and merge these variants in a single VCF containing all sample names. The fasta collections from GISAID per geographical region are the following:
-  Asia_human_GISAID_Nov_30_2020.fasta
-  Africa_human_GISAID_Nov_30_2020.fasta
-  Europe_human_GISAID_Nov_30_2020.fasta
-  North_America_human_GISAID_Nov_30_2020.fasta
-  South_America_human_GISAID_Nov_30_2020.fasta
-  Oceania_human_GISAID_Nov_30_2020.fasta
-  all_seqs_human_GISAID_Nov_30_2020 (merge)

all these fasta files are available for download here: https://usegalaxy.org/u/carlosfarkas/h/human-gisaid-sequences-jan-nov-2020 and can be downloaded with wget as follows: 

```
wget -O Africa_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b583093f831b6fb6cf/display?to_ext=fasta
wget -O Asia_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b584447f682ea46272/display?to_ext=fasta
wget -O Europe_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b5f609b29fbc5861a5/display?to_ext=fasta
wget -O North_America_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b50ee3690388e9b6c4/display?to_ext=fasta
wget -O South_America_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b547c47e721101ca33/display?to_ext=fasta
wget -O Oceania_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b549c2603dc9322724/display?to_ext=fasta
```
From scratch, users can execute the pipeline including vcftools analysis on every geographical region as depicted here https://github.com/cfarkas/SARS-CoV-2-freebayes#iv-nucleotide-diversity-and-tajimas-d-test-calculation-per-geographical-region. Inside a folder called "diversity":

```
mkdir diversity
cd diversity
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/009/858/895/GCF_009858895.2_ASM985889v3/GCF_009858895.2_ASM985889v3_genomic.gff.gz
gunzip *
gffread GCF_009858895.2_ASM985889v3_genomic.gff -T -o SARS-CoV-2.gtf
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/SARS-CoV-2* ./SARS-CoV-2-freebayes/covid19-refseq.fasta*

### Full analysis, using 10 threads 

### Africa                                 
mkdir GISAID_Africa && cd GISAID_Africa
wget -O Africa_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b583093f831b6fb6cf/display?to_ext=fasta
ulimit -n 1000000 && ulimit -s 299999
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes.sh Africa_human_GISAID_Nov_30_2020.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 10
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out Africa.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out Africa.50      # 50 bp sliding window
cd ..

### Asia                                 
mkdir GISAID_Asia && cd GISAID_Asia
wget -O Asia_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b584447f682ea46272/display?to_ext=fasta
ulimit -n 1000000 && ulimit -s 299999
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes.sh Asia_human_GISAID_Nov_30_2020.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 10
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out Asia.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out Asia.50      # 50 bp sliding window
cd ..

### North_America                                
mkdir GISAID_North_America && cd GISAID_North_America  
wget -O North_America_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b50ee3690388e9b6c4/display?to_ext=fasta
ulimit -n 1000000 && ulimit -s 299999
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes.sh North_America_human_GISAID_Nov_30_2020.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 10
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out North_America.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out North_America.50      # 50 bp sliding window
cd ..

### South_America                                
mkdir GISAID_South_America && cd GISAID_South_America
wget -O South_America_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b547c47e721101ca33/display?to_ext=fasta
ulimit -n 1000000 && ulimit -s 299999
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes.sh South_America_human_GISAID_Nov_30_2020.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 10
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out South_America.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out South_America.50      # 50 bp sliding window
cd ..

### Oceania                               
mkdir GISAID_Oceania && cd GISAID_Oceania
wget -O Oceania_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b549c2603dc9322724/display?to_ext=fasta
ulimit -n 1000000 && ulimit -s 299999
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes.sh Oceania_human_GISAID_Nov_30_2020.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 10
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out Oceania.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out Oceania.50      # 50 bp sliding window
cd ..
```
### Europe case. 
Until November 30, 2020, 145884 samples from Europe were submitted to GISAID database. Due the large amount of samples, we will split these fasta sequences in two chunks and then, we will apply the two-step pipeline to process all variants. After this, we can calculate π and Tajima's D. Using the two-step pipeline, it is important to provide full path to covid19-refseq.fasta. From scracth, do:  
 
```                              
mkdir GISAID_Europe && cd GISAID_Europe
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/SARS-CoV-2* ./SARS-CoV-2-freebayes/covid19-refseq.fasta*
wget -O Europe_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b5f609b29fbc5861a5/display?to_ext=fasta
pyfasta split -n 2 Europe_human_GISAID_Nov_30_2020.fasta && gzip Europe_human_GISAID_Nov_30_2020.fasta && rm *.fasta.flat *.fasta.gdx

# two-step pipeline. Provide full path to covid19-refseq.fasta in SARS-CoV-2-freebayes repo folder. 
ulimit -n 1000000 && ulimit -s 299999
for fasta in *.fasta; do
./SARS-CoV-2-freebayes/SARS-CoV-2-processing-fasta.sh ${fasta} /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta 10
done
mkdir Europe_variants
cp ./Europe_human_GISAID_Nov_30_2020.0/*vcf ./Europe_variants/
cp ./Europe_human_GISAID_Nov_30_2020.1/*vcf ./Europe_variants/
cd Europe_variants
ulimit -n 1000000 && ulimit -s 299999  # increase stack size and open file limit, see README_ulimit for details.
../SARS-CoV-2-freebayes/SARS-CoV-2-merge-variants.sh /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta

# Nucleotide diversity
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out Europe.50  # 50 bp sliding window

# Tajima's D. This test will fail with >60000 samples. Short solution: donwsample individuals, retaining the same number of variants in the merge:
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --max-indv 10000 --haploid --out Europe.10000  # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --max-indv 20000 --haploid --out Europe.20000  # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --max-indv 30000 --haploid --out Europe.30000  # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --max-indv 40000 --haploid --out Europe.40000  # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --max-indv 50000 --haploid --out Europe.50000  # 50 bp sliding window
```

## III) π versus Tajima's D values per bin
50 bp bins containing π and Tajima's D values can be joined by bin for plotting purposes, as depicted here: https://doi.org/10.1016/j.tig.2006.06.005.  As example for π and Tajima's D values in every geographical region:
```  
# Africa
awk '{print $1"\t"$3"\t"$4"\t"$5}' Africa.50.windowed.pi > Africa.50.subset.windowed.pi
join -j 2 <(sort -k2 Africa.50.subset.windowed.pi) <(sort -k2 Africa.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > Africa.50.pi.D && rm joined Africa.50.subset.windowed.pi

# Asia
awk '{print $1"\t"$3"\t"$4"\t"$5}' Asia.50.windowed.pi > Asia.50.subset.windowed.pi
join -j 2 <(sort -k2 Asia.50.subset.windowed.pi) <(sort -k2 Asia.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > Asia.50.pi.D && rm joined Asia.50.subset.windowed.pi

# Europe
awk '{print $1"\t"$3"\t"$4"\t"$5}' Europe.50.windowed.pi > Europe.50.subset.windowed.pi
join -j 2 <(sort -k2 Europe.50.subset.windowed.pi) <(sort -k2 Europe.50000.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > Europe.50.pi.D && rm joined Europe.50.subset.windowed.pi

# North_America
awk '{print $1"\t"$3"\t"$4"\t"$5}' North_America.50.windowed.pi > North_America.50.subset.windowed.pi
join -j 2 <(sort -k2 North_America.50.subset.windowed.pi) <(sort -k2 North_America.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > North_America.50.pi.D && rm joined North_America.50.subset.windowed.pi

# South_America
awk '{print $1"\t"$3"\t"$4"\t"$5}' South_America.50.windowed.pi > South_America.50.subset.windowed.pi
join -j 2 <(sort -k2 South_America.50.subset.windowed.pi) <(sort -k2 South_America.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > South_America.50.pi.D && rm joined South_America.50.subset.windowed.pi

# Oceania
awk '{print $1"\t"$3"\t"$4"\t"$5}' Oceania.50.windowed.pi > Oceania.50.subset.windowed.pi
join -j 2 <(sort -k2 Oceania.50.subset.windowed.pi) <(sort -k2 Oceania.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > Oceania.50.pi.D && rm joined Oceania.50.subset.windowed.pi
```  
Files ended in "50.pi.D" contains π and Tajima's D values by bin and can be plotted in any sofware. As example for Africa.50.pi.D, in R:
```
R
# install.packages("ggplot2")
library(ggplot2)
# install.packages("ggrepel")
library(ggrepel)

bins<-read.table("Africa.50.pi.D", header=F)
names(bins)[names(bins) == "V2"] <- "nucleotide_diversity"
names(bins)[names(bins) == "V3"] <- "D"
lower_limit=quantile(bins$D, .025)
lower_limit
upper_limit=quantile(bins$D, .975)
upper_limit
pdf("pi_tajima.pdf")
gg <- ggplot(bins, aes(x=nucleotide_diversity, y=D))+
geom_point()+
  geom_hline(yintercept=lower_limit, linetype="dashed", color = "red")+  # 97.5% interval of D column
  geom_hline(yintercept=upper_limit, linetype="dashed", color = "red")  # 2.5% interval of D column
### geom_label_repel
gg + 
  geom_label_repel(aes(label = V1),
                  data          = subset(bins, D > upper_limit),
                  size          = 2.5,
                  box.padding   = 0.4,
                  point.padding = 0.4,
                  segment.size  = 0.4,
                  segment.color = "grey50",
                  direction     = "x") +
  geom_label_repel(aes(label = V1),
                  data         = subset(bins, D < lower_limit),
                  size          = 2.5,
                  box.padding   = 0.4,
                  point.padding = 0.4,
                  segment.size  = 0.4,
                  segment.color = "grey50",
                  direction     = "x") +
  theme_classic(base_size = 16)
plot(gg)
dev.off()
```
points above and under 95% confidence red intervals in pi_tajima.pdf file are outliers for further study. 
## Welcome to the SARS-CoV-2-freebayes wiki!

This page contains analysis of GISAID genomes until November 30, 2020 (229116 FASTA sequences), available in GISAID database (https://www.gisaid.org/). GISAID encourages to be aware of metadata and acknowledgements to the submitter laboratories, but currently only accepts downloads of no more than 10000 sequences. For that, we stored these 229116 FASTA sequences including metadata/acknowledgements as chunks of <10000 fasta sequences here: https://usegalaxy.org/u/carlosfarkas/h/human-gisaid-sequences-jan-nov-2020. 
The merge is also included (all_seqs_human_GISAID_Nov_30_2020.fasta). 

## Installation Requirements:

### Option 1: Via conda/pip (recommended)
- requires miniconda, python2.7 and python>=3. To install miniconda, see: https://docs.conda.io/en/latest/miniconda.html
```
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git  # clone repository
cd SARS-CoV-2-freebayes
conda config --add channels conda-forge                        # add conda-forge channel (if you haven't done so already)
conda config --add channels bioconda                           # add bioconda channel (if you haven't done so already)                                     
conda env update --file environment.yml                        # install required programs 
conda activate SARS-CoV-2-freebayes                            # activate SARS-CoV-2-freebayes enviroment 
git clone https://github.com/cfarkas/vcftools.git              # install forked vcftools repository
cd vcftools
./autogen.sh
./configure
make
sudo make install
cd ..
```
After these steps, a conda enviroment called SARS-CoV-2-freebayes can be managed as follows:
```
# To activate this environment, use
#
#     $ conda activate SARS-CoV-2-freebayes
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```
By activating the enviroment, all scripts in the SARS-CoV-2-freebayes repository can be executed, without further installations.


### Option 2: Without using conda, program by program:

#### 1) Installing minimap2 aligner (for install details, please see: https://github.com/lh3/minimap2)
```
### Installing minimap2
git clone https://github.com/lh3/minimap2
# build minimap2
cd minimap2 && make
# with sudo privileges
sudo cp minimap2 /usr/local/bin/
```

#### 2) Installing fastp: An ultra-fast all-in-one FASTQ preprocessor (for details, please see: https://github.com/OpenGene/fastp)
```
git clone https://github.com/OpenGene/fastp.git
# build fastp
cd fastp
make
# with sudo privileges
sudo cp fastp /usr/local/bin/
```

#### 3) Obtaining and installing Freebayes:
Clone Freebayes in a specific directory: 
```
git clone --recursive git://github.com/ekg/freebayes.git

# If this line not work, try:

git config --global url.https://github.com/.insteadOf git://github.com/
git clone --recursive git://github.com/ekg/freebayes.git

#Enter Freebayes directory and make:
cd freebayes
make
sudo make install
sudo cp scripts/* /usr/local/bin/

#To check installation, type in terminal:
freebayes
bamleftalign
```

#### 4) Installing vcflib
```
git config --global url.https://github.com/.insteadOf git://github.com/
git clone --recursive git://github.com/vcflib/vcflib.git

#Enter vcflib directory and make
cd vcflib
make   # Needs CMake compiler, with sudo privileges do: sudo apt-get install cmake
cp scripts/* /usr/local/bin/
cp bin/* /usr/local/bin/
```

#### 5) Obtaining and installing up-to-date SAMtools with htslib (version >= 1.9)
(Old samtools version can also work). Users need to install version up to date of these three packages. Users can first install htslib v1.9 and then samtools with bcftools v1.9, respectively. For downloading these packages, see http://www.htslib.org/download/). The latter can be accomplished by downloading the three packages, decompressing it, and doing the following:
```
wget https://github.com/samtools/htslib/releases/download/1.10.2/htslib-1.10.2.tar.bz2
bzip2 -d htslib-1.10.2.tar.bz2
tar -xvf htslib-1.10.2.tar
rm htslib-1.10.2.tar
cd htslib-1.10.2    # and similarly for samtools
sudo ./configure --prefix=/usr/local/bin
sudo make
sudo make install
# this step is only for samtools
sudo cp samtools /usr/local/bin/

# Similarly as htslib, samtools and bcftools can be downloaded as follows:

wget https://github.com/samtools/samtools/releases/download/1.10/samtools-1.10.tar.bz2
wget https://github.com/samtools/bcftools/releases/download/1.10.2/bcftools-1.10.2.tar.bz2
```

Then in a terminal type
>samtools

to check 1.10 version (using htslib v1.10)

#### 6) Obtaining SRA toolkit from ncbi (for downloading reads from SRA archive).
```
### Installing SRA toolkit from ncbi
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6/sratoolkit.2.9.6-ubuntu64.tar.gz
gunzip sratoolkit.2.9.6-ubuntu64.tar.gz
tar -xvf sratoolkit.2.9.6-ubuntu64.tar
cp sratoolkit.2.9.6-ubuntu64/bin/fastq-dump /usr/local/bin/
cp sratoolkit.2.9.6-ubuntu64/bin/prefetch /usr/local/bin/
```

#### 7) Installing jaqcuard, pyfasta, pyfaidx, inStrain and vcfstats python libraries
```
pip install jacquard    # elemental
pip install pyfasta     # elemental
pip install pyfaidx     # elemental
pip3 install instrain    # optional to execute example V
pip3 install vcfstats    # optional, but recomended to process tajima's D and pi values
```
Note: pip3 requires the use of python >= 3 

#### 8) Installing seqkit
SeqKit - a cross-platform and ultrafast toolkit for FASTA/Q file manipulation (https://bioinf.shenwei.me/seqkit/) can be installed from repository as follows:
```
wget https://github.com/shenwei356/seqkit/releases/download/v0.12.1/seqkit_linux_386.tar.gz
gunzip seqkit_linux_386.tar.gz
tar -xvf seqkit_linux_386.tar
sudo cp seqkit /usr/local/bin/
```

#### 9) Obtaining and Installing VCFtools
We employed the version of Julien Y. Dutheil https://github.com/jydu/vcftools that includes the --haploid flag. Safe install can be achieved with root (sudo -i) as follows: 

```
### Installing vcftools 
sudo -i
cd /home/user/ # go to home directory or another directory
sudo apt-get install libz-dev zlib1g-dev  # zlib requirements in Ubuntu
git clone https://github.com/jydu/vcftools.git
cd vcftools/
./autogen.sh
export PERL5LIB=/path/to/your/vcftools-directory/src/perl/ 
./configure
make
make install
exit
```

#### 10) Install ggplot2, ggrepel and vcfR R libraries 
```
R   # Open R 
install.packages("ggplot2")
library(ggplot2)
install.packages("ggrepel")
library(ggrepel)
install.packages("vcfR")
library(vcfR)
```

## I) Two-Step Full pipeline
  Using the provided merge file and specifiying full path to covid19-refseq.fasta contained in SARS-CoV-2 repository (as dummy example: /full/path/to/SARS-CoV-2-freebayes/covid19-refseq.fasta), users can obtain a single worldwide VCF with calculated viral frequencies in two steps (3 and 4) after downloading this repository and the GISAID sequences as follows:

``` 
# (1) Clone Repository
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/*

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
for i in ./all_seqs_human_GISAID_Nov_30_2020.0/*vcf; do cp "$i" ./all_variants/; done
for i in ./all_seqs_human_GISAID_Nov_30_2020.1/*vcf; do cp "$i" ./all_variants/; done
for i in ./all_seqs_human_GISAID_Nov_30_2020.2/*vcf; do cp "$i" ./all_variants/; done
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
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/*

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
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/*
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
Inside every geographical folder, 50 bp bins containing π and Tajima's D values can be joined by bin for plotting purposes, as depicted here: https://doi.org/10.1016/j.tig.2006.06.005.  As example for π and Tajima's D values from every geographical region:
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
Files ended in "50.pi.D" contains π and Tajima's D values by bin and can be plotted in any sofware. We provided in this repository a script called pi-tajima.sh to process these files to obtain regions and variants falling outside 95% confidence interval of Tajima's D, useful for further study. This script requires vcfstats and some R libraries installed, as depicted here: https://github.com/cfarkas/SARS-CoV-2-freebayes/wiki#10-install-ggplot2-ggrepel-and-vcfr-r-libraries. 

For example to process Africa.50.pi.D and merged.GISAID.AF.vcf (from Africa), do the following:

```
/full/path/to/SARS-CoV-2-freebayes/pi-tajima.sh Africa.50.pi.D merged.GISAID.AF.vcf  
```
where /full/path/to/ is the full path to this repository. merged.GISAID.AF.vcf can be replaced by the annotated SnpEff version of this file as well.

after executing this script, check "postprocessing_pi_D_output_files"  folder, containing:
- bins outside 2.5 and 97.5% confidence intervals are outliers for further study (check bins_2.5%_confidencce.bed and bins_2.5%_confidencce.bed files). 
- pi_tajima.pdf plot, for a visual inspection of these regions.
- 2.5_CI_confidence.recode.vcf.gz and 97.5_CI_confidence.recode.vcf.gz, gzipped vcf files containing variants falling in these regions
- vcfstats plots and associated data.

## IV) Analysis of B.1.1.7 GISAID lineage (Variant of Concern, Jan 07th, 17th and 27th, 2020) 
The analysis of SARS-CoV-2 B.1.1.7 lineage genomes, containing the UK variant or "Variant of Concern" signature (at January 27, 2020 = 36308 genomes) can be executed as follows. GISAID genomes, metadata and acknowledgements are available here: https://usegalaxy.org/u/carlosfarkas/h/vui. From scratch, in a folder named "B.1.1.7":
```
mkdir B.1.1.7
cd B.1.1.7

# clone repository
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
conda activate annotate_my_genomes
chmod 755 ./SARS-CoV-2-freebayes/*

# getting metadata
wget -O gisaid_B.1.1.7-Jan-07-2021.tsv https://usegalaxy.org/datasets/bbd44e69cb8906b5f9ae5e1c48e88d49/display?to_ext=tabular
wget -O gisaid_B.1.1.7-Jan-08-2020-Jan-17-2021.tsv https://usegalaxy.org/datasets/bbd44e69cb8906b58c4a509d42e46a7d/display?to_ext=tabular
wget -O gisaid_B.1.1.7-Jan-18-2021-Jan-24-2021.tsv https://usegalaxy.org/datasets/bbd44e69cb8906b59e34709fa9c80d81/display?to_ext=tabular
wget -O gisaid_B.1.1.7-Jan-25-2021-Jan-27-2021.tsv https://usegalaxy.org/datasets/bbd44e69cb8906b5c451ec9f741911e2/display?to_ext=tabular

# getting sequences
wget -O gisaid_B.1.1.7-Jan-07-2021.fasta.gz https://usegalaxy.org/datasets/bbd44e69cb8906b5cc5a79e7f9cbc944/display?to_ext=fasta.gz
wget -O gisaid_B.1.1.7-Jan-08-2020-Jan-17-2021.fasta.gz https://usegalaxy.org/datasets/bbd44e69cb8906b54706d84fc68905d7/display?to_ext=fasta.gz
wget -O gisaid_B.1.1.7-Jan-18-2021-Jan-24-2021.fasta.gz https://usegalaxy.org/datasets/bbd44e69cb8906b5eefeb33014595102/display?to_ext=fasta.gz
wget -O gisaid_B.1.1.7-Jan-25-2021-Jan-27-2021.fasta.gz https://usegalaxy.org/datasets/bbd44e69cb8906b52ce59c3fd002ba82/display?to_ext=fasta.gz

gunzip *fasta.gz

### Join sequences Until January 27, 2021
cat *fasta > B.1.1.7-Jan-27-2021.fasta
cat *tsv > B.1.1.7-Jan-27-2021.tsv

### Join sequences Until January 17, 2021
cat gisaid_B.1.1.7-Jan-07-2021.fasta gisaid_B.1.1.7-Jan-08-2020-Jan-17-2021.fasta > B.1.1.7-Jan-17-2021.fasta
cat gisaid_B.1.1.7-Jan-07-2021.tsv gisaid_B.1.1.7-Jan-08-2020-Jan-17-2021.tsv > B.1.1.7-Jan-17-2021.tsv

mkdir Jan_07_2021
mv gisaid_B.1.1.7-Jan-07-2021.* ./Jan_07_2021/
mkdir Jan_17_2021
mv B.1.1.7-Jan-17-2021.* ./Jan_17_2021/
mkdir Jan_27_2021
mv B.1.1.7-Jan-27-2021.* ./Jan_27_2021/

### Processing sequences until Jan 07, 2021
cd Jan_07_2021
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes-nolimit.sh gisaid_B.1.1.7-Jan-07-2021.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 55
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out B.1.1.7.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out B.1.1.7.50      # 50 bp sliding window
awk '{print $1"\t"$3"\t"$4"\t"$5}' B.1.1.7.50.windowed.pi > B.1.1.7.50.subset.windowed.pi
join -j 2 <(sort -k2 B.1.1.7.50.subset.windowed.pi) <(sort -k2 B.1.1.7.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > B.1.1.7.50.pi.D && rm joined B.1.1.7.50.subset.windowed.pi
../SARS-CoV-2-freebayes/pi-tajima.sh B.1.1.7.50.pi.D merged.GISAID.AF.vcf
cd ..

### Processing sequences until Jan 17, 2021
cd /mnt/sda1/B.1.1.7/Jan_17_2021/
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes-nolimit.sh B.1.1.7-Jan-17-2021.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 55
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out B.1.1.7.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out B.1.1.7.50      # 50 bp sliding window
awk '{print $1"\t"$3"\t"$4"\t"$5}' B.1.1.7.50.windowed.pi > B.1.1.7.50.subset.windowed.pi
join -j 2 <(sort -k2 B.1.1.7.50.subset.windowed.pi) <(sort -k2 B.1.1.7.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > B.1.1.7.50.pi.D && rm joined B.1.1.7.50.subset.windowed.pi
../SARS-CoV-2-freebayes/pi-tajima.sh B.1.1.7.50.pi.D merged.GISAID.AF.vcf
cd ..

### Processing sequences until Jan 27, 2021
cd Jan_27_2021
../SARS-CoV-2-freebayes/SARS-CoV-2-GISAID-freebayes-nolimit.sh B.1.1.7-Jan-27-2021.fasta ../SARS-CoV-2-freebayes/covid19-refseq.fasta 55
vcftools --vcf merged.GISAID.AF.vcf --window-pi 50 --haploid --out B.1.1.7.50    # 50 bp sliding window
vcftools --vcf merged.GISAID.AF.vcf --TajimaD 50 --haploid --out B.1.1.7.50      # 50 bp sliding window
awk '{print $1"\t"$3"\t"$4"\t"$5}' B.1.1.7.50.windowed.pi > B.1.1.7.50.subset.windowed.pi
join -j 2 <(sort -k2 B.1.1.7.50.subset.windowed.pi) <(sort -k2 B.1.1.7.50.Tajima.D) -o 1.2,1.4,2.4> joined && sed -i 's/ /\t/'g joined
sort -k1 -n joined > B.1.1.7.50.pi.D && rm joined B.1.1.7.50.subset.windowed.pi
../SARS-CoV-2-freebayes/pi-tajima.sh B.1.1.7.50.pi.D merged.GISAID.AF.vcf
cd ..

### SnpEff processing

cd Jan_07_2021
wget -O B.1.1.7-Jan-07-2021.SnpEff.vcf https://usegalaxy.org/datasets/bbd44e69cb8906b58d4322a6ef89f96c/display?to_ext=vcf
../SARS-CoV-2-freebayes/SnpEff_processing.sh B.1.1.7-Jan-07-2021.SnpEff.vcf
cd ..

cd Jan_17_2021
wget -O B.1.1.7-Jan-17-2021.SnpEff.vcf https://usegalaxy.org/datasets/bbd44e69cb8906b5a8c52ff92efc5fcf/display?to_ext=vcf	
../SARS-CoV-2-freebayes/SnpEff_processing.sh B.1.1.7-Jan-17-2021.SnpEff.vcf
cd ..

cd Jan_27_2021
wget -O B.1.1.7-Jan-27-2021.SnpEff.vcf https://usegalaxy.org/datasets/bbd44e69cb8906b59bd9ba0d87ae45c8/display?to_ext=vcf	
../SARS-CoV-2-freebayes/SnpEff_processing.sh B.1.1.7-Jan-27-2021.SnpEff.vcf
cd ..
```
In each folder, Check "postprocessing_pi_D_output_files" subdirectory, containing: 
- bins_2.5%_confidence.bed : bins containing an excess of low frequency polymorphisms or alleles under negative selection. 
- bins_97.5%_confidence.bed : bins containing both low and high frequency polymorphisms (towards balancing selection)
 
## V) inStrain analysis of SRA sequencing cohorts (microdiversity)
To estimate nucleotide diversity (microdiversity within a sequencing sample), analysis of SNV linkage and coverage analysis, we will employ the inStrain package, written in python (https://instrain.readthedocs.io/en/latest/). To analyze a cohort of Sequence Read Archive datasets from USA, do the following: 

```
mkdir inStrain_USA
cd inStrain_USA

# Download and convert to fastq.gz all USA accessions from this repository (inStrain_USA.tabular), using 40 threads (takes ~ 4.36 hrs)

git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
chmod 755 ./SARS-CoV-2-freebayes/*
cp ./SARS-CoV-2-freebayes/SARS-CoV-2.gb ./
cp ./SARS-CoV-2-freebayes/covid19-refseq.fasta* ./
samtools faidx covid19-refseq.fasta
bash SARS-CoV-2-freebayes/SARS-CoV-2-NGS-freebayes.sh ./SARS-CoV-2-freebayes/inStrain_USA.tabular covid19-refseq.fasta 40

#############################
### inStrain_USA analysis ###
#############################   

# Execute inStrain, using 40 threads (take a while)

bam= ls -1 *.bam
for bam in *.bam; do inStrain profile ${bam} covid19-refseq.fasta --gene_file SARS-CoV-2.gb --processes 40 -o ./${bam}.IS; done

# Copy outputs
IS= ls -1 *.IS/output/*.bam.IS_genome_info.tsv
for IS in *.IS/output/*.bam.IS_genome_info.tsv; do cp ${IS} ./ ; done

# Fill empty spaces with asterisks
IS= ls -1 *.bam.IS_genome_info.tsv
for IS in *.bam.IS_genome_info.tsv; do sed -i 's/\t\t/\t*\t/' ${IS}; done

# Transpose outputs
IS= ls -1 *.bam.IS_genome_info.tsv
for IS in *.bam.IS_genome_info.tsv; do python -c "import sys; print('\n'.join(' '.join(c) for c in zip(*(l.split() for l in sys.stdin.readlines() if l.strip()))))" < ${IS} > ${IS}.transpose
done

# convert delimiters to tab
IS= ls -1 *.bam.IS_genome_info.tsv.transpose
for IS in *.bam.IS_genome_info.tsv.transpose; do sed -i 's/ /\t/'g ${IS}; done
rm *.bam.IS_genome_info.tsv

# Renaming transposed files
for filename in *.bam.IS_genome_info.tsv.transpose; do mv "./$filename" "./$(echo "$filename" | sed -e 's/.bam.IS_genome_info.tsv.transpose/.transpose/g')";  done

# add FILENAME inside files and remove extension
transpose= ls -1 *transpose
for transpose in *transpose; do sed -i "s/all_scaffolds/${transpose}/"g ${transpose}; done
transpose= ls -1 *transpose
for transpose in *transpose; do sed -i 's/.transpose//'g ${transpose}; done

# Join files with a function
bash ./SARS-CoV-2-freebayes/join_inStrain.sh *.transpose > joined
sed -i 's/ /\t/'g joined

# transpose merged.tab and generate final file (merged.tabular)
python -c "import sys; print('\n'.join(' '.join(c) for c in zip(*(l.split() for l in sys.stdin.readlines() if l.strip()))))" < joined > merged.tabular
rm joined
sed -i 's/ /\t/'g merged.tabular
sed -i 's/NULL/*/'g merged.tabular

### Freebayes variants (VF>10%). 
a= ls -1 *.bam 
for a in *.bam; do freebayes-parallel <(fasta_generate_regions.py covid19-refseq.fasta.fai 2000) 50 -f covid19-refseq.fasta -F 0.0999 -b ${a} > ${a}.freebayes.vcf
done 

{
vcf= ls -1 *.freebayes.vcf
for vcf in *.freebayes.vcf; do grep -P 'NC_045512.2\t' ${vcf} -c
done
#
} | tee logfile_variants_VF_10%_freebayes
#
grep ".bam.freebayes.vcf" logfile_variants_VF_10%_freebayes > vcf_files
grep -v ".bam.freebayes.vcf" logfile_variants_VF_10%_freebayes > variants_per_sample
paste vcf_files variants_per_sample > logfile_variants_VF_10%_freebayes.tabular
rm vcf_files variants_per_sample
sed -i s'/.bam.freebayes.vcf//'g logfile_variants_VF_10%_freebayes.tabular

```
merged.tabular contain all parameters calculated by inStrain for each genome, aggregated in a single file. logfile_variants_VF_10%_freebayes.tabular contain variants with viral frequency over 10%, per genome.


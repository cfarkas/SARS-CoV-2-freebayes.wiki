### Welcome to the SARS-CoV-2-freebayes wiki!

This page contains an up-to-date analysis of GISAID genomes until November 30, 2020 (229116 FASTA sequences), available in GISAID database (https://www.gisaid.org/). GISAID encourages to be aware of metadata and acknowledgements to the submitter laboratories, but currently only accepts downloads of no more than 10000 sequences. For that, we stored these 229116 FASTA sequences including metadata/acknowledgements as chunks of <10000 fasta sequences here: https://usegalaxy.org/u/carlosfarkas/h/human-gisaid-sequences-jan-nov-2020. 
The merge is also included (all_seqs_human_GISAID_Nov_30_2020.fasta). 

### Two-Step Full pipeline
  Using the provided merge file and specifiying full path to covid19-refseq.fasta contained in SARS-CoV-2 repo (as example: /home/user/test/SARS-CoV-2-freebayes/covid19-refseq.fasta), users can obtain a single worldwide VCF with calculated viral frequencies in two steps (3 and 4) after downloading this repository and the GISAID sequences as follows:

``` 
# (1) Clone Repository anywhere

git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/SARS-CoV-2* ./SARS-CoV-2-freebayes/covid19-refseq.fasta*


# (2) Donwload and split GISAID genomes until November 30, 2020. We will split all the data in three pieces with pyfasta.  

wget -O all_seqs_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b523c5f87fbb2ad179/display?to_ext=fasta 
pyfasta split -n 3 all_seqs_human_GISAID_Nov_30_2020.fasta && gzip all_seqs_human_GISAID_Nov_30_2020.fasta && rm *.fasta.flat *.fasta.gdx


# (3) Processing fasta chunks using 10 threads (provide full path to covid19-refseq.fasta)
sudo -i  # become root. if you can increase ulimit in your workstation, there is no need for this. 
ulimit -n 1000000 && ulimit -s 1000000  # increase stack size and open file limit, see README_ulimit for details.
for fasta in *.fasta; do
./SARS-CoV-2-freebayes/SARS-CoV-2-processing-fasta.sh ${fasta} /home/user/test/SARS-CoV-2-freebayes/covid19-refseq.fasta 10
done


# (4) Merging variants. Copy VCF files in the processed folders and execute SARS-CoV-2-merge-variants.sh (provide full path to covid19-refseq.fasta).

mkdir all_variants
cp ./all_seqs_human_GISAID_Nov_30_2020.0.fasta.split/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.1.fasta.split/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.2.fasta.split/*vcf ./all_variants/
cd all_variants
sudo -i  # become root. if you can increase ulimit in your workstation, there is no need for this. 
ulimit -n 1000000 && ulimit -s 1000000  # increase stack size and open file limit, see README_ulimit for details.
../SARS-CoV-2-freebayes/SARS-CoV-2-merge-variants.sh /home/user/test/SARS-CoV-2-freebayes/covid19-refseq.fasta
```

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
### Welcome to the SARS-CoV-2-freebayes wiki!

This page contains an up-to-date analysis of GISAID genomes until November 30, 2020 (229116 FASTA sequences), available in GISAID database (https://www.gisaid.org/) and here: https://usegalaxy.org/u/carlosfarkas/h/human-gisaid-sequences-jan-nov-2020. 
To obtain a single VCF containing worldwide aggregated variants from this data, do the following:
  
cd /home/user/test/

# Clone Repository
git clone https://github.com/cfarkas/SARS-CoV-2-freebayes.git
samtools faidx ./SARS-CoV-2-freebayes/covid19-refseq.fasta && chmod 755 ./SARS-CoV-2-freebayes/SARS-CoV-2* ./SARS-CoV-2-freebayes/covid19-refseq.fasta*

# Donwload and split GISAID genomes until November 30, 2020. 
ulimit -s 299999
wget -O all_seqs_human_GISAID_Nov_30_2020.fasta https://usegalaxy.org/datasets/bbd44e69cb8906b523c5f87fbb2ad179/display?to_ext=fasta 
pyfasta split -n 3 all_seqs_human_GISAID_Nov_30_2020.fasta && gzip all_seqs_human_GISAID_Nov_30_2020.fasta && rm *.fasta.flat *.fasta.gdx

# Processing fasta chunks
for fasta in *.fasta; do
./SARS-CoV-2-freebayes/SARS-CoV-2-processing-fasta.sh ${fasta} /home/user/test/SARS-CoV-2-freebayes/covid19-refseq.fasta 30
done

# Merging variants 
mkdir all_variants
cp ./all_seqs_human_GISAID_Nov_30_2020.0.fasta.split/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.1.fasta.split/*vcf ./all_variants/
cp ./all_seqs_human_GISAID_Nov_30_2020.2.fasta.split/*vcf ./all_variants/
cd all_variants
../SARS-CoV-2-freebayes/SARS-CoV-2-merge-variants.sh /home/user/test/SARS-CoV-2-freebayes/covid19-refseq.fasta



**This code can be run individually or as a single code in one job.**

```
#!/bin/bash
#SBATCH --job-name=method2
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=21
#SBATCH --mem-per-cpu=10G
#SBATCH --time=20-23:59
#SBATCH --mail-type=ALL
#SBATCH --mail-user=nosoltani@ucdavis.edu
#SBATCH --output=%x.%j.out


echo "######## SPADES (1)##########" 
echo `date`

module load spades

for i in `ls /share/fps/nosoltan/1_raw_data/hemp/*.fastq.gz`

do

 BASE=$(basename $i | sed 's/.fastq.gz*//g')
 echo "$BASE originated from $i"

 spades.py -s $i \
 -t 42 -o /share/fps/nosoltan/2_analysis/method_2/assembly_spades/$BASE &

done
wait
```

```
module load trinity

Trinity --seqType 'fq' --max_memory 50G \
--single /share/fps/nosoltan/RUN69_FASTQ/3_assembly/1/480_S1_R1_001_Unmapped_1MM.fasta \
--min_contig_length 100 --CPU 16
```
```
module load cdhit
cd-hit -i spades_trinity.fasta -o cdhit.fasta -M 150000 -T 10
```
```
makeblasdb -in RVA.fasta -dbtype nucl/prot  # in case there is no available built-in database

echo "### BLASTN ###"
echo `date`

module purge
module load blast

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.fasta`
do

 echo "$i"
 BASE=$(basename $i | sed 's/.Unmapped.fasta*//g')

 blastn -query $i -db /share/fps/ncbi/nt \
 -evalue 10e-4 -outfmt "6 std stitle qcovhsp qcovs" \
 -out /share/fps/nosoltan/2_analysis/method_2/blast_results/$BASE.blastn.tab \
 -max_target_seqs 5 -num_threads 14 &

done
wait



echo "### BLASTX ###"
echo `date`

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.fasta`
do
 echo "$i"
 BASE=$(basename $i | sed 's/.Unmapped.fasta*//g')

 blastx -query $i -db /share/fps/ncbi/nr \
 -evalue 10e-4 -outfmt "6 std stitle qcovhsp qcovs" \
 -out /share/fps/nosoltan/2_analysis/method_2/blast_results/$BASE.blastx.tab \
 -max_target_seqs 5 -num_threads 14 &

done
wait
```
## **Pipeline for Virus Detection**

This is a job script written for slurm environment.

**The code below yields two tab files (blastn, blastx) per each sample as the final results that could be inspected for virus presence.**

Here is the summary of steps:
1. _De novo_ assembly using `Spades`
2. Removing host genome using `bowtie2` (optional; it is included in this code. Often, viral reads could be similar to host genome, so it is better to avoid using this option)
3. Getting unmapped reads using `samtools`
4. Run `BLAST` on unmapped sequences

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

echo "################## REMOVE HOST GENOME (BOWTIE2) (2) ####################"
echo `date`

module purge
module load bowtie2

ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades/$line/scaffolds.fasta`
 do

  bowtie2 -x /share/fps/nosoltan/2_analysis/database/GCF_900626175.1_cs10_genomic \
  -U $i -D 25 -R 4 -N 1 -L 18 -i S,1,0.50 -f -p 21\
  | samtools view -Sbh - | tee >(samtools flagstat - >\
  /share/fps/nosoltan/2_analysis/method_2/$line.stats) >\
  /share/fps/nosoltan/2_analysis/method_2/$line.bam &

 done &
done
wait


echo "################## GETTING UNMAPPED(SAMTOOLS) (3) ####################"
echo `date`

module purge
module load samtools

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools view -bf4 -h $i > $BASE.Unmapped.bam &
done
wait

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.Unmapped.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools fasta $i > $BASE.fasta &
done
wait

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.Unmapped.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools bam2fq $i > $BASE.fastq &
done
wait


echo "########### BLAST (4) #############"
echo `date`

module purge
module load blast

echo "### BLASTN ###"
echo `date`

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

echo "### BLASTN DONE ###"
echo `date`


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

echo "### BLASTX DONE ###"
echo `date`


echo "### TBLASTX ###"
echo `date`

for i in `ls /share/fps/nosoltan/2_analysis/method_2/*.fasta`
do
 echo "$i"
 BASE=$(basename $i | sed 's/.Unmapped.fasta*//g')

 tblastx -query $i -db /share/fps/ncbi/nt \
 -evalue 10e-4 -outfmt "6 std stitle qcovhsp qcovs" \
 -out /share/fps/nosoltan/2_analysis/method_2/blast_results/$BASE.tblastx.tab \
 -max_target_seqs 5 -num_threads 14 &

done
wait
```
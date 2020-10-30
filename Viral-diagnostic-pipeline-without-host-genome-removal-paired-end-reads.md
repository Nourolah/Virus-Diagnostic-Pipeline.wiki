## **Pipeline for Virus Detection**

This is a job script written for slurm environment.

**The code below yields two tab files (blastn, blastx, tblastx) per each sample as the final results that could be inspected for virus presence.**

Here is the summary of steps:
1. _De novo_ assembly using `Spades`.
2. Run `BLAST` on all contigs.

```
#!/bin/bash
#SBATCH --job-name=method2
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=36
#SBATCH --mem-per-cpu=8G
#SBATCH --time=20-23:59
#SBATCH --mail-type=ALL
#SBATCH --mail-user=nosoltani@ucdavis.edu
#SBATCH --output=%x.%j.out


echo "######## SPADES (1) ##########"
echo `date`

module load spades

for i1 in `ls /share/fps/nosoltan/utk/*_R1*fastq.gz`

do

 i2=`sed 's/_R1_001.fastq.gz/_R2_001.fastq.gz/' <(echo $i1)`     # in case of single-end reads, delete this line
 BASE=$(basename $i1 | sed 's/-smallRNA_R1_001.fastq.gz*//g')
 echo "$i1"
 echo "$i2"                                                      # in case of single-end reads, delete this line


 spades.py -1 $i1 -2 $i2 \                                       # in case of single-end reads, delete "-2 $i2"
 -t 72 -o /share/fps/nosoltan/2_analysis/method_2/assembly_spades/$BASE &

done
wait


echo "########### BLAST (2) #############"
echo `date`

module purge
module load blast

echo "### BLASTN ###"
echo `date`

ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades/$line/scaffolds.fasta`
 do
  echo "$line.scaffold.fasta"
  blastn -query $i -db /share/fps/ncbi/nt \
  -evalue 10e-4 -outfmt "6 std stitle qcovhsp qcovs" \
  -out /share/fps/nosoltan/2_analysis/method_2/blast_results/$line.blastn.tab \
  -max_target_seqs 5 -num_threads 4
 done &
done
wait

echo "### BLASTN DONE ###"
echo `date`

echo "### BLASTX ###"
echo `date`

ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_2/assembly_spades/$line/scaffolds.fasta`
 do
  echo "$line.scaffold.fasta"
  blastx -query $i -db /share/fps/ncbi/nr \
 -evalue 10e-4 -outfmt "6 std stitle qcovhsp qcovs" \
 -out /share/fps/nosoltan/2_analysis/method_2/blast_results/$line.blastx.tab \
 -max_target_seqs 5 -num_threads 4
 done &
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
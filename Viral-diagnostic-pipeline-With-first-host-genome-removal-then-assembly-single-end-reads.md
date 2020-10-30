This code is used in the Slurm environment.

The code should be saved as `code.sh` and then submit as `sbatch code.sh`

```
#!/bin/bash
#SBATCH --job-name=vla-seco
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=6
#SBATCH --mem-per-cpu=20G
#SBATCH --time=9-23:59
#SBATCH --mail-type=ALL
#SBATCH --mail-user=nosoltani@ucdavis.edu
#SBATCH --output=%x.%j.out


echo "################# MAP(BOWTIE2) #######################"
echo `date`

module load bowtie2
module load samtools

#bowtie2-build -f /share/fps/nosoltan/2_analysis/database/GCF_000003745.3_12X_genomic.fna \
#/share/fps/nosoltan/2_analysis/database/GCF_000003745.3_12X_genomic

for i in `ls /share/fps/nosoltan/other/VLA-Seco/*.fastq.gz`

do

 BASE=$(basename $i | sed 's/.fastq.gz*//g')
 echo "$BASE originated from $i"

 bowtie2 -x /share/fps/nosoltan/2_analysis/database/GCF_000003745.3_12X_genomic \
  -U $i -p 6\
  | samtools view -Sbh - | tee >(samtools flagstat - >\
  /share/fps/nosoltan/2_analysis/method_1/$BASE.stats) >\
  /share/fps/nosoltan/2_analysis/method_1/$BASE.bam &

done

wait


echo "################## GETTING UNMAPPED(SAMTOOLS)####################"
echo `date`

for i in `ls /share/fps/nosoltan/2_analysis/method_1/*.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools view -h -bf4 $i > /share/fps/nosoltan/2_analysis/method_1/$BASE.Unmapped.bam &
done
wait

for i in `ls /share/fps/nosoltan/2_analysis/method_1/*.Unmapped.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools fasta $i > /share/fps/nosoltan/2_analysis/method_1/$BASE.fasta &
done
wait

for i in `ls /share/fps/nosoltan/2_analysis/method_1/*.Unmapped.bam`
do
 BASE=$(basename $i | sed 's/.bam*//g')
 samtools bam2fq $i > /share/fps/nosoltan/2_analysis/method_1/$BASE.fastq &
done
wait

echo "######################## ASSEMBLY(SPADES)######################"
echo `date`

module purge
module load spades

for i in `ls /share/fps/nosoltan/2_analysis/method_1/*.fastq`

do

 BASE=$(basename $i | sed 's/.Unmapped.fastq*//g')
 echo "$BASE originated from $i"

 spades.py -s $i \
 -t 12 -o /share/fps/nosoltan/2_analysis/method_1/assembly_spades/$BASE &

done
wait


echo "################### BLAST ###########################"
echo `date`

module purge
module load blast


echo "### BLASTN ###"
echo `date`

ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades/$line/scaffolds.fasta`
 do
  echo "$line.scaffold.fasta"
  blastn -query $i -db /share/fps/ncbi/nt \
  -evalue 10e-4 -outfmt "6 std stitle qcovs" \
  -out /share/fps/nosoltan/2_analysis/method_1/blast_results/$line.blastn.tab \
  -max_target_seqs 3 -num_threads 12
 done &
done
wait

echo "### BLASTN DONE ###"
echo `date`

echo "### BLASTX ###"
echo `date`

ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades/$line/scaffolds.fasta`
 do
  echo "$line.scaffold.fasta"
  blastx -query $i -db /share/fps/ncbi/nr \
  -evalue 10e-4 -outfmt "6 std stitle qcovs" \
  -out /share/fps/nosoltan/2_analysis/method_1/blast_results/$line.blastx.tab \
  -max_target_seqs 3 -num_threads 12
 done &
done
wait

echo "### BLASTX ###"
echo `date`

echo "### TBLASTX ###"
echo `date`

ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades | while read line; ## Give the folders inside the assembly_spades directory and print them
do
 for i in `ls /share/fps/nosoltan/2_analysis/method_1/assembly_spades/$line/scaffolds.fasta`
 do
  echo "$line.scaffold.fasta"
  tblastx -query $i -db /share/fps/ncbi/nt \
  -evalue 10e-4 -outfmt "6 std stitle qcovs" \
  -out /share/fps/nosoltan/2_analysis/method_1/blast_results/$line.tblastx.tab \
  -max_target_seqs 3 -num_threads 12
 done &
done
wait
```
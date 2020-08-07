
This is a job script written for slurm environment.

**The code below yields a tab file a the final results that contains virus-specific read counts.**

Here is the summary of steps:
1. Build virus genome index
2. Retrieve virus read counts

```
#!/bin/bash
#SBATCH --job-name=contigNum
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=27
#SBATCH --mem-per-cpu=10G
#SBATCH --time=9-23:59
#SBATCH --mail-type=ALL
#SBATCH --mail-user=nosoltani@ucdavis.edu
#SBATCH --output=%x.%j.out

# Make sure that the index is individualy built per virus, otherwise they will be all concatenated and in the
# mapping reults there will be a total number rather than single number for each virus!

module load bowtie2
module load samtools

bowtie2-build --threads 32 /share/fps/nosoltan/2_analysis/database/CMV.fasta \
/share/fps/nosoltan/2_analysis/database/CMV


for i1 in `ls /share/fps/nosoltan/utk/*-smallRNA_R1_001.fastq.gz`

do

 i2=`sed 's/_R1_001.fastq.gz/_R2_001.fastq.gz/' <(echo $i1)`
 BASE=$(basename $i1 | sed 's/-smallRNA_R1_001.fastq.gz*//g')
 echo "$i1"
 echo "$i2"
 
 bowtie2 -x /share/fps/nosoltan/utk/CMV \
 -1 $i1 -2 $i2 -D 20 -R 3 -N 1 -L 18 -i S,1,0.50 -p 2 \
 | samtools view -Sbh | tee >(samtools flagstat - > \
 /share/fps/nosoltan/utk/$BASE.stats) > \
 /share/fps/nosoltan/utk/$BASE.bam &

done
wait

rm /share/fps/nosoltan/utk/*.bam

for f in /share/fps/nosoltan/utk/*.stats
do
 BASE=$(basename $i1 | sed 's/.stats*//g')
 echo "$f" >> CMV_from_sRNA.tab
 cat $f >> CMV_from_sRNA.tab &
done
wait
```
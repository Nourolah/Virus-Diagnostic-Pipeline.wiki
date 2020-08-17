**This code is intended for subsampling desired number of reads from a fastq file. Thanks to this [post](https://www.biostars.org/p/6544/#6555).**

Save the code below as `code.py`
```
import random
import sys

def write_random_records(fqa, N):
    """ get N random headers from a fastq file without reading the
    whole thing into memory"""
    records = sum(1 for _ in open(fqa)) / 4
    rand_records = sorted([random.randint(0, records - 1) for _ in xrange(N)])

    fha = open(fqa)
    suba = open(fqa + ".subset", "w")
    rec_no = - 1
    for rr in rand_records:

        while rec_no < rr:
            rec_no += 1
            for i in range(4): fha.readline()
        for i in range(4):
            suba.write(fha.readline())
        rec_no += 1

    print >>sys.stderr, "wrote to %s" % suba.name

if __name__ == "__main__":
    N = n if len(sys.argv) < 3 else int(sys.argv[2])
    write_random_records(sys.argv[1], N)
```
Usage: `python code.py subsample_number`

To do on several samples, follow the below.

```
for f in *.raw.fastq
do
 python ~/codes/subset.py $f 1000000 &
done
wait


for i in *.subset

do

 BASE=$(basename $i | sed 's/.raw.fastq.subset*//g')
 mv $i $BASE.1m.fastq
 echo "$i changed to $BASE.1m.fastq" &

done
wait
```

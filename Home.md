Welcome to the RASLseqAligner wiki!

To submit a job to cluster, use the following command line: 
python /path/to/RASLseqAnalysis.py -f /path/to/your.fastq.gz -s @HISEQ -p /paht/to/RASL.probes -w /path/to/annotations.bc -d /path/to/blastdb/write_dir/ -b /path/to/blast/ncbi-blast-2.2.26+/bin/ -P -o /path/to/output.txt

/path/to/RASLseqAnalysis.py = /home/svemuri1/RASLseqAligner/src/RASLseqAnalysis.py 

-f /path/to/your.fastq.gz = /home/svemuri1/RASLseqAligner/data/sample.fastq.gz 

-s @HISEQ -p /paht/to/RASL.probes  = -s @HISeq -p /home/svemuri1/RASLseqAligner/src/RASLseqProbes.py 

-w /path/to/annotations.bc  = -w /home/svemuri1/RASLseqAligner/data/sample.bc

-d /path/to/blastdb/write_dir/ = -d /home/svemuri1/RASLseqAligner/blastdb/write_dir

-b /path/to/blast/ncbi-blast-2.2.26+/bin/  = -b /home/svemuri1/RASLseqAligner/blast/ncbi-blast-2.2.26+/bin/  ?  

-P

-o /path/to/output.txt = -o /home/svemuri1/RASLseqAligner/test_alignment.txt 

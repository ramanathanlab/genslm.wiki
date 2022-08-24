### PGFam_30k dataset creation from raw fasta files (located on Perlmutter at common pgfam_30k folder)
```
# get a list of files and initialize list to hold all sequences
>>> from glob import glob
>>> from Bio import SeqIO
>>> seqs = []
>>> from tqdm import tqdm
>>> files = glob("pgfam_30k/*.ffn")
>>> len(files)
9419

# grab individual sequences in nucleotide form - annotations are *not* saved due to memory overhead
>>> for f in tqdm(files):
...     records = list(SeqIO.parse(f, "fasta"))
...     seqs.extend([s.seq for s in records])

# once sequences are retrieved, save as simple CSV format which can then be read in using f.read() and s.split(",")

```
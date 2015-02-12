```
mpiuser@mpi1:~$ hmmsearch -E 0.000001 --noali --tblout tbl mgescan/CR1.en.hmm3 mgescan/Drosophila_melanogaster.BDGP5.dna.chromosome.2L.fa
# hmmsearch :: search profile(s) against a sequence database
# HMMER 3.1b1 (May 2013); http://hmmer.org/
# Copyright (C) 2013 Howard Hughes Medical Institute.
# Freely distributed under the GNU General Public License (GPLv3).
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# query HMM file:                  mgescan/CR1.en.hmm3
# target sequence database:        mgescan/Drosophila_melanogaster.BDGP5.dna.chromosome.2L.fa
# per-seq hits tabular output:     tbl
# show alignments in output:       no
# sequence reporting threshold:    E-value <= 1e-06
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Query:       CR1.en  [M=222]
Scores for complete sequences (score includes all domains):
   --- full sequence ---   --- best 1 domain ---    -#dom-
    E-value  score  bias    E-value  score  bias    exp  N  Sequence Description
    ------- ------ -----    ------- ------ -----   ---- --  -------- -----------

   [No hits detected that satisfy reporting thresholds]


Domain annotation for each sequence:

   [No targets detected that satisfy reporting thresholds]


Internal pipeline statistics summary:
-------------------------------------
Query model(s):                              1  (222 nodes)
Target sequences:                            1  (23011544 residues searched)
Passed MSV filter:                         1  (1); expected 0.0 (0.02)
Passed bias filter:                        1  (1); expected 0.0 (0.02)
Passed Vit filter:                         1  (1); expected 0.0 (0.001)
Passed Fwd filter:                         1  (1); expected 0.0 (1e-05)
Initial search space (Z):                  1  [actual number of targets]
Domain search space  (domZ):               0  [number of targets reported over threshold]
# CPU time: 28.32u 0.40s 00:00:28.72 Elapsed: 00:00:28.73
# Mc/sec: 177.81
//
[ok]
mpiuser@mpi1:~$ mpirun -np 2 --hostfile .mpi_hostfile hmmsearch -E 0.000001 --noali --tblout tbl --mpi mgescan/CR1.en.hmm3 mgescan/Drosophila_melanogaster.BDGP5.dna.chromosome.2L.fa
# hmmsearch :: search profile(s) against a sequence database
# HMMER 3.1b1 (May 2013); http://hmmer.org/
# Copyright (C) 2013 Howard Hughes Medical Institute.
# Freely distributed under the GNU General Public License (GPLv3).
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# query HMM file:                  mgescan/CR1.en.hmm3
# target sequence database:        mgescan/Drosophila_melanogaster.BDGP5.dna.chromosome.2L.fa
# per-seq hits tabular output:     tbl
# show alignments in output:       no
# sequence reporting threshold:    E-value <= 1e-06
# MPI:                             on
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Query:       CR1.en  [M=222]
Scores for complete sequences (score includes all domains):
   --- full sequence ---   --- best 1 domain ---    -#dom-
    E-value  score  bias    E-value  score  bias    exp  N  Sequence Description
    ------- ------ -----    ------- ------ -----   ---- --  -------- -----------

   [No hits detected that satisfy reporting thresholds]


Domain annotation for each sequence:

   [No targets detected that satisfy reporting thresholds]


Internal pipeline statistics summary:
-------------------------------------
Query model(s):                              1  (222 nodes)
Target sequences:                            1  (23011544 residues searched)
Passed MSV filter:                         1  (1); expected 0.0 (0.02)
Passed bias filter:                        1  (1); expected 0.0 (0.02)
Passed Vit filter:                         1  (1); expected 0.0 (0.001)
Passed Fwd filter:                         1  (1); expected 0.0 (1e-05)
Initial search space (Z):                  1  [actual number of targets]
Domain search space  (domZ):               0  [number of targets reported over threshold]
# CPU time: 11.86u 17.42s 00:00:29.28 Elapsed: 00:00:29.29
# Mc/sec: 174.41
```
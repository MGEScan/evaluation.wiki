Metric
-------

* time: end - start
* input file size
* server cpu
* memory
* hmm version
* file system?
* Run 3 times and get average
* sequential/parallel execution

Environment
------------

* four input genomes: /nobackup/
* MGEScan 1
* MGEScan 2
* outputs: /nobackup/test-results/mgescan1
* outputs: /nobackup/test-results/mgescan2

Results
--------
* [hmmsearch2](hmmsearch2) 137 secs
* [hmmsearch3](hmmsearch3) 22 secs
* [hmmsearch3 at Darwin](hmmsearch3_darwin) 20 secs

MPI Test
--------
* [chr2L.fa](chr2l_mpi) - single node: 28 secs
* chr2L.fa - 2 mpi nodes: 29 secs

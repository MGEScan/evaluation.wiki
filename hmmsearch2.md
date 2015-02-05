```
$ perf stat hmmsearch -E 0.00001 --cpu 24 /u/lee212/retrotminer/MGEScan_nonLTR_v2/pHMM/ebi_ds36752_seq.hmm output/f/chr2L.fa.pep > hmm232_chr2L_ds36752.output

 Performance counter stats for 'hmmsearch -E 0.00001 --cpu 24 /u/lee212/retrotminer/MGEScan_nonLTR_v2/pHMM/ebi_ds36752_seq.hmm output/f/chr2L.fa.pep':

     409324.301358 task-clock                #    2.987 CPUs utilized
               654 context-switches          #    0.002 K/sec
               723 cpu-migrations            #    0.002 K/sec
           105,799 page-faults               #    0.258 K/sec
 1,186,597,285,940 cycles                    #    2.899 GHz                     [83.33%]
   548,689,738,952 stalled-cycles-frontend   #   46.24% frontend cycles idle    [83.33%]
   152,568,347,438 stalled-cycles-backend    #   12.86% backend  cycles idle    [66.67%]
 1,323,755,179,758 instructions              #    1.12  insns per cycle
                                             #    0.41  stalled cycles per insn [83.34%]
   159,652,315,467 branches                  #  390.039 M/sec                   [83.33%]
    13,825,228,161 branch-misses             #    8.66% of all branches         [83.33%]

     137.035065215 seconds time elapsed
```
```
[ok]

 Performance counter stats for 'hmmsearch -E 0.00001 --noali --domtblout tbl /u/lee212/github/mgescan/mgescan/nonltr/pHMM/ebi_ds36752_seq.hmm3 /u/lee212/retrotminer/MGEScan_nonLTR_v2/output/f/chr2L.fa.pep':

      59006.026427 task-clock                #    2.924 CPUs utilized
             1,041 context-switches          #    0.018 K/sec
               608 cpu-migrations            #    0.010 K/sec
            44,497 page-faults               #    0.754 K/sec
   182,752,064,911 cycles                    #    3.097 GHz                     [83.34%]
    83,696,891,115 stalled-cycles-frontend   #   45.80% frontend cycles idle    [83.33%]
    24,164,733,034 stalled-cycles-backend    #   13.22% backend  cycles idle    [66.67%]
   365,597,769,704 instructions              #    2.00  insns per cycle
                                             #    0.23  stalled cycles per insn [83.33%]
    29,422,899,308 branches                  #  498.642 M/sec                   [83.33%]
       257,542,751 branch-misses             #    0.88% of all branches         [83.34%]

      20.179905595 seconds time elapsed
```
```
Internal pipeline statistics summary:
-------------------------------------
Query model(s):                              1  (437 nodes)
Target sequences:                            3  (23011542 residues searched)
Passed MSV filter:                         3  (1); expected 0.1 (0.02)
Passed bias filter:                        3  (1); expected 0.1 (0.02)
Passed Vit filter:                         3  (1); expected 0.0 (0.001)
Passed Fwd filter:                         3  (1); expected 0.0 (1e-05)
Initial search space (Z):                  3  [actual number of targets]
Domain search space  (domZ):               3  [number of targets reported over threshold]
# CPU time: 63.73u 1.08s 00:01:04.81 Elapsed: 00:00:22.21
# Mc/sec: 452.77
//
[ok]

 Performance counter stats for 'hmmsearch -E 0.00001 --noali --domtblout tbl /u/lee212/github/mgescan/mgescan/nonltr/pHMM/ebi_ds36752_seq.hmm3 /u/lee212/retrotminer/MGEScan_nonLTR_v2/output/f/chr2L.fa.pep':

      64897.602307 task-clock                #    2.910 CPUs utilized
               480 context-switches          #    0.007 K/sec
               604 cpu-migrations            #    0.009 K/sec
           480,690 page-faults               #    0.007 M/sec
   183,903,831,353 cycles                    #    2.834 GHz                     [83.34%]
    55,034,290,717 stalled-cycles-frontend   #   29.93% frontend cycles idle    [83.33%]
    18,275,625,421 stalled-cycles-backend    #    9.94% backend  cycles idle    [66.67%]
   366,746,900,565 instructions              #    1.99  insns per cycle
                                             #    0.15  stalled cycles per insn [83.33%]
    29,622,695,096 branches                  #  456.453 M/sec                   [83.33%]
       257,470,125 branch-misses             #    0.87% of all branches         [83.33%]

      22.302218707 seconds time elapsed

```
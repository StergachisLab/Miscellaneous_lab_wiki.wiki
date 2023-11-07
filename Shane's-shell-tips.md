# .bashrc tips found in ~sjn/.bashrc
```
sc() {
  params=""
  if (( $# != 0 )); then
    params="$@"
  fi
  squeue $params -o '%.8u %.2t %.6C %R' --noheader --array | awk -v me=`whoami` 'BEGIN {mecntr=0;waitcntr=0;allwaitcntr=0;smartcntr=0;neversatisfiedcntr=0;allsmartcntr=0;allneversatisfiedcntr=0;allnum=0} {num=$3; allnum+=num; if ($2~/R/) {  } if ($2 ~/PD/) {allwaitcntr+=num; if ($4~/Dependency/ || $4~/JobHeld/) allsmartcntr+=num; if ($4~/DependencyNeverSatisfied/) allneversatisfiedcntr+=num; } if ($1 == me) { mecntr+=num; if ($2~/PD/) {waitcntr+=num; if ($4~/Dependency/ || $4~/JobHeldUser/) smartcntr+=num; if ($4~/DependencyNeverSatisfied/) neversatisfiedcntr+=num; } } } END { print " All Jobs: " allnum; print "   Running: " allnum-allwaitcntr; print "   Waiting: " allwaitcntr; print "      Resource: " allwaitcntr-allsmartcntr; print "      Designed: " allsmartcntr; print "      Orphaned: " allneversatisfiedcntr; print " My Jobs: " mecntr; print "   Running: " mecntr-waitcntr; print "   Waiting: " waitcntr; print "      Resource: " waitcntr-smartcntr; print "      Designed: " smartcntr; print "      Orphaned: " neversatisfiedcntr; }' &&  date;
}

sc0() { sc -p compute -A stergachislab; }
sc1() { sc -p compute-ultramem -A stergachislab; }
sc2() { sc -p ckpt; }
```

## cluster-wide
\> sc2

![sc-all](https://user-images.githubusercontent.com/3394262/190870106-042d4cc2-0e31-47ba-8819-41e16d3da9d4.png)


## specific to the compute partition of our lab
\> sc0

![sc-compute](https://user-images.githubusercontent.com/3394262/190870114-4ce3d05a-3f42-499e-b111-c058f0cdaf8c.png)

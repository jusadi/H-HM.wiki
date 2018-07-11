Location of files:

capped1 and capped2 are in MW:.../jusadi/C55

    concat: MW:.../jusadi/C55/concat --> ./concat.sh (optional: update NPT)

capped3 is in BG:../capped_replicas

    concat: BG:../capped_replicas/concat --> ./concat.sh (optional: update NPT)

uncapped1, uncapped2, and uncapped3 in BG:.../fixed_HMMM

    concat: BG:../fixed_HMMM/concat/ --> ./concat.sh



Assembling files:

Move concatenated trajectories from beagle to midway with ../move_C55.sh

(optional) Collect capped1 and capped2 to presentation folder with `cp ../C55/concat/*dcd ./`


Making files pretty:

TODO: make script to 1) extract protein, and 2) wrap, all proteins

Transfer to computer, then run C55_analysis.R
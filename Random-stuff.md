/home/m/mchakrav/patelmo6/scratch/nih_qc.sh

To run script, you need to give the script the image and label files, as well as your slice selection as input:


./nih_qc.sh image.mnc label.mnc --a ax_start ax_end --s sag_start sag_end --c cor_start cor_end


And so, an example command to run script could be
./nih_qc.sh 1467_t1.mnc (from input/subjects/brains folder) 1467_t1_extracted_labels.mnc (from fusion/majority_vote folder) --a 22 106 --s 82 166 --c 82 166


which should create 1467_t1_qc.png


#spit out the commands that you will run, presence of echo means nothing is actually run here



gpc-f104n084-ib0-$ for file in ../input/subjects/brains/*mnc; do echo ./nih_qc.sh $file ../output/fusion/majority_vote/$(basename $file .mnc)_labels.mnc --a 80 140 --s 90 150 --c 110 170; done


#remove echo, run commands
gpc-f104n084-ib0-$ for file in ../../../*mnc; do ./nih_qc.sh $file ../output/fusion/majority_vote/$(basename $file .mnc)_labels.mnc --a 80 140 --s 90 150 --c 110 170; done


for file in input/subjects/*mnc; do echo ./nih_qc.sh $file output/fusion/majority_vote/$(basename $file .mnc)_labels.mnc -a x x -s x x -c x x; done > qcjoblist


source ~/MAGeTbrain/bin/activate


qbatch qcjoblist 50 4:00:00


Loading Minc-tools 
Export path=<folder>:$PATH
Source file with .sh


display command: Display <image> -label <path to label file>
source sh script


Start
 a 80 140 --s 90 150 --c 110 170; done


BATCH1

SUBCORTICAL


QC slice range for subcortical scans

a 40 100         s 90 150         c 110 170


HCAM


QC slice no C
--a 0 120  --s 60 180 --c 90 150

—a 46 86

for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labels_hc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done

8/2 — 135 - 105



BATCH1 with C


QC slice range subcortical scans ending in -c potentially

a  100  160              s 90 150      c 30 90 

hcam w/ c 8/01 — 50 75

QC slice with C

a 80 200 s 60 180 c 30 90








## 12/4 do range that hands labels
for slice in $(seq $c1 2 $c2); do  mincpik -coronal -image_range 0 100 -slice $slice $img $temp/"$base"_cor_"$slice".png; done
this is for the coronal section
range needs to be the same as in the other two.  right now seq $s1 2 $s1 means take a picture with 2 slices inbetween.  range is 120 so takes 60 slices
change range to 1 so adjust range to 60




BATCH2 (1 C)


SUBCOR


--a 30 100    --s 90 160   --c 95 165 


HCAM
a 0 100 s 80 180 c 40 140

subcor combined 

95 145

C
SUBCOR



HCAM










BATCH3


SUBC
--a 30 100   --s 90 160  ---c 90 160


HCAM


--a 20 110 s 80 170  c 50 140

for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labels_hc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done

for combined with more accurate hcam
			—c 145




BATCH4 


SUBCORT
--a 30 100  --s 90 160  --c 86 156


HCAM
a 0 110    s 70 180 c 40 150



## 8/2
subcort 50 75
hcam 110 140

NOTE some here are too dark adjust image_range to 0 25 to make brighter

for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labelshc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done



BATCH5


SUBCORT
--a 30 100   ---s 90 160  --c 90 160




HCAM


--a 0 120   --s 60 180    --c 40 160

—a 10 110    —s 70 170   — 100 150


* 8/2

subcort  —a 45 75

hcam   —c 120 140


Batch 6

everything

—-a 10 110 —s 80 180  —c 95 145



Text of nih_qc.sh


#!/bin/bash


temp=$(mktemp -d)
#temp="tmpdir"
img="$1"
lb="$2"
a1="$4"
a2="$5"
s1="$7"
s2="$8"
c1="${10}"
c2="${11}"
base=$(basename $img .mnc)


# $temp


for slice in $(seq $a1 2 $a2); do  mincpik -axial -image_range 0 100 -slice $slice $img $temp/"$base"_ax_"$slice".png; done
for slice in $(seq $s1 2 $s2); do  mincpik -sagittal -image_range 0 100 -slice $slice $img $temp/"$base"_sag_"$slice".png; done
for slice in $(seq $c1 2 $c2); do  mincpik -coronal -image_range 0 100 -slice $slice $img $temp/"$base"_cor_"$slice".png; done


#/home/m/mchakrav/patelmo6/bin/labels_colors.map


for slice in $(seq $a1 2 $a2); do  mincpik -axial -slice $slice -lookup "-discrete -lookup_table /home/m/mchakrav/patelmo6/bin/labels_colors.map" $lb $temp/"$base"_ax_"$slice"_labels.png; done
for slice in $(seq $s1 2 $s2); do  mincpik -sagittal -slice $slice -lookup "-discrete -lookup_table /home/m/mchakrav/patelmo6/bin/labels_colors.map" $lb $temp/"$base"_sag_"$slice"_labels.png; done
for slice in $(seq $c1 2 $c2); do  mincpik -coronal -slice $slice -lookup "-discrete -lookup_table /home/m/mchakrav/patelmo6/bin/labels_colors.map" $lb $temp/"$base"_cor_"$slice"_labels.png; done


#composite -gravity south -tile axial/labels/nih_chp_00007_t1_20_labels.png axial/images/nih_chp_00007_t1_20.png axial/labels/nih_chp_00007_t1_20_labels.png axial/overlay/nih_chp_00007_t1_20_overlay.png


for slice in $(seq $a1 2 $a2); do  composite -gravity south -tile $temp/"$base"_ax_"$slice"_labels.png $temp/"$base"_ax_"$slice".png $temp/"$base"_ax_"$slice"_labels.png $temp/"$base"_ax_"$slice"_overlay.png; done
for slice in $(seq $s1 2 $s2); do  composite -gravity south -tile $temp/"$base"_sag_"$slice"_labels.png $temp/"$base"_sag_"$slice".png $temp/"$base"_sag_"$slice"_labels.png $temp/"$base"_sag_"$slice"_overlay.png; done
for slice in $(seq $c1 2 $c2); do  composite -gravity south -tile $temp/"$base"_cor_"$slice"_labels.png $temp/"$base"_cor_"$slice".png $temp/"$base"_cor_"$slice"_labels.png $temp/"$base"_cor_"$slice"_overlay.png; done


#axial montage
ind=0
declare -a ax_array
declare -a sag_array
declare -a cor_array
#for slice in $(seq $a1 2 $a2); do ind=$[$ind+1];  $ind; array[$ind]='hi_'$ind; done


for slice in $(seq $a1 2 $a2); do ax_array[$ind]="$temp/"$base"_ax_"$slice".png $temp/"$base"_ax_"$slice"_overlay.png"; ind=$[$ind+1];done


ind=0
for slice in $(seq $s1 2 $s2); do sag_array[$ind]="$temp/"$base"_sag_"$slice".png $temp/"$base"_sag_"$slice"_overlay.png"; ind=$[$ind+1];done


ind=0
for slice in $(seq $c1 2 $c2); do cor_array[$ind]="$temp/"$base"_cor_"$slice".png $temp/"$base"_cor_"$slice"_overlay.png"; ind=$[$ind+1];done
#wholething=${array[@]}


echo ${ax_array[@]}
echo ${sag_array[@]}
echo ${cor_array[@]}


rowlength=$((((($a2-$a1)/2)+1)*2))




montage -geometry 350x350 -tile "$rowlength"x3 ${ax_array[@]} ${sag_array[@]} ${cor_array[@]} "$base"_qc.png


rm -rf $temp
# $a
# $b
# $c
#if [ "$c" == "" ]; then
#       printf "HASHTAGNOPE"
#        printf "\n"
#else
#       printf "HASHTAGDOPE"
#       printf "\n"
#fi


~
~
~
~
(END) 










Troubleshooting CIVET 1.1.12 Volume Issues


For runs with PVE correction


/home/m/mchakrav/patelmo6/label_vols_V nih_chp_00649_pve_classify.mnc






Move and rename multiple files

mcp '/home/user/*/*/Load.bdf' '#1_#2_Load.bdf'



/home/m/mchakrav/patelmo6/bin/autocrop+ - need to add to path OR need a copy in every folder that you run nih_qc.sh in

e.g. store autocrop+ in ~/bin, then 
export PATH=~/bin/:$PATH

/home/m/mchakrav/patelmo6/bin/labels_colors.map - store this somewhere on your computer, then edit lines 23-25 in nih_qc.sh so that your version of the script points to that file


dark: 2229, 4249, 5324




BUILDING CSV’s from OUTPUT

MAGeT 
Load Minc-toolkit first for both!
HCAM — easy.  run script to create CSV. collect_Final_volumes_Jan2015.pl script in project folder.

SUBCORT — harder:  

for file in ../../*.mnc; do ./nih_qc.sh ../../../../MAGeT-subcort/input/subjects/brains/$(basename $file _labels_hc_stri_thal.mnc).mnc $file --a 0 120 --s 60 180 --c 50 170; done

c_t1.n4correct.beastextract_labels_hc_stri_thal.mnc


### 12/4 better scripts for extracting volumes
for file in classify/*cls_clean.mnc; do mincresample -transform transforms/linear/$(basename $file cls_clean.mnc)t1_tal.xfm -invert $file $(basename $file cls_clean)_nativespace.mnc
# then run labelvols


RAIHAAN 11/17:

For the cerebellum/hcam labels the dummy subcortical labels are 50:52 and 150:152 below is how you get rid of them
# getting rid of labels

minclookup -discrete -lut_string "2 2;3 3;4 4;5 5;6 6;7 7;8 8;9 9;10 10;11 11;12 12;102 102;103 103;104 104;105 105;106 106;107 107;108 108;109 109;110 110;111 111;112 112;1 1;14 14;15 15;16 16;17 17;18 18;19 19;20 20;21 21;22 22;23 23;13 13;113 113;31 31;32 32;33 33;34 34;35 35;36 36;37 37;38 38;39 39;131 131;132 132;133 133;134 134;135 135;136 136;137 137;138 138;139 139;40 40;140 140;60 60;80 80" hcam/nih_chp_01973_t1.n4correct.beastextract_labels.mnc hcam/nih_chp_01973_t1.n4correct.beastextract_labels_nosubc.mnc 

combining labels (no need for basic subvert because we don’t need those labels)

Combining stratal sub fields and thalamic subfields

minccalc -expression A[0]+A[1] hcam/nih_chp_01973_t1.n4correct.beastextract_labels_nosubc.mnc stri/nih_chp_01973_t1.n4correct.beastextract_labels.mnc nih_chp_01973_t1.n4correct.beastextract_labels_hc_stri.mnc

minccalc -expression A[0]+A[1] nih_chp_01973_t1.n4correct.beastextract_labels_hc_stri.mnc thal/nih_chp_01973_t1.n4correct.beastextract_labels.mnc nih_chp_01973_t1.n4correct.beastextract_labels_hc_stri_thal.mnc

How to for loop this:

This is to check if we’re doing it right; for removing all dummy subcortical labels (use this for trying to do the hoc job)
for file in hcam/*mnc; do echo minclookup -discrete -lut_string \"2 2\; 3 3\; 4 4\; 5 5\; 6 6\; 7 7\; 8 8\; 9 9\; 10 10\; 11 11\; 12 12\; 102 102\; 103 103\; 104 104\; 105 105\; 106 106\; 107 107\; 108 108\; 109 109\; 110 110\; 111 111\; 112 112\; 1 1\; 14 14\; 15 15\; 16 16\; 17 17\; 18 18\; 19 19\; 20 20\; 21 21\; 22 22\; 23 23\; 13 13\; 113 113\; 31 31\; 32 32\; 33 33\; 34 34\; 35 35\; 36 36\; 37 37\; 38 38\; 39 39\; 131 131\; 132 132\; 133 133\; 134 134\; 135 135\; 136 136\; 137 137\; 138 138\; 139 139\; 40 40\; 140 140\; 60 60\; 80 80\" $file $(basename $file .mnc)_nosubc.mnc; done

To run remove echo
for file in hcam/output/fusion/majority_vote/*mnc; do minclookup -discrete -lut_string "2 2; 3 3; 4 4; 5 5; 6 6; 7 7; 8 8; 9 9; 10 10; 11 11; 12 12; 102 102; 103 103; 104 104; 105 105; 106 106; 107 107; 108 108; 109 109; 110 110; 111 111; 112 112; 1 1; 14 14; 15 15; 16 16; 17 17; 18 18; 19 19; 20 20; 21 21; 22 22; 23 23; 13 13; 113 113; 31 31; 32 32; 33 33; 34 34; 35 35; 36 36; 37 37; 38 38; 39 39; 131 131; 132 132; 133 133; 134 134; 135 135; 136 136; 137 137; 138 138; 139 139; 40 40; 140 140; 60 60; 80 80" $file hcam/$(basename $file .mnc)_nosubc.mnc; done


For loop for making label files with all labels

for file in hcam/*_nosubc.mnc; do minccalc -expression A[0]+A[1]+A[2] $file stri/$(basename $file _nosubc.mnc).mnc thal/$(basename $file _nosubc.mnc).mnc $(basename $file _nosubc.mnc)_hc_stri_thal.mnc done



vote/$(basename $file .mnc)_labels.mnc -a x x -s x x -c x x; do





for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labelshc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done



### for all for loops

do carrot after done to new file name


for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labelshc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done

for file in *mnc; do ./nih_qc.sh ../batch1/MAGeT-subcort/input/subjects/brains/$(basename $file _labelshc_stri_thal.mnc).mnc $file --a 60 180 --s 60 180 --c 0 120; done

a 60 180 s 60 180 c 0 120

civet volume thing

for file in cls/*mnc; do minc resample -transform transforms/$(basename $file cls_clean.mnc)-ti_tal.xfm -invert %file $(basename cls_clean.mnc)_native_space; done



FOR CIVET volumes

1-csf
2-gm
3-wm







Civet vols:

for file in classify/*cls_clean.mnc; do mine resample -transform transforms/linear/$(baseman $file cls_clean.mnc)t1_tal.xfm -invert $file $(baseman ls_clean)_nativespace.mnc



NOTE:

LIV’s data set was made in MS so to get rid of it read the CSV in VIM and enter :%s/<Ctrl-V><Ctrl-M>/\r/g

http://stackoverflow.com/questions/811193/how-to-convert-the-m-linebreak-to-normal-linebreak-in-a-file-opened-in-vim

also has no notation for which files are labeled C that is appended.


load mind-tools

NIH CIVET MATCHED OUTPUT IN NV_CLSP
NV_LIV.csv 1285 scans in total in clsp folder.


CIVET TISSUE VOLUMES INSTRUCTIONS
MAKE SEPARATE FOLDERS FOR

CLASSIFY_CLEAN
—cp */classify/*cls_clean.mnc

NATIVE_IMAGES
cp */native/*t1.mnc n_image/cp * 

TRANSFORMS
cp */transforms/linear/*_t1_tal.xfm transforms 

NATIVE SPACE
cp */classify/*cls_clean.mnc classify_clean/; cp */native/*t1.mnc n_images/; */transforms/linear/*_t1_tal.xfm transforms/



for file in classify_clean/*cls_clean.mnc; do echo mincresample -transform transforms/$(basename $file cls_clean.mnc)t1_tal.xfm -invert -like native_images/$(basename $file cls_clean.mnc)t1.mnc $file native_space/$(basename $file cls_clean.mnc)_nativespace.mnc; done > commands_resampl_cls

##NEW TEMPLATE
for file in classify_clean/*cls_clean.mnc; do echo mincresample -transform transforms/$(basename $file cls_clean.mnc)t1_tal.xfm -invert -like n_images/$(basename $file cls_clean.mnc)t1.mnc $file n_space/$(basename $file cls_clean.mnc)nativespace.mnc; done > commands_resampl_cls_nih_civet2

for file in classify_clean/*cls_clean.mnc; do echo mincresample -transform transforms/$(basename $file cls_clean.mnc)t1_tal.xfm -invert -like n_images/$(basename $file cls_clean.mnc)t1.mnc $file n_space/$(basename $file cls_clean.mnc)nativespace.mnc; done > commands_resampl_cls_nih_civet3

parallel -j 2 < commands_resample_cls

how to move files/folders by CSV
remove ^M from cvs 
:%s/<Ctrl-V><Ctrl-M>/\r/g


while read line; do echo cp $line NV_clasp; done < NV_mask.csv

smb://helixdrive.nih.gov/Chpvol








igraph r package
network x package in python
brain connectivity toolbox
hubness clustering modularity — good measures






TEMPLATE SELECTION:

Populating input

comment out 396 and 416

1) I put all the images into templates/brains (max of 200)
2) put 1 image in subjects/brains folder / if commented out won’t make a difference how many are in the subjects brains folder
3) after run then go to registrations/templatelibary/ there will be a folder for each atlas and in each folder one folder for each brain and then the outputs will be a transformation
4) /scratch/m/mchakrav/patelmo6/generate-template-label-jobs-morph.sh — This script is in my home.  Run in project directory. Generates 2a_template_labels_jobs
5)qbatch 2a_template_labels_jobs 100 1:30:00
6)in output will be labels folder with folders for each atlases and then in each folder is the brain registration in each folder will be a labels.mc file
7)look at label: images are in modelspace.  in output/modelspace/templates and then one mmc file for modelspace.  visualize the image as the mmc in     
8) goal is 21 good brains.  Put native space brains into template folder.  So the same files that go into subject/brain go into templates brains.

Qbatch notes:
-qsub is the thing to look up for submission
-qbatch takes text(commands) and parcellates it in the right way
in maget project folder hit ls -a to look at the hidden scripts as a note hit vim to look at one.  



R in HPC


How to Make annoying excel pointer files for SA/Displacement stuff

set path to files from ~/ in first cell
then maskid for folder
then rest of file name for thing of interest like 
/surfaces/nih_chp_
then maskid again
then name of file
_mid_surface_rsl_right_native_area_40mm.txt
formula = CELL&TEXT(CELL, “000000” (which is equal to number of numbers))&CELL&TEXT(CELL,
“00000”)&CELL

Subcort vertex to total requirements for cross sectional in philly sex diff and model check — 43.6GB (50min)

MORE ON R

Upload data as csv to helix
80k matrix file has one extra line for subjects as first column.  quasi header

remove with sed -i ‘1d’ filename.cv
now split 80k rows into chunks with split command
split --suffix-length=4 --numeric-suffixes --lines=12 civet.csv output/

bunch of outputs in output file with no suffix; now need to rename
for i in *; do move “$i” “$i.csv”;done

R —quiet (suppress welcome info in output file)

df = read.table(args[1], header=TRUE)
write.table(df_out, file=opt$out, row.names=FALSE)

Making swarm file
for i in b_output/*; do echo "Rscript prolife.R d.Rdata $i $(basename $i .csv).Rdata”; done
makes list of Rscript commands for swarm including i in wrapping folder

swarm defaults -g (#of gigabytes) -t (threads or cpus per command) — -time day-00:00:00

swarm --partition nimh,b1,norm --threads-per-process 16 --gb-per-process 120 --module R --logdir errors --file bvrb.swarm

job details

comparing sex models ~ 85 gigs and an hour at 8 cpus
comparing magic v base ~ 89 gigs and 25 min at 16 cpus

compiling bvrb pvalues 5Hr 20min aboud 4.5GB

ssh into cluster with X-11 set up —> ssh -XY

-making collection of vorn blur files in bv3 in nigh_subcort_sa for NIHusing:find ../../../bv1/scinet/batch1/subcort/striatum_right/ ../../../bv1/scinet/batch2/subcort/striatum_right/ ../../../bv1/scinet/batch3/subcort/striatum_right/ ../../../bv1/scinet/batch4/maget_subcort/output/striatum_right/ ../../../bv1/scinet/batch5/maget_subcort/output/striatum_right/ -iname "*5mm_blur.txt" -exec cp {} striatum_right/ \;



renaming a bunch of file 
for filename in *foo*; do mv "$filename" "${filename//foo/bar}"; done




For replacing string within files
grep -rl matchstring somedir/ | xargs sed -i 's/string1/string2/g'

http://www.peteryu.ca/tutorials/shellscripting/batch_rename

sed -i '' 's/amy/gp/g' gp.nih.viz.R 
replacing string in file iwht another string

for purge update scent
find /scratch/m/mchakrav/araz/*mnc -print0 | xargs -0 touch

merMod learning

to get structure use r command slotNames()
to look at components do merMod object followed by @ so vb[[1]]@


remove quotes

 $ sed 's/\"//g' 

minimum p value to survive for correction over 81924 cases ~.0000006 or 6e-7
would need PBmodcomp with nsim of at least 10000000 or 1700000 to get 5.8e7


1. merge all PETs and MRI-related folders corresponding to the same subjects.

2. Batch-rename files to fulfill the BIDS format 
for d in *; do
[ -d "$d" ] || continue
[[ "$d" =~ ^[0-9]+$ ]] || continue
mv -- "$d" "sub-$d"
done

3. batch rename the subfolders within each subject folder/ 

bidsmapper \
  /home/jovyan/neurodesktop-storage/data \
  /home/jovyan/neurodesktop-storage/mri_old


bidscoiner \
  /home/jovyan/neurodesktop-storage/data/ \
  /home/jovyan/neurodesktop-storage/mri_old

0. module load bidscoin/4.6.2  


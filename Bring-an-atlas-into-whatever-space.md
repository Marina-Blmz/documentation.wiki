recipe #1 (if you don't have anatomy).

Ingredients:
1. Atlas image (with labels)
2. Template

Tools:
ANTs

Step1. 
  antsRegistrationSyN.sh -d 3 -f PET.nii -m atlas.nii -o atlas_to_template_ -t a -j 1 -p f 

Step2. 
  antsApplyTransforms -d 3 -i atlas.nii  -o atlas_on_mni_template.nii.gz -t atlas_to_template_0GenericAffine.mat -n GenericLabel --verbose -r PET.nii

for some reason, all label with have -1 to their value. so do:
fslmaths atlas_on_mni_template.nii.gz -add 1 atlas_on_mni_template.nii.gz
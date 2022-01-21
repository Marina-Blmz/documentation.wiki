1. create bash file with the following command:

`#! /bin/bash`
`INPUTDIR=/{your working directory}/`
`echo antsMultivariateTemplateConstruction2.sh \`
        `-d 3 \`
        `-o t_ \`
        `-i 4 \`
        `-g 0.25 \`
        `-c 1 \`
        `-k 1 \`
        `-w 1 \`
        `-r 1 \`
        `-m CC \`
        `-t SyN \`
        `-a 1 \`
        `-n 0 \`
        `-y 0 \`
        `${INPUTDIR}/*.nii >command.txt`

2. run the command and create the next bash file with jobs to submit to the server.
it should be something like this:

`#!/bin/bash`

 `# INFO: MB_001`
 `# Activity: template creation`
 `export wdir='/{your working directory}/'`
 `cd $wdir`

`{paste your command.txt content from the previous step}`

`OUT=$?`
`if [ $OUT -eq 0 ];then`
        `echo "######## Finished #########"`
        `# cleanup tmp files and tar results?`
`else`
        `# if you end up here something did not work`
        `echo "Something went wrong!!"`
        `exit 10`
`fi`

3. submit to the cluster:
`qsub -q matlab.q -e /{your working directory}/error.txt -o /{your working directory}/output.txt /{your working directory}/template_construction_jobs.sh`

4. register your template into to the mni-space (for example by using avg152T1.nii template from spm-utils)
`antsRegistrationSyN.sh -d 3 -f avg152T1.nii -m {your_template} -o template_to_mni_ -t a -j 1 -p f`

5.   Apply the affine transformations garnered from previous step to the template (?):
`antsApplyTransforms -d 3 -i {your_template} -o {your_template_in_mni} -t template_to_mni_0GenericAffine.mat -n BSpline --verbose -r PET.nii`

6. smooth with kernel 8



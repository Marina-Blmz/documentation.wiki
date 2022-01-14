1. create bash file with the following command:

`
#! /bin/bash

INPUTDIR=/{your working directory}/

echo antsMultivariateTemplateConstruction2.sh \
        -d 3 \
        -o t_ \
        -i 4 \
        -g 0.25 \
        -c 1 \
        -k 1 \
        -w 1 \
        -r 1 \
        -m CC \
        -t SyN \
        -a 1 \
        -n 0 \
        -y 0 \
        ${INPUTDIR}/*.nii >command.txt
`
2. run the command and create the next bash file with jobs to submit to the server.
it should be like this:
`!/bin/bash

 # INFO: MB_001
 # Activity: template creation
export wdir='/{your working directory}/'
cd $wdir

{paste your command.txt content from the previous}

OUT=$?
if [ $OUT -eq 0 ];then
        echo "######## Finished #########"
        # cleanup tmp files and tar results?
else
        # if you end up here something did not work
        echo "Something went wrong!!"
        exit 10
fi
`

3. submit to the cluster:
qsub -q matlab.q -e /{your working directory}/error.txt -o /{your working directory}/output.txt /{your working directory}/template_construction_jobs.sh

`qsub -q matlab.q -e /{your working directory}/error.txt -o /{your working directory}/output.txt /{your working directory}/template_construction_jobs.sh`

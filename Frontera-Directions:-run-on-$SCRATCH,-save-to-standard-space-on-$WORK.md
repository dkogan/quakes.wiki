Directions for Rob and all: How to set up and run a job on frontera using $SCRATCH

General:
https://frontera-portal.tacc.utexas.edu/guides/getting-started/ has helpful stuff;
https://frontera-portal.tacc.utexas.edu/user-guide/citizenship/ indicates the system staff wants compute node jobs to access all data on the SCRATCH file system, to avoid stressing the shared filesystems.  They indicate we set up files on $WORK, copy everything to $SCRATCH for the run, and copy the results back from $SCRATCH to $WORK.  ($SCRATCH is volatile, $WORK is enduring).

Synopsis: we’re going to set up a project file in a base directory on the $WORK disk.  Then we will run a master script with arguments, which will submit a batch script that sets up the p4d environment and runs a pix4d script that invokes the license and runs the p4dengine (headless) pix4d work on a compute node.  The results will be copied (at the end of the batch script) to the 
<
NOTE: if you invoke sbatch, and the system quickly responds with Public key file does not have the proper permission!, the fix is: 
1.	Remove your home .ssh directory
2.	Logout
3.	Login (will recreate .ssh).
>
Setting the run base directory

I’m making a convention that each of your runs begins with a project file and a lightly customized batch file in a base directory in the $WORK disk area, and that all of these base directories are in a subdirectory called p4dRuns.  

For the example below that is the directory
$WORK/p4dRuns/testR3, for me equivalent to /work2/06612/jwparke4/frontera/p4dRuns/testR3, which I’ll refer to as $BASE.  It contains initially the files fP4.sb (the lightly customized batch script), and a copy of the project file from a JPL machine, in this case RobTrack2_cam68_v4.p4d.  Images are required to reside on the system, at present in an image directory somewhere in the $WORK tree.  

The compute node will access copies of the project and images in a scratch disk area.  When the compute node completes the batch job successfully the results are copied into $BASE/fromScratch.

Using masterP4.py for reprocessing a run from a JPL machine

A reprocessing run requires a project file <tag>.p4d, a directory of images, and a batch script. 

To manage the copy to SCRATCH, the batch run and the results, I have a script ~jwparke4/bin/masterP4.py 
that expects files to be in a setup area at
/work2/06612/<user>/frontera/p4dRuns/<projDir> (see example below).  In what follows I will refer to this as $BASE. For the typical reprocessing example below, we use the -i, -l, and -f options; the -f option signals we are reprocessing. A helpful description may be found by invoking
$ ~jwparke4/bin/masterP4.py -h
masterP4.py: 
NAME
   masterP4.py -- 
       Runs job on parallel node via sbatch with given job name.
       Arranges for all processing files to reside on $SCRATCH.

SYNOPSIS
   masterP4.py -i <imageDir>  -l <projectTag> [-f p4dFile] [-s <sbatchScript>] [-r <projectScript>] [-o <outFile>] [-e envScript] 

   eg
$ masterP4.py -i /work2/06612/jwparke4/frontera/images/2021-05-10--sar-fusion-grand-canyon/batch2-converted/cam330068 -l testRZ -f RobTrack2_cam68_v4.p4d 

ARGUMENTS
p4dFile: if -f is used this is a reprocess run using this p4dFile: assumed in $BASE
   --therefore must be supplied as simple filename, not path.
sbatchScript: a bash script with sbatch directives, such as p4d.sb (in ~/bin)
jobName: supply a name for this run, like PN1tst
    becomes directory name for project and reporting name for batch job
projectScript: a python script with p4dEngine API calls, eg runP4Dproj.py (~/bin/)j; default is dima's pix4d.py (NOTE may be hardwired in sb script: I need to
revise to pass variable).
imageDir: full path to the directory containing images, all will be used.

DESCRIPTION
   Supports both image-only and reprocessed projects.
   Verifies that image directory exists.
   Verifies existance of baseDir, envScript,projectScript, sbatchScript.
   If reprocessing, verifies *.p4d project file exists.

   Moves project and images to scratch area (SCRBASE).
   Images will reside in $SCRBASE/images
   Original image path recorded as symlink $SCRBASE/imageSrc
   Re-creates scratch m*.p4d file, substituting scratch image path

   Executes 
   $ sbatch ~/bin/<sbatchScript>
   with jobName set as special environment variable SBATCH_JOB_NAME
     recognized by sbatch.

   All executables and images copied to $SCRATCH, 
     sbatchScript will copy results back to $WORK/p4dRuns

  for help use --help


Image files can be somewhere else, in some known directory on /work2, call that $imagePath. The images must be the same ones in the prior run that produced the <tag>.p4d file.

 

Editing the fP4.sb slurm batch submission script, 
invoked by masterP4.py
The batch control file by default is  named $BASE/fP4.sb; the one I’m currently using for <150 image jobs has contents
#!/bin/bash
### fP4.sb: run the SN job in a local ($SCRATCH) directory.
# Intended to be called from python script that does setenv SBATCH_JOB_NAME xxx
# This job runs on 1 node. Pix4d uses all available threads.
# Currently limits job to 2 hours.

#SBATCH -o dev_job.o%j    # Name of stdout output file
#SBATCH -e dev_job.o%j    # Name of stderr output file
#SBATCH -p development    # Queue name
#SBATCH -N 1              # Total number of nodes requested
#SBATCH -n 1              # Tasks count
#SBATCH -c 56 		  # cpus per task
#SBATCH -t 2:00:00        # Run time (hh:mm:ss)
#SBATCH -A QUAKES         # Chargeable group name

# Begin computing with python script.  
rm -f $LOG
# ~jwparke4/bin/run56 is same as ~dkogan/pix4d/run except OMP_NUM_THREADS is 56
# 
time zsh -f ~jwparke4/bin/run56 \
~dkogan/SV20190709/pix4d.py --workdir $SCRATCH/p4dRuns/${SBATCH_JOB_NAME} --reprocess --images ./images $PROJ > $LOG 

# Copy project to permanent directory
rm -Rf $SCRBASE/images
cp -Rfp $SCRBASE $WORK/p4dRuns/${SBATCH_JOB_NAME}/fromScratch
[EOF]

For larger jobs I use the  “small” queue, so I swap in the following lines for their similar ones from the original
:
#SBATCH -o small_job.o%j    # Name of stdout output file
#SBATCH -e small_job.o%j    # Name of stderr output file
#SBATCH -p small    # Queue name
#SBATCH -t 2:00:00        # Run time (hh:mm:ss)

Details of queue limits are listed at https://frontera-portal.tacc.utexas.edu/user-guide/running/, 			Table 5. Frontera Production Queues

I was having a hard time getting this script to accept environment variables from the masterP4.py script: the trick is to use the construction
      sbatchCmd = "sbatch --export ALL  %s"%(sbatchScript)
      os.system(sbatchCmd)

Following the Example:

I’ve created /work2/06612/jwparke4/frontera/p4dRuns/testRZ
 With unmodified project file RobTrack2_cam68_v4.p4d and batch script fP4.sb. Images are in directory /work2/06612/jwparke4/frontera/images/2021-05-10--sar-fusion-grand-canyon/batch2-converted/cam330068.  So I invoke the batch job with copies to/from SCRATCH as:

/home1/06612/jwparke4/bin/masterP4.py -i /work2/06612/jwparke4/frontera/images/2021-05-10--sar-fusion-grand-canyon/batch2-converted/cam330068 -l testRZ -f RobTrack2_cam68_v4.p4d

This copies everything to /scratch1/06612/jwparke4/p4dRuns, modifies the project file (repointing the image paths to the created place on SCRATCH), submits the job to the development queue; it runs, but it’s not a great run, just a fast one I use to verify the mechanics. The batch job is submitted by masterP4.py to the queue via the Slurm sbatch command, masterP4.py.  This submission is asyncronous: control immediately returns to masterP4.py, which terminates.  The commands in f4P.sb are retained in the batch system until an opening is found, then the commands after the #SBATCH commands are given to a compute node for execution.  When the pix4d job is complete, the fP4.sb script copies the results back to the $WORK directory $BASE/fromScratch. 

Results:

In the directory $BASE, a file and a subdirectory have been added:
/work2/06612/jwparke4/frontera/p4dRuns/testR3
$ ls -lt
total 136
drwxr-x--- 3 jwparke4 G-822755   4096 Sep  1 20:00 fromScratch
-rw-r----- 1 jwparke4 G-822755    216 Sep  1 19:40 timeRecord.txt
-rwxr-x--- 1 jwparke4 G-822755   1232 Sep  1 19:18 fP4.sb
-rwxr-x--- 1 jwparke4 G-822755 123410 Sep  1 18:58 RobTrack2_cam68_v4.p4d

timeRecord.txt contains times reported by the masterP4.py script.  The image copy time is of some interest:
==><F'ra><==#jwparke4#76$ cat timeRecord.txt
TIMER:: 	Starting image directory copy:  0.2214665412902832
TIMER:: 	Completed image directory copy:  3.8053929805755615
TIMER:: 	 Making batch submission:  3.8117806911468506
TIMER:: 	 All done!:  4.341949462890625

fromScratch contains a copy of the scratch results files (not including the original images):

==><F'ra><==#jwparke4#79$ ls -lt
total 256
-rw-r----- 1 jwparke4 G-822755   3066 Sep  1 20:00 dev_job.o3479658
-rw-r----- 1 jwparke4 G-822755 118430 Sep  1 20:00 mRobTrack2_cam68_v4.p4d
drwxr-x--- 5 jwparke4 G-822755   4096 Sep  1 20:00 mRobTrack2_cam68_v4
-rw-r----- 1 jwparke4 G-822755     28 Sep  1 19:41 thisRun.log
-rw-r----- 1 jwparke4 G-822755    179 Sep  1 19:40 REDO.masterP4.txt
lrwxrwxrwx 1 jwparke4 G-822755    100 Sep  1 19:40 imageSrc -> /work2/06612/jwparke4/frontera/images/2021-05-10--sar-fusion-grand-canyon/batch2-converted/cam330068
-rw-r----- 1 jwparke4 G-822755 117159 Sep  1 19:40 mRobTrack2_cam68_v4.p4d.orig
-rwxr-x--- 1 jwparke4 G-822755   1232 Sep  1 19:40 fP4.sb

dev_job.o3479658 contains the stdout+stderr of the batch job.  Look here for errors.
mRobTrack2_cam68_v4.p4d.orig is a modified copy of the project file, repointed so the image paths refer to the copies on the scratch file.
mRobTrack2_cam68_v4.p4d is similar, but has been modified by the pix4d run.
thisRun.log reports from the pix4d.py script.
REDO.masterP4.txt preserves the original masterP4.py call with all its arguments.
imageSrc is a softlink to the original images directory
fP4.sb is a copy of the batch script used for this run.

The pix4d results are in the subdirectory
mRobTrack2_cam68_v4
==><F'ra><==#jwparke4#83$ ls -lt
total 1372
-rw-r----- 1 jwparke4 G-822755 1389115 Sep  1 20:00 mRobTrack2_cam68_v4.log
drwxr-x--- 3 jwparke4 G-822755    4096 Sep  1 20:00 2_densification
drwxr-x--- 3 jwparke4 G-822755    4096 Sep  1 20:00 temp
drwxr-x--- 5 jwparke4 G-822755    4096 Sep  1 19:58 1_initial

Note that 
mRobTrack2_cam68_v4.log contains the timing for each sub-part of the pix4d operations, eg at coarsest reporting:
==><F'ra><==#jwparke4#84$ grep '>>>' mRobTrack2_cam68_v4.log 
[2021.09.01 19:42:21][  5%RAM][ 57%CPU][Info]: >>>Computing keypoints<<< done in 58s:117ms / 0.968617 min.
[2021.09.01 19:42:34][  5%RAM][100%CPU][Info]: >>>Computing matches<<< done in 12s:537ms / 0.20895 min.
[2021.09.01 19:52:24][  5%RAM][100%CPU][Info]: >>>Computing rematches<<< done in 01m:17s:278ms / 1.28797 min.
[2021.09.01 19:58:57][  5%RAM][  1%CPU][Info]: >>>Load point cloud<<< done in 528ms / 0.0088 min.
[2021.09.01 19:59:08][  5%RAM][  2%CPU][Info]: >>>Loading ortho images [group1]<<< done in 08s:518ms / 0.141967 min.
[2021.09.01 19:59:51][  5%RAM][  2%CPU][Info]: >>>Generate Quality Report (orthomosaic) [group1]<<< done in 43s:027ms / 0.717117 min.
[2021.09.01 20:00:19][  4%RAM][ 39%CPU][Info]: >>>Checking cameras<<< done in 502ms / 0.00836667 min.
[2021.09.01 20:00:20][  4%RAM][  9%CPU][Error]: >>>Dense Processing<<< failed with error (failed to run a step!)!
[2021.09.01 20:00:20][  4%RAM][  9%CPU][Error]: >>>Dense Processing<<< failed with error (failed to run a step!)!

The p4d report is in
/work2/06612/jwparke4/frontera/p4dRuns/testR3/fromScratch/mRobTrack2_cam68_v4/1_initial/report
==><F'ra><==#jwparke4#88$ ls
html  report.xml







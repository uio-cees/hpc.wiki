### [Introduction](#Introduction)

### [Getting access to CPU hours](#Getting-access-to-CPU-hours)

### [Using Abel](#Using-Abel)

[Interactive login](#Interactive-login)

[Temporary, fast access disk space on Abel](#Temporary,-fast-access-disk-space-on-Abel)

[SLURM](#SLURM)

[SLURM scripts](#SLURM-scripts)

##  <a name="Introduction"></a>Introduction

We have been given a large allocation on Abel for computational work. This page explains how to get access and start using the resources. All use of Abel needs to draw CPU hours from an allocation.<br/><br/>'''Mailing list'''

If you're not already on it, get subscribed to the appropriate mailing lists. We use this list to distribute information on the use of the CEES HPC resources - both our own nodes and the CPU allocation on Abel. See [https://wiki.uio.no/mn/bio/cees-bioinf/index.php/Main_Page#Mailing_lists the main wiki page], then come back here.



##  <a name="Getting-access-to-CPU-hours"></a>Getting access to CPU hours

See [[Main Page#Getting access|getting access]].

##  <a name="Using-Abel"></a>Using Abel

### <a name="Interactive-login"></a>Interactive-login
See also [http://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/interactive-logins.html here].
<pre>ssh abel.uio.no
</pre>
Getting a single cpu for 11 hrs
<pre>qlogin --account nn9244k --nodes 1 --ntasks-per-node 1
</pre>
Same, for 24 hrs
<pre>qlogin --account nn9244k --nodes 1 --ntasks-per-node 1 --time 24:00:00</pre>
<br/>NOTE you are''sharing the node with others'', do no use more than the number of cpus you asked for

NOTE a pipeline of unix commands may use one cpu per command:
<pre>grep something somefile | sort | uniq -c</pre>
This may use three cpus!

<br/>Getting a whole node with 16 CPUs and 64 GB RAM:
<pre>qlogin --account nn9244k --nodes 1 --ntasks-per-node 16 --time 24:00:00
</pre>
Even though each node has 16 cpus, due to hyperthreading, you can run&nbsp;'''up to 32 processes '''simultaneously



You have a large work area available as well:
<pre>echo $SCRATCH
cd $SCRATCH
</pre>
Using
<pre>squeue -u your username
</pre>
will tell you the job ID, the work area is
<pre>/work/jobID.d
</pre>
'''NOTE''' all data on this area is&nbsp;'''deleted''' once you log out



Quitting:
<pre>logout (or ctrl-d)
</pre>
### <a name="Temporary,-fast-access-disk-space-on-Abel"></a>Temporary, fast access disk space on Abel

From the [http://www.uio.no/english/services/it/research/hpc/abel/newsletters/abel-newsletter-3-2013.html#toc3 Abel newsletter #3]:
<blockquote>'''Update on Abel scratch file-system usage'''<br/>While a job runs, it has access to a temporary scratch directory on the shared file system /work. The directory is individual for each job, is automatically created, and is deleted when the job finishes (or gets requeued). There is no backup of this directory. The name of the directory is stored in the environment variable $SCRATCH, which is set within the job script. If your job is I/O intensive, we strongly recommend copying its work files to $SCRATCH and running the program there.<br/>Sometimes, one needs to use a file for several jobs, or have it available some time after the job finishes. To accommodate this need, we have now created a directory /work/users/$USER for each user, where $USER is the user's user name. The purpose of the directory is to stage files that are needed by more than one job. Files in this directory are automatically deleted after a certain time (currently 45 days). There is no backup of files in /work/users/.<br/></blockquote>
### <a name="SLURM"></a>SLURM

#### SLURM scripts

Information coming, until then see [http://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/job-scripts.html here].

#### SLURM tips

##### Jobs in our queue
<pre>squeue -A nn9244k</pre>

##### Listing your jobs
<pre>squeue -u username</pre>

##### Information on your job
<pre>scontrol show job JOBID</pre>

##### Cancel your job
<pre>scancel JOBID</pre>

##### Cancel all your jobs
<pre>scancel -u USERNAME</pre>

##### Running SLURM script as a shell script when not submitted through SLURM

Add these lines at the beginning of your slurm script, but after the "#SBATCH" instructions
<pre>if [ -n "$SLURM_JOB_ID" ]; then
    # running in a slurm job
    source /cluster/bin/jobsetup
fi</pre>
Now run the script as
<pre>source script.slurm</pre>
